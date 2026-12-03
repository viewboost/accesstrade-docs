# Đối soát MCN phase 2: phân tích luồng hiện tại và đề xuất

**Ngày:** 2026-12-03
**Phạm vi:** luồng đối soát có phí MCN: Lấy danh sách → Duyệt → cộng số dư → thông báo. Bổ sung bước gửi biên bản đối soát cho MCN và chờ phản hồi trước khi chốt.
**Cơ sở:**
- Yêu cầu: dòng 6 "MCN - Phase 2 Update luồng đối soát MCN" trong Sheet plan tháng 12 (bổ sung 01/12).
- Mã nguồn nhánh `develop` của `AT-Core/ambassador` (commit `d0bf6890c`, 03/12/2026). Đường dẫn code tính từ thư mục `backend/`, trừ khi ghi rõ `frontend/`.
- PRD MCN phase 1 ([prd-mcn-phase1-2026-11-04.md](./prd-mcn-phase1-2026-11-04.md)) và [08-Sequence.md](./08-Sequence.md).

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
2. **Duyệt là cộng tiền ngay.** Không có trạng thái chờ phản hồi, không có hạn. Đã cộng tiền rồi thì chỉ còn cách sửa bằng Thưởng thêm.

Tài liệu này mô tả luồng đang chạy, chỉ ra phần còn thiếu so với yêu cầu, rồi đề xuất cách làm theo mức ưu tiên.

---

## 1. Luồng hiện tại

```mermaid
flowchart LR
  A[Admin tạo kỳ<br/>1 chiến dịch, Đến ngày] --> B[Lấy danh sách<br/>gom khoản + tính phí MCN]
  B --> C[(Đã xử lý<br/>processed)]
  C -->|Từ chối mục / Hủy kỳ| C
  C -->|Duyệt| D[Đang chạy<br/>cộng số dư KOL/KOC<br/>trừ phí, cộng số dư MCN]
  D --> E[(Đã hoàn thành)]
  E --> F[Thông báo web MCN<br/>thông báo app KOL/KOC]
  E -.-> G[Đợt chi theo ADV<br/>tính thuế lúc chi]
```

Trạng thái kỳ (`internal/constants/constants.go`, nhãn ở `admin/src/locales/vi-VN.ts`): Chờ duyệt (`pending`) → Đang xử lý (`processing`) → Đã xử lý (`processed`) → Đang chạy (`running`) → Đã hoàn thành (`completed`); thêm Duyệt lỗi (`run_failed`) và Đã từ chối (`rejected`).

### Những điểm chính

- **Mỗi kỳ gắn đúng một chiến dịch.** Admin nhập tên, loại, Đến ngày, chiến dịch; ADV lấy theo chiến dịch (`pkg/admin/service/reconciliation.go:616-679`). Cùng chiến dịch còn kỳ chưa xong thì không tạo được kỳ mới (`reconciliation.go:654-671`).
- **Phí MCN chốt lúc Lấy danh sách.** `applyMcnFeesWithRetry` tạo `mcn-fee-splits` (thành viên, tỷ lệ, số gốc, phí) rồi mới chuyển sang Đã xử lý (`pkg/admin/service/reconciliation_processing.go:50-66`). Sau đó split không đổi (`reconciliation_ledger_v2.go:35`, INV-09).
- **Ở Đã xử lý, admin còn sửa được:** Từ chối từng mục kèm lý do (`reconciliation.go:60-74`), hoặc Hủy cả kỳ (`reconciliation.go:490-498`). Tiền chưa đi đâu.
- **Duyệt là cộng tiền.** Mỗi mục một transaction: cộng `cash-flows` cho KOL/KOC, trừ phí, cộng `mcn-cash-flows` cho MCN (`reconciliation_ledger_v2.go:258-290`). Toàn hệ thống chỉ một kỳ được Duyệt tại một thời điểm (`reconciliation.go:371-379`).
- **Chi trả tách khỏi đối soát.** Đợt chi lập theo ADV trên số dư, không theo kỳ. Đợt chi chỉ bị chặn khi ADV còn kỳ Đang chạy hoặc Duyệt lỗi (`pkg/admin/service/transfer.go:384-388`). Thuế tính lúc chi (PRD D9, D10).
- **MCN và KOL/KOC chỉ thấy kỳ Đã hoàn thành** (`pkg/public/service/mcn_settlement.go:17-45`; trang `frontend/src/pages/mcn-manage`, `frontend/src/pages/mcn-settlements`).
- **Thông báo sau Duyệt:** KOL/KOC nhận thông báo app; MCN nhận thông báo web "Phí quản lý đã cộng vào số dư" (`reconciliation_running.go:122-131`). Không có email đối soát nào.
- **Email hệ thống đi qua API AccessTrade** (`/v1.0/partner/email/send`) bằng mã template do AccessTrade cấp; repo chỉ gửi mã và dữ liệu điền (`internal/constants/email_template.go:3-24`). Email gửi MCN hiện chỉ có thư kích hoạt. Mã template cảnh báo lệch đối soát vẫn chờ AccessTrade cấp.
- **Email đăng nhập MCN đã được xác thực.** Tài khoản MCN chỉ gắn vào user có email đã xác thực (OTP hoặc Google) (`internal/service/mcn.go:96-170`, `info.emailVerified` ở `internal/model/mg/user.go:112`).

