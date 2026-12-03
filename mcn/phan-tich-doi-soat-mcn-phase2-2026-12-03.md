# Đối soát MCN phase 2: phân tích luồng hiện tại và đề xuất

**Ngày:** 2026-12-03
**Phạm vi:** luồng đối soát có phí MCN, từ Lấy danh sách tới Duyệt, cộng số dư và thông báo. Bổ sung bước gửi biên bản đối soát cho MCN và chờ phản hồi trước khi chốt.
**Cơ sở:**
- Yêu cầu: dòng 6 "MCN - Phase 2 Update luồng đối soát MCN" trong Sheet plan tháng 12 (bổ sung 01/12).
- Mã nguồn nhánh `develop` của `AT-Core/ambassador`, commit `1328253c5` (03/12/2026). Các file đối soát, phí MCN và email không đổi so với `d0bf6890c`. Đường dẫn code tính từ `backend/`; code giao diện ghi rõ `admin/` hoặc `frontend/`.
- [PRD MCN phase 1](./prd-mcn-phase1-2026-11-04.md), [08-Sequence](./08-Sequence.md) (SD-04, SD-05, SD-06, SD-08), [biên bản họp 03/11](./meeting-261103.md).

---

## Mục đích tài liệu

Yêu cầu bổ sung ngày 01/12 gồm năm ý:

1. Hệ thống tự tạo biên bản đối soát và gửi qua email.
2. Sau 3 ngày làm việc không có phản hồi thì coi như đã chấp nhận, hệ thống tự thanh toán.
3. Email nhận đối soát phải được xác thực.
4. Người nhận phản hồi trực tiếp qua email khi thấy sai số liệu, sai tỷ lệ hoa hồng.
5. Giai đoạn đầu làm thủ công: hết 3 ngày mà không có phản hồi thì người phụ trách vào hệ thống tick "không phản hồi" để chốt kỳ.

Hiện có hai vấn đề:

1. **MCN chỉ thấy số sau khi tiền đã vào số dư.** Không có bước nào để MCN xem trước và báo sai.
2. **Duyệt là cộng tiền ngay.** Không có trạng thái chờ phản hồi, không có hạn. Đã cộng tiền thì chỉ còn sửa bằng Thưởng thêm (PRD D7).

Tài liệu này mô tả luồng đang chạy, chỉ ra phần còn thiếu so với yêu cầu, rồi đề xuất cách làm theo mức ưu tiên. Tài liệu không thay PRD; các câu hỏi ở mục 4 cần chốt trước khi viết PRD.

---

## 1. Luồng hiện tại

```mermaid
flowchart LR
  A[Admin tạo kỳ<br/>1 chiến dịch + loại + Đến ngày] --> B[Lấy danh sách<br/>gom khoản pending ≤ Đến ngày<br/>tính mcn-fee-splits]
  B --> C[(Đã xử lý)]
  C -->|Từ chối mục / Hủy kỳ| C
  C -->|Duyệt tất cả| D[Đang chạy<br/>kiểm lại từng mục<br/>cộng số dư KOL/KOC<br/>trừ phí, cộng số dư MCN]
  D --> E[(Đã hoàn thành)]
  E --> F[Thông báo web MCN<br/>thông báo app KOL/KOC]
  E -.-> G[Đợt chi theo ADV<br/>trên số dư, thuế lúc chi]
```

Trạng thái kỳ: Chờ duyệt (`pending`) → Đang xử lý (`processing`) → Đã xử lý (`processed`) → Đang chạy (`running`) → Đã hoàn thành (`completed`). Ngoài ra có Duyệt lỗi (`run_failed`) và Đã từ chối (`rejected`). Chuyển trạng thái ở `pkg/admin/service/reconciliation.go:481-502`.

### 1.1. Kỳ đối soát