---

## 2. Phần còn thiếu

| Mã | Phần còn thiếu | Vị trí |
| --- | --- | --- |
| G1 | **Không có biên bản đối soát cho MCN.** Số liệu đã có đủ trong `mcn-fee-splits` từ lúc Lấy danh sách, nhưng không có màn hay tài liệu nào đưa cho MCN trước khi Duyệt. | `reconciliation_processing.go:52`, `mcn_settlement.go:17-45` |
| G2 | **Không có trạng thái chờ phản hồi, không có hạn.** Không có khái niệm xác nhận, báo sai, hạn chót, tự xác nhận ở đối soát. Đi thẳng từ Đã xử lý sang Duyệt. | `reconciliation.go:481-502` |
| G3 | **Không gửi email đối soát.** Cần mã template mới do AccessTrade cấp. Hệ thống chỉ gửi, không nhận được thư trả lời. | `internal/constants/email_template.go` |
| G4 | **Chỉ có một email cho MCN** là email đăng nhập. Chưa có "email nhận đối soát" riêng (ví dụ kế toán của MCN) và cách xác thực email đó. | `internal/model/mg/mcn.go:30` |
| G5 | **Không có lịch ngày làm việc.** `util/time.go` chỉ có hàm giờ Việt Nam, đầu/cuối ngày, tuần, tháng. Không có danh sách ngày nghỉ. | `util/time.go` |
| G6 | **Sửa sai tỷ lệ phải làm lại kỳ.** Phí chốt lúc Lấy danh sách. Tỷ lệ sai thì phải sửa nguồn (thành viên/phụ lục), Hủy kỳ rồi tạo lại. Sau Duyệt chỉ còn Thưởng thêm (PRD D7). | `reconciliation_ledger_v2.go:35` |
| G7 | **Chưa có thao tác ghi nhận phản hồi** (ai ghi, lúc nào, nội dung) và chưa có lịch sử cho việc này. | — |
| G8 | **Ngược với điều đã chốt ở phase 1:** D7 "không có xác nhận hay báo sai đối soát", D8 "Duyệt xong vào số dư". Phase 2 phải ghi rõ là thay đổi D7. | PRD phase 1 mục 3 |

### Hệ quả nghiệp vụ cần lưu ý

- **Một kỳ là một chiến dịch.** MCN có thành viên ở nhiều chiến dịch sẽ nhận nhiều biên bản trong tháng, mỗi kỳ một biên bản.
- **Chờ 3 ngày làm việc làm chậm cả kỳ.** Kỳ có một thành viên MCN thì mọi KOL/KOC khác trong kỳ đó cũng chờ theo. Trong lúc chờ, chiến dịch đó không tạo được kỳ mới (`reconciliation.go:654-671`).
- **"Hệ thống tự thanh toán" có hai cách hiểu:** tự Duyệt (cộng số dư), hoặc tự lập đợt chi. Phase 1 tách chi trả khỏi đối soát (D9), và đợt chi chạy trên số dư theo ADV chứ không theo kỳ. Vì vậy giữ một kỳ lại sau khi đã cộng số dư là không làm được nếu không đổi cả luồng chi.

---

## 3. Đề xuất

Định hướng: **chèn bước "Chờ MCN phản hồi" giữa Đã xử lý và Duyệt**, chỉ cho kỳ có phí MCN. Hiểu "tự thanh toán" là Duyệt (cộng số dư); chi trả vẫn qua đợt chi như phase 1.

Lý do chọn chỗ chèn này:

| | Gửi biên bản trước Duyệt (đề xuất) | Gửi biên bản sau Duyệt |
| --- | --- | --- |
| Tiền | Chưa vào số dư | Đã vào số dư, có thể đã nằm trong đợt chi |
| Sửa khi báo sai | Dùng công cụ có sẵn: Từ chối mục, Hủy kỳ | Chỉ Thưởng thêm; muốn giữ tiền phải đổi luồng chi |
| Đường ghi tiền (LedgerV2) | Giữ nguyên | Phải tách cộng số dư khỏi Duyệt |
| Kỳ không có MCN | Không đổi (NFR-001) | Không đổi |

### P0: làm thủ công (theo "giai đoạn đầu" của yêu cầu)

| # | Việc | Giải quyết |
| --- | --- | --- |
| 1 | **Gửi biên bản:** ở kỳ Đã xử lý có phí MCN, admin bấm "Gửi biên bản cho MCN" sau khi đã rà và Từ chối mục cần bỏ. Mỗi MCN có trong kỳ nhận một biên bản. Kỳ chuyển sang **Chờ MCN phản hồi**. | G1, G2 |
| 2 | **Nội dung biên bản** lấy từ `mcn-fee-splits` của các mục còn hiệu lực: tên kỳ, chiến dịch, ADV, Đến ngày; từng thành viên (tên, tỷ lệ, tổng hoa hồng, phí quản lý); tổng phí; hạn phản hồi; cách phản hồi. | G1 |
| 3 | **Kênh gửi:** email theo template mới (AccessTrade cấp mã) tới email đăng nhập MCN, vốn đã xác thực; kèm thông báo web. Trang Quản lý MCN › Đối soát hiện kỳ Chờ phản hồi với số **tạm tính**. Email đặt reply-to là hộp thư vận hành. | G3, G4 |
| 4 | **Hạn phản hồi** = 3 ngày làm việc kể từ lúc gửi, bỏ thứ Bảy, Chủ nhật. Hiện hạn cho admin. Ngày lễ: người phụ trách tự cân khi chốt. | G5 |
| 5 | **Ghi nhận phản hồi theo từng MCN:** Đồng ý, Không phản hồi (chỉ khi đã qua hạn), Có phản hồi (kèm nội dung). Lưu lịch sử: ai, lúc nào, làm gì. Dùng lại quyền `reconciliation.change_status`. | G7 |
| 6 | **Có phản hồi sai:** sai số liệu thì Từ chối mục; sai tỷ lệ thì sửa nguồn, Hủy kỳ, tạo lại. Gửi lại biên bản thì hạn tính lại từ đầu. | G6 |
| 7 | **Khoá Duyệt** cho đến khi mọi MCN của kỳ đã ở Đồng ý hoặc Không phản hồi. Duyệt giữ nguyên như hiện nay. | G2 |
| 8 | **Ghi rõ trong PRD** phase 2 thay D7 cho phần MCN; KOL/KOC vẫn không xác nhận. | G8 |

### P1: tự động hoá

| # | Việc | Giải quyết |
| --- | --- | --- |
| 9 | **Job tự chốt Không phản hồi** khi quá hạn, nhắc MCN trước hạn 1 ngày. Lịch ngày nghỉ cấu hình được. | G2, G5 |
| 10 | **MCN phản hồi trên web:** nút Đồng ý, Báo sai (bắt buộc lý do) ở Quản lý MCN › Đối soát. Email vẫn báo, nhưng không phải chỗ phản hồi chính. Báo sai tự đẩy kỳ về cho admin xử lý. | G3, G7 |
| 11 | **Email nhận đối soát riêng** cho MCN (ví dụ kế toán), xác thực bằng OTP như email người dùng (`EmailRequestOTP`, `EmailVerifyOTP` ở `pkg/public/service/user.go`). | G4 |
| 12 | **Tự Duyệt** khi mọi MCN của kỳ đã chốt, xếp hàng vì chỉ một kỳ Duyệt tại một thời điểm. | G2 |

### P2

| # | Việc | Giải quyết |
| --- | --- | --- |
| 13 | **Biên bản tháng** gộp mọi kỳ của một MCN, có tệp PDF đính kèm, gần với bảng kê tháng ở 08-Sequence SD-06. | Hệ quả "nhiều biên bản/tháng" |
| 14 | **Tách phần MCN khỏi kỳ:** Duyệt trước các mục không thuộc MCN để KOL/KOC khác không phải chờ. | Hệ quả "chậm cả kỳ" |

### Ngoài phạm vi

KOL/KOC xác nhận số (08-Sequence SD-05), hóa đơn và bảng kê tháng MCN (SD-06), đổi luồng chi trả.

### Liên quan

Bug #41 (Lấy danh sách rỗng khi chưa duyệt thưởng, chặn kỳ khác) và #44 (ô Đến ngày lệch múi giờ) trong bug tracker Sheet10 nằm cùng luồng này. Hai bug này sẽ được clone từ Vietjet; nên làm trước hoặc cùng đợt.

---

## 4. Câu hỏi cần chốt

| # | Câu hỏi | Đề xuất |
| --- | --- | --- |
| Q1 | Ai nhận biên bản: MCN, hay cả KOL/KOC thành viên? | MCN. KOL/KOC giữ như phase 1 |
| Q2 | "Hệ thống tự thanh toán" là tự Duyệt (cộng số dư) hay tự lập đợt chi? | Duyệt; chi trả vẫn qua đợt chi |
| Q3 | Chấp nhận để mọi KOL/KOC trong kỳ chờ 3 ngày làm việc vì có thành viên MCN không? | Chấp nhận ở P0; tách kỳ ở P2 |
| Q4 | Reply-to là hộp thư nào, ai đọc và ghi nhận phản hồi? | Hộp thư vận hành DISO hoặc AT, người phụ trách đối soát |
| Q5 | AccessTrade cấp mã template email biên bản khi nào? | Cần trước khi test P0 |

---

## 5. Đo thành công

| Chỉ số | Hiện tại | Mục tiêu |
| --- | --- | --- |
| Kỳ có phí MCN được gửi biên bản trước khi tiền vào số dư | 0% | 100% |
| Thời gian từ Lấy danh sách đến Duyệt của kỳ có MCN | không đo được | ≤ 3 ngày làm việc + 1 ngày |
| Phản hồi của MCN có ghi nhận người xử lý và thời điểm | không có | 100% |
| Khoản phí MCN phải bù bằng Thưởng thêm sau Duyệt | không đo được | 0 |