- **Mỗi kỳ gắn một chiến dịch và một loại** (thưởng nội dung, thưởng theo thống kê, thưởng mốc). Admin chỉ nhập tên, loại, Đến ngày, chiến dịch (`reconciliation.go:616-679`). Đến ngày không được quá đầu ngày hôm nay (`:706-719`). Không có job tự tạo kỳ.
- **Kỳ không có ngày bắt đầu.** Khi tạo không ghi `fromAt`; kỳ gom mọi khoản pending có ngày ≤ Đến ngày (`reconciliation.go:427-443`).
- **Một chiến dịch có thể có tới 3 kỳ mở cùng lúc**, mỗi loại một kỳ. Lập kỳ chỉ bị chặn khi cùng chiến dịch còn kỳ cùng loại chưa xong (`reconciliation.go:654-671`).
- **Cả 3 loại kỳ đều có phí MCN.** Phí tính trên mọi mục pending, kể cả thưởng thêm (`reconciliation_processing.go:45-52`).

### 1.2. Lấy danh sách và phí MCN

- `applyMcnFeesWithRetry` tạo `mcn-fee-splits` rồi mới chuyển kỳ sang Đã xử lý (`reconciliation_processing.go:50-66`). Split không đổi sau đó (INV-09, `reconciliation_ledger_v2.go:35`).
- **Tỷ lệ lấy từ thành viên** (`McnMembershipRaw.Rate`), ghi một lần lúc vào MCN (`internal/service/mcn_relation.go:93-114`).
- **Cửa sổ tính phí** là từ ngày bắt đầu thành viên tới ngày kết thúc, rời có hiệu lực hoặc hết hạn, theo giờ Việt Nam (`internal/service/mcn_fee.go:31-55`). Ngày so là ngày phát sinh của thưởng; thưởng thêm thì so ngày tạo.
- **Làm tròn một lần** trên tổng của (thành viên, MCN, kỳ), rồi chia về từng mục (`mcn_fee.go:59-99`).
- **Một mục có thể có 2 split** nếu thành viên rời MCN A rồi vào MCN B trong khoảng ngày của mục (D24). Split tỷ lệ 0 vẫn có dòng, phí 0.
- **Đã có API xem phí theo MCN với mọi trạng thái kỳ:**
  - `GET /reconciliations/:id/mcn-recipients` trả tên MCN, số thành viên, số mục, tổng hoa hồng, phí.
  - `GET /reconciliations/:id/recipients` trả mỗi MCN một dòng kèm danh sách thành viên: tên, tỷ lệ, tổng hoa hồng, phí (`pkg/admin/service/reconciliation_recipients.go:139-285`).
  - Chưa có danh sách chi tiết theo MCN × từng mục (link nội dung, ngày).

### 1.3. Từ Đã xử lý tới Duyệt

- **Ở Đã xử lý admin còn sửa được.** Từ chối từng mục kèm lý do, khôi phục mục đã từ chối (`reconciliation.go:60-191`), hoặc Hủy cả kỳ (`:389-421`). Hủy kỳ chỉ nhả thưởng thêm; thưởng vẫn pending nên kỳ lập lại nhặt đủ.
- **Thưởng không bị khoá khi kỳ đang chờ Duyệt.** Lấy danh sách chỉ gắn kỳ lên thưởng thêm, không gắn lên thưởng nội dung, thưởng mốc (`reconciliation_processing.go:280-299`). Trong lúc chờ, thưởng vẫn đổi được vì:
  - admin đổi trạng thái nội dung (`internal/service/content.go:100, 154, 210`) hoặc đổi trạng thái thưởng hàng loạt (`pkg/admin/service/event_reward.go:31-55`);
  - kiểm lại ngân sách, crawl muộn ghi đè thưởng cùng ngày, bù view theo ngày (`internal/service/event_schema.go:367-385, 922-960`; `pkg/admin/service/backfill_daily_view_apply.go:305, 345`).
- **Lúc Duyệt, hệ thống kiểm lại từng mục và chỉ loại cả mục, không sửa số** (`reconciliation_ledger_v2.go:112-217`). Mục bị loại khi: nội dung không còn Đã duyệt, tiền tính lại khác lúc Lấy danh sách, lượt xem được thưởng lệch, thưởng mốc không còn pending, thưởng thêm bị sửa. Mục bị loại thì split của nó không được ghi tiền (`:225-233`).
  - Hệ quả: **phí thật chỉ có thể bằng hoặc nhỏ hơn số đã tính lúc Lấy danh sách, không bao giờ lớn hơn.**
- **Duyệt là cộng tiền.** Mỗi mục một transaction: cộng `cash-flows` cho KOL/KOC, trừ phí, cộng `mcn-cash-flows` cho MCN (`reconciliation_ledger_v2.go:258-290`). Toàn hệ thống chỉ một kỳ được Duyệt tại một thời điểm (`reconciliation.go:371-379`).

### 1.4. Chi trả, hiển thị, thông báo

- **Chi trả tách khỏi đối soát.** Đợt chi lập theo ADV trên số dư, không theo kỳ. Đợt chi chỉ bị chặn khi ADV còn kỳ Đang chạy hoặc Duyệt lỗi (`pkg/admin/service/transfer.go:384-388`). Thuế tính lúc chi (D9, D10).
- **MCN và KOL/KOC chỉ thấy kỳ Đã hoàn thành** (`pkg/public/service/mcn_settlement.go:17-50`, `:305-315`).
- **Số "phí tạm tính" trên hồ sơ MCN không tính theo split.** `totalFeePending` lấy tỷ lệ × thưởng pending (`internal/service/mcn_statistic.go:30-37`), nên có thể khác số trong kỳ.
- **Thông báo:** KOL/KOC nhận thông báo app; MCN nhận một thông báo web "Phí quản lý đã cộng vào số dư" sau khi kỳ hoàn thành (`reconciliation_running.go:122-133`, `internal/service/mcn_notify.go:73-79`). Không có email đối soát nào.

### 1.5. Email và tài khoản MCN

- **Email hệ thống đi qua API AccessTrade** (`/v1.0/partner/email/send`). Request chỉ gồm `template_code`, `template_data`, `send_tos[]`. Không có cc, reply-to hay tệp đính kèm (`reconciliation_mismatch_notify.go:129-135`, `internal/constants/email_template.go`).
  - Lỗi gửi chỉ ghi log, không thử lại, không lưu vết đã gửi hay chưa (`internal/module/core/client.go:121-178`).
- **Mã template do AccessTrade cấp.**
  - Đã cấp: OTP xác thực email, MCN được kích hoạt (26/11).
  - Chưa cấp: cảnh báo lệch đối soát, mời nhân viên, đặt lại mật khẩu nhân viên.
- **MCN chỉ có một email là email đăng nhập** (`internal/model/mg/mcn.go:23-42`).
  - Mỗi MCN chỉ một người vận hành (`mcn.go:72-77`).
  - Email này không sửa được sau khi kích hoạt (`pkg/admin/service/mcn.go:153`).
  - Email đã được xác thực: tài khoản MCN chỉ gắn vào user có email đã xác thực bằng OTP hoặc Google (`internal/service/mcn.go:96-170`).
- **Luồng OTP email hiện gắn với user.** Xác thực xong là ghi đè email của user (`pkg/public/service/user.go:3372-3577`). Không dùng nguyên được cho một email không phải tài khoản; bảng OTP và template OTP thì dùng lại được.

---

## 2. Phần còn thiếu

| Mã | Phần còn thiếu | Vị trí |
| --- | --- | --- |
| G1 | **Không có biên bản đối soát cho MCN.** Số theo MCN và thành viên đã có qua API admin từ lúc Lấy danh sách, nhưng MCN không thấy gì trước khi Duyệt. | `reconciliation_recipients.go:139-285`, `mcn_settlement.go:17-50` |
| G2 | **Không có trạng thái chờ phản hồi, không có hạn.** Đã xử lý đi thẳng sang Duyệt. Không có khái niệm xác nhận, báo sai, tự chốt. | `reconciliation.go:481-502` |
| G3 | **Số trong biên bản có thể giảm khi Duyệt.** Thưởng không bị khoá khi kỳ đang chờ; lúc Duyệt mục nào lệch thì bị loại cùng phí của nó. Chờ càng lâu, khả năng lệch càng cao. | `reconciliation_processing.go:280-299`, `reconciliation_ledger_v2.go:112-217` |
| G4 | **Không gửi được email đối soát.** Cần mã template mới. API email không có reply-to, không đính kèm, không lưu vết gửi. Hệ thống không nhận được thư trả lời. | `email_template.go`, `core/client.go:121-178` |
| G5 | **Chỉ có một email cho MCN**, không đổi được sau kích hoạt. Chưa có "email nhận đối soát" riêng và cách xác thực email đó. | `model/mg/mcn.go:23-42`, `admin/service/mcn.go:153` |
| G6 | **Không có lịch ngày làm việc.** `util/time.go` chỉ có hàm giờ Việt Nam, đầu/cuối ngày, tuần, tháng. | `util/time.go` |
| G7 | **Kỳ không có ngày bắt đầu.** Biên bản cần ghi khoảng ngày; hiện phải suy từ ngày sớm nhất, muộn nhất của các mục, hoặc từ Đến ngày của kỳ hoàn thành trước (`GetFromAtReconciliationEvent`). | `reconciliation.go:427-443, 681-704` |
| G8 | **Sửa sai tỷ lệ phải làm lại kỳ.** Tỷ lệ nằm ở thành viên và chốt vào split lúc Lấy danh sách. Sai tỷ lệ thì sửa thành viên, Hủy kỳ, lập lại. Phase 1 không có chức năng sửa tỷ lệ thành viên (D2). | `mcn_relation.go:93-114` |
| G9 | **Chưa có thao tác ghi nhận phản hồi** (ai ghi, lúc nào, nội dung) và chưa có lịch sử. | — |
| G10 | **Ngược với điều đã chốt ở phase 1:** D7 "không có xác nhận hay báo sai đối soát", D8 "Duyệt xong vào số dư", FR-020 "chỉ xem, không có nút xác nhận". | PRD phase 1 mục 2.2, FR-020 |

### Hệ quả nghiệp vụ cần lưu ý

- **Nhiều biên bản mỗi tháng.** Một kỳ là một chiến dịch × một loại. MCN có thành viên ở nhiều chiến dịch sẽ nhận nhiều biên bản, mỗi kỳ một biên bản.
- **Chờ 3 ngày làm việc làm chậm cả kỳ.** Duyệt là một lệnh cho cả kỳ. Kỳ chỉ cần có một thành viên MCN thì mọi KOL/KOC khác trong kỳ cũng chờ. Trong lúc chờ, chiến dịch đó không lập được kỳ mới cùng loại. Biên bản họp 03/11 đã có ý lo đúng việc này: chờ xác nhận thì "không biết bao giờ MCN nhận được tiền", và vận hành hiện xử lý sai lệch ngoài hệ thống rồi bù bằng Thưởng thêm.
- **"Hệ thống tự thanh toán" có hai cách hiểu:** tự Duyệt (cộng số dư), hoặc tự lập đợt chi. Đợt chi chạy trên số dư theo ADV, không theo kỳ, nên không giữ riêng tiền của một kỳ đã cộng số dư được, trừ khi đổi luồng chi.
- **Căn cứ pháp lý của "im lặng là đồng ý".** 08-Sequence dựa vào khoản 2 Điều 393 Bộ luật Dân sự và điều khoản hợp đồng. Hợp đồng MCN–AT phải có điều khoản về thời hạn phản hồi biên bản, kênh nhận (email nào) và hệ quả khi không phản hồi.

---

## 3. Đề xuất

Định hướng: **chèn trạng thái "Chờ MCN phản hồi" giữa Đã xử lý và Duyệt**, chỉ cho kỳ có split phí lớn hơn 0. Hiểu "tự thanh toán" là Duyệt (cộng số dư); chi trả vẫn qua đợt chi như phase 1. Kỳ không có MCN giữ nguyên luồng cũ (NFR-001).

Lý do chọn chỗ chèn này:

| | Gửi biên bản trước Duyệt (đề xuất) | Gửi biên bản sau Duyệt |
| --- | --- | --- |
| Tiền | Chưa vào số dư | Đã vào số dư, có thể đã vào đợt chi |
| Sửa khi MCN báo sai | Dùng công cụ có sẵn: Từ chối mục, Hủy kỳ | Chỉ Thưởng thêm; muốn giữ tiền phải đổi luồng chi |
| Đường ghi tiền (LedgerV2) | Giữ nguyên | Phải tách cộng số dư khỏi Duyệt |
| Số có thể đổi sau biên bản | Có, chỉ giảm (G3); cần báo lại | Không |
| Chặn rút tiền | Không (tiền chưa ghi) | Phải thêm |

### P0: làm thủ công (theo "giai đoạn đầu" của yêu cầu)

| # | Việc | Giải quyết |
| --- | --- | --- |
| 1 | **Gửi biên bản.** Ở kỳ Đã xử lý có phí MCN, admin bấm "Gửi biên bản cho MCN" sau khi rà và từ chối mục cần bỏ. Mỗi MCN có phí trong kỳ nhận một biên bản. Kỳ chuyển sang **Chờ MCN phản hồi**. Nút "Duyệt tất cả" bị thay bằng nút này ở kỳ có phí MCN. | G1, G2 |
| 2 | **Nội dung biên bản** dùng số của API Người nhận hiện có: tên kỳ, chiến dịch, ADV, khoảng ngày (G7), từng thành viên (tên, tỷ lệ, tổng hoa hồng, phí quản lý), tổng phí, hạn phản hồi, cách phản hồi. Ghi rõ: "Mục bị loại lúc Duyệt vì sai lệch dữ liệu sẽ không tính phí." | G1, G3, G7 |
| 3 | **Kênh gửi:** email template mới tới email đăng nhập MCN (đã xác thực), số chi tiết đi trong `template_data`; kèm thông báo web. Trang Quản lý MCN › Đối soát hiện kỳ Chờ phản hồi, ghi rõ là số **tạm tính**. Email ghi địa chỉ phản hồi là hộp thư vận hành (API không có reply-to). Lưu kết quả gửi theo từng MCN để gửi lại khi lỗi. | G4, G5 |
| 4 | **Hạn phản hồi** = 3 ngày làm việc kể từ lúc gửi, bỏ thứ Bảy, Chủ nhật. Hiện hạn cho admin. Ngày lễ: người phụ trách tự cân khi chốt. | G6 |
| 5 | **Ghi nhận phản hồi theo từng MCN:** Đồng ý, Không phản hồi (chỉ bấm được khi đã qua hạn), Có phản hồi (bắt buộc nội dung). Lưu lịch sử: ai, lúc nào, làm gì. Dùng lại quyền `reconciliation.change_status`. | G9 |
| 6 | **Xử lý phản hồi sai:** sai số liệu thì Từ chối mục hoặc khôi phục mục; sai tỷ lệ thì Hủy kỳ, sửa nguồn rồi lập lại. Sau mỗi lần từ chối hoặc khôi phục mục có phí, phải gửi lại biên bản (bản số 2, 3…); hạn tính lại từ lần gửi mới. | G8 |
| 7 | **Mở Duyệt** khi mọi MCN của kỳ đã ở Đồng ý hoặc Không phản hồi. Duyệt giữ nguyên như hiện nay. | G2 |
| 8 | **Báo kết quả sau Duyệt:** thông báo "Phí quản lý đã cộng vào số dư" hiện có ghi thêm phần chênh so với biên bản (mục bị loại, phí giảm) nếu có. | G3 |
| 9 | **Ghi trong PRD phase 2** là thay D7 và FR-020 cho phần MCN; KOL/KOC vẫn không xác nhận. Pháp chế AT kiểm điều khoản hợp đồng MCN về thời hạn và kênh nhận biên bản. | G10 |

Các chỗ phải sửa khi thêm trạng thái mới:
- backend: chuyển trạng thái (`reconciliation.go:481-502`), validate request (`pkg/admin/model/request/reconciliation.go:38-46`), từ chối/khôi phục mục (`reconciliation.go:70-74`);
- admin: bảng trạng thái (`admin/src/configs/app.ts:288-325`), thanh bước và nút theo trạng thái (`admin/src/pages/reconciliation/detail/components/tabs/index.tsx:24-30`, `admin/src/pages/reconciliation/detail/index.tsx:56-136`), các chỗ so `=== PROCESSED` ở 3 tab mục.

Chặn lập kỳ cùng chiến dịch (`$nin rejected, completed`) và đếm người nhận tự tính trạng thái mới, không phải sửa.

### P1: tự động hoá

| # | Việc | Giải quyết |
| --- | --- | --- |
| 10 | **Job tự chốt Không phản hồi** khi quá hạn, nhắc MCN trước hạn 1 ngày. Lịch ngày nghỉ cấu hình được. | G2, G6 |
| 11 | **MCN phản hồi trên web:** nút Đồng ý, Báo sai (bắt buộc lý do) ở Quản lý MCN › Đối soát. Email vẫn là kênh báo, không phải chỗ phản hồi chính. Báo sai thì kỳ về hàng chờ admin xử lý. | G4, G9 |
| 12 | **Email nhận đối soát riêng** cho MCN (ví dụ kế toán), nhiều địa chỉ, có màn đổi; xác thực bằng OTP với mục đích mới trên bảng OTP và template OTP hiện có. | G5 |
| 13 | **Chi tiết theo MCN × từng mục** (link nội dung, ngày, số tiền, phí) trên web cho MCN. Cần API mới; split hiện không lưu khoảng ngày nằm trong cửa sổ phí. | G1 |
| 14 | **Tự Duyệt** khi mọi MCN của kỳ đã chốt, xếp hàng vì chỉ một kỳ được Duyệt tại một thời điểm. | G2 |

### P2

| # | Việc | Giải quyết |
| --- | --- | --- |
| 15 | **Khoá thưởng của kỳ đang chờ**, để biên bản là số chốt: chặn đổi trạng thái nội dung, thưởng, kiểm lại ngân sách trên các khoản đã nằm trong kỳ. | G3 |
| 16 | **Tách phần MCN khỏi kỳ:** Duyệt trước các mục không có phí MCN để KOL/KOC khác không phải chờ. | Hệ quả "chậm cả kỳ" |
| 17 | **Biên bản tháng** gộp mọi kỳ của một MCN, có tệp PDF, gần với bảng kê tháng ở SD-06. | Hệ quả "nhiều biên bản" |

### Ngoài phạm vi

KOL/KOC xác nhận số (SD-05), hóa đơn và bảng kê tháng MCN (SD-06), đổi luồng chi trả, sửa tỷ lệ thành viên.

### Liên quan

- Bug #41 (Lấy danh sách khi chưa duyệt thưởng ra kỳ rỗng, chặn kỳ khác) và #44 (ô Đến ngày lệch múi giờ) trong bug tracker Sheet10 nằm cùng luồng. Hai bug này sẽ được clone từ Vietjet; nên làm trước hoặc cùng đợt.
- Template cảnh báo lệch đối soát vẫn chưa được AccessTrade cấp mã. Template biên bản sẽ đi cùng hàng chờ này, nên cần xin mã sớm.

---

## 4. Câu hỏi cần chốt

| # | Câu hỏi | Đề xuất |
| --- | --- | --- |
| Q1 | Ai nhận biên bản: MCN, hay cả KOL/KOC thành viên? Họp 03/11 từng bàn KOL/KOC xác nhận 5 ngày (SD-05). | MCN. KOL/KOC giữ như phase 1 |
| Q2 | "Hệ thống tự thanh toán" là tự Duyệt (cộng số dư) hay tự lập đợt chi? | Duyệt; chi trả vẫn qua đợt chi |
| Q3 | Chấp nhận để mọi KOL/KOC trong kỳ chờ thêm 3 ngày làm việc vì kỳ có thành viên MCN không? | Chấp nhận ở P0; tách kỳ ở P2 |
| Q4 | Biên bản là số tạm (có thể giảm lúc Duyệt) hay phải là số chốt? | Số tạm ở P0, báo chênh sau Duyệt; khoá thưởng ở P2 |
| Q5 | Phản hồi gửi về hộp thư nào, ai đọc và ghi nhận? | Hộp thư vận hành, người phụ trách đối soát |
| Q6 | Hợp đồng MCN–AT đã có điều khoản thời hạn phản hồi và kênh nhận biên bản chưa? AccessTrade cấp mã template email khi nào? | Pháp chế AT kiểm; xin mã template ngay khi chốt nội dung |

---

## 5. Đo thành công

| Chỉ số | Hiện tại | Mục tiêu |
| --- | --- | --- |
| Kỳ có phí MCN được gửi biên bản trước khi tiền vào số dư | 0% | 100% |
| Thời gian từ Lấy danh sách đến Duyệt của kỳ có MCN | không đo được | ≤ 3 ngày làm việc + 1 ngày |
| Phản hồi của MCN có ghi người xử lý và thời điểm | không có | 100% |
| Kỳ có phí thật lệch so với biên bản gửi lần cuối mà MCN không được báo | không đo được | 0 |
| Khoản phí MCN phải bù bằng Thưởng thêm sau Duyệt | không đo được | 0 |
