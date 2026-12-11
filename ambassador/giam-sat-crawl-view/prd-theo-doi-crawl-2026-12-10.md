# PRD Theo dõi crawl view – phân tích cho người dùng

**Ngày:** 10/12/2026
**Bản online:** https://claude.ai/artifact/Y649qLbgQxBP5Xkf1F2ayN

## Tóm tắt

Ambassador cần một màn hình **Theo dõi crawl** trong admin. Màn hình này giúp đội vận hành biết ngay video nào không lấy được view và vì sao, để xử lý trước khi chiến dịch kết thúc hoặc chốt kỳ đối soát. Hiện nay crawl lỗi thì không ai biết, và đã lỡ ngày thì không có công cụ lấy lại số đúng ngày.

| Mục | Nội dung |
| --- | --- |
| Vấn đề | Lỗi crawl không có cảnh báo; view của ngày bị lỡ dồn vào ngày crawl lại, làm lệch biểu đồ, thưởng và ngân sách |
| Mục tiêu | Hệ thống **tự phát hiện** video thiếu số liệu, không chờ creator hay vận hành tự thấy (chốt trong họp 10/12/2026) |
| Người dùng chính | Đội vận hành (admin), theo phạm vi ADV mình phụ trách |
| Cách làm | Một danh sách "cần xử lý" vận hành kiểm tra vào **một giờ cố định mỗi ngày**; xử lý xong thì video tự rời danh sách |
| Đo thành công | Lỗi hiện trên màn hình trong vòng 2 giờ; video được xử lý trong 24 giờ; ≥ 98% video đang chạy có view mới trong 24 giờ |

Tài liệu dựa trên [phân tích crawl view của PO (27/11/2026)](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md) và [meeting "Rà soát cào dữ liệu video" (10/12/2026)](https://diso.doraverse.com/meetings/shared/VViWobyM). Thuật ngữ: **crawl** (hay "cào") là việc hệ thống tự vào link video để lấy số view; **event** là chiến dịch; **nguồn** là nền tảng (TikTok, YouTube, Facebook…).

## Crawl view hiện nay chạy thế nào

Mỗi nguồn được crawl tự động 2 lần/ngày, cách nhau 12 tiếng, và chỉ cho event đang chạy. Vào phút 50 mỗi giờ, hệ thống ghi kết quả trả về thành view của ngày crawl, rồi mới tính daily, thưởng và mốc view.

| Giờ crawl (2 đợt/ngày) | Nguồn |
| --- | --- |
| 04:00 và 16:00 | Facebook, FB Reels |
| 05:30 và 17:30 | Threads |
| 07:00 và 19:00 | YouTube, Shorts |
| 08:30 và 20:30 | Facebook Post |
| 10:00 và 22:00 | TikTok của creator đã liên kết tài khoản |
| 11:30 và 23:30 | TikTok còn lại |
| Không tự crawl | Instagram, Shopee: chỉ nhập view tay |

Nếu lỗi mạng hoặc bị giới hạn tốc độ, hệ thống gửi lại tối đa 3 lần, mỗi lần cách 5 phút.

### Điểm yếu, nhìn từ phía người vận hành

| Vận hành đang gặp | Vì sao | Hậu quả |
| --- | --- | --- |
| Không biết crawl lỗi | Không có cảnh báo nào; lỗi chỉ nằm trong log kỹ thuật | Creator khiếu nại mới phát hiện, thường đã muộn |
| Không biết video nào "lâu rồi chưa có view mới" | Không lưu thời điểm crawl cuối của từng video | Không có cách rà soát chủ động |
| Video trả view 0 bị bỏ qua lặng lẽ | Hệ thống đánh lỗi rồi dừng, không báo ai | Video có view thật nhưng không được ghi |
| Creator TikTok hết hạn token bị loại khỏi crawl vĩnh viễn | Không báo vận hành, không nhắc creator kết nối lại | Creator mất view, mất thưởng mà không biết |
| Job crawl có thể đứng im cả đợt | Không giới hạn thời gian chờ; đợt sau tự bỏ qua | Cả nguồn mất số trong ngày |
| Event kết thúc là ngừng crawl | Đúng thiết kế, nhưng không ai biết nếu đợt crawl cuối bị lỗi | Ngày cuối thiếu số mà không ai bù |
| Nhập view tay hay crawl lại đều ghi vào **hôm nay** | Công cụ hiện có không chọn được ngày | View dồn một ngày; biểu đồ lệch; thưởng mốc view, ngân sách tính sai ngày |
| Nhập view tay không hỗ trợ TikTok, YouTube, Facebook Post | Giới hạn công cụ | Ba nguồn lớn nhất không có đường bù tay |
| Lịch sử crawl chỉ giữ 3 ngày | Cấu hình lưu log | Không đủ dữ liệu để trả lời khiếu nại cũ |

Chi tiết kỹ thuật và vị trí trong code nằm ở [phân tích của PO](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md), mục 2.

## Ai dùng và cần gì

Người dùng chính là vận hành. Leader vận hành, kế toán đối soát và creator được lợi gián tiếp. Mỗi nhu cầu dưới đây viết theo dạng "Tôi là…, tôi muốn…, để…".

| # | Vai trò | Tôi muốn | Để |
| --- | --- | --- | --- |
| US1 | Vận hành | Mở admin là thấy ngay có bao nhiêu event × nguồn đang "Sự cố" | Không phải đợi creator khiếu nại mới biết |
| US2 | Vận hành | Mỗi ngày vào một giờ cố định, mở một danh sách video cần xử lý, xếp theo hạn | Xử lý đủ trước khi event kết thúc hoặc chốt kỳ |
| US3 | Vận hành | Biết lý do từng video bị lỗi (giới hạn tốc độ, view 0, video bị xoá, hết token…) | Chọn đúng cách xử lý, không đoán |
| US4 | Vận hành | Bấm "Crawl lại" cho một hoặc nhiều video | Không phải nhờ dev chạy tay |
| US5 | Vận hành | Nhập view tay **cho đúng ngày bị lỡ**, với mọi nguồn | Biểu đồ, thưởng mốc view và ngân sách tính đúng ngày |
| US6 | Vận hành | Đánh dấu "đã xử lý" hoặc "bỏ qua" kèm ghi chú (và ảnh chụp nếu cần) | Có bằng chứng khi creator khiếu nại |
| US7 | Leader vận hành | Xem ai xử lý gì, lúc nào; thấy video nào đã quá hạn | Phân công và kiểm soát SLA 24 giờ |
| US8 | Kế toán đối soát | Biết trước ngày chốt kỳ còn video nào thiếu số | Không chốt kỳ trên số liệu thiếu |
| US9 | Creator | Được nhắc kết nối lại TikTok khi token hết hạn | Không bị mất view, mất thưởng |

Vận hành chỉ thấy event của ADV mình được phân, giống các màn admin khác.

## Màn Theo dõi crawl gồm những gì

Màn hình có hai phần: **Tổng quan** cho biết crawl đang khoẻ hay không, **Danh sách cần xử lý** cho biết cụ thể video nào cần làm gì. Menu admin hiện số đếm event × nguồn đang "Sự cố" để vận hành thấy ngay khi đăng nhập.

### Phần 1: Tổng quan

Mỗi dòng là một cặp event × nguồn đang chạy, ví dụ "Event Vietjet × TikTok".

| Cột | Vận hành đọc thế nào |
| --- | --- |
| Đợt crawl gần nhất | Giờ bắt đầu, kết thúc. Quá giờ mà chưa chạy thì hiện "Không chạy" |
| Đã gửi / thành công / lỗi | Số video trong đợt gần nhất |
| Gửi lại hết lượt | Số video đã gửi lại 3 lần vẫn lỗi |
| Đang chờ kết quả | Số video đã gửi nhưng chưa có kết quả, kèm thời gian chờ lâu nhất |
| % cập nhật 24 giờ | Tỉ lệ video có view mới trong 24 giờ qua. Mục tiêu ≥ 98% |
| Trạng thái | **Bình thường / Cần chú ý / Sự cố**, theo ngưỡng vận hành cấu hình |

Trên mỗi dòng có nút **Crawl lại cả event × nguồn**, dùng sau khi kỹ thuật báo đã khắc phục sự cố hàng loạt.

### Phần 2: Danh sách cần xử lý

Mỗi dòng là một video. Video tự vào danh sách khi gặp một trong các lý do dưới đây. Video tự rời danh sách khi lần crawl sau thành công hoặc vận hành đánh dấu xong.

| Lý do hiển thị | Nghĩa là | Ai xử lý | Cách xử lý |
| --- | --- | --- | --- |
| Không có số trong ngày | Video đang chạy không có view mới trong chu kỳ ngày (12:00 hôm trước đến 12:00 hôm nay) | Vận hành | Crawl lại; vẫn không có thì nhập view tay cho đúng ngày |
| Giới hạn tần suất | Lỗi phía hệ thống mình: gửi quá nhanh, bị chặn tạm thời, đã gửi lại hết lượt | Hệ thống tự gửi lại; vận hành nếu vẫn lỗi | Crawl lại sau; vẫn lỗi thì nhập view tay |
| Lỗi nhà cung cấp | Dịch vụ crawl của vendor báo lỗi hoặc không trả kết quả | Vận hành; kỹ thuật báo vendor nếu kéo dài quá 1 ngày | Crawl lại; vẫn lỗi thì nhập view tay |
| Link bị chặn | Nền tảng chặn truy cập link (riêng tư, giới hạn vùng, chặn bot) | Vận hành | Mở link. Xem được thì nhập view tay và báo kỹ thuật; link sai thì yêu cầu creator sửa |
| Video bị xoá | Video không còn trên nền tảng | Vận hành | Xác nhận đã xoá. Hệ thống giữ view đã ghi, không thu hồi thưởng đã trả, ngừng crawl video này |
| View = 0 hoặc trống | Dịch vụ trả kết quả nhưng không có số view | Vận hành | Mở link kiểm tra, nhập view tay |
| Token TikTok hết hạn | Creator cần kết nối lại TikTok | Vận hành; creator được nhắc tự động | Trong lúc chờ, nhập view tay |
| View giảm | Lần crawl này view thấp hơn lần trước | Vận hành | Kiểm tra trên nền tảng; hệ thống không ghi số âm |

Lỗi hàng loạt (cả một nguồn hoặc cả đợt crawl hỏng) không đổ vào danh sách từng video. Lỗi này hiện thành "Sự cố" ở Tổng quan và kỹ thuật xử lý. Khi mã lỗi trả về không đủ để phân biệt "Link bị chặn" với "Video bị xoá", hệ thống hiện "Không tìm thấy video" và vận hành chọn loại đúng khi xử lý.

Danh sách có các cột: video, link, creator, event, nguồn, lý do, lần crawl thành công cuối, lỗi gần nhất, số ngày chưa cập nhật, **hạn xử lý**, người xử lý, ghi chú.

- **Hạn xử lý** là ngày sớm hơn giữa ngày kết thúc event và ngày chốt kỳ đối soát. Với video thiếu số ngày cuối của event đã kết thúc, hạn là ngày chốt kỳ. Danh sách xếp theo hạn này.
- Lọc được theo event, nguồn, lý do, ADV.
- Mọi thao tác được lưu lịch sử: ai, lúc nào, làm gì.

### Quy tắc nghiệp vụ

| Chủ đề | Quy tắc |
| --- | --- |
| Chu kỳ ngày | Từ 12:00 hôm trước đến 12:00 hôm nay, cấu hình được. Chu kỳ này chứa đủ 2 đợt crawl của mọi nguồn |
| Nút Crawl lại | Gọi crawl ngay, không chờ đợt sau. Kết quả được ghi ở lượt xử lý kế tiếp (phút 50 mỗi giờ) |
| View nhập tay | Ghi vào **ngày hiệu lực** vận hành chọn, áp dụng cho mọi nguồn. Tính điểm, thưởng mốc view và ngân sách như view crawl được của ngày đó |
| Dữ liệu crawl về trễ | Số view của một ngày cũ có thể về trễ (đã ghi nhận trễ tới 30 ngày) và ghi đè số đã có. **Ngày đã nhập tay thì dữ liệu crawl về trễ không ghi đè.** Hệ thống lưu số về trễ vào lịch sử của video để đối chiếu khi có khiếu nại |
| Bằng chứng | Bắt buộc đính ảnh chụp màn hình số view khi nhập tay |
| Đối soát | Mỗi bản ghi view mang nguồn "Crawl" hoặc "Nhập tay", kèm người nhập và ảnh. Báo cáo đối soát lọc riêng được view nhập tay |
| Hôm nay lỗi, mai crawl được | View của ngày lỗi dồn vào ngày crawl được. Video vẫn nằm trong danh sách với lý do "Không có số trong ngày" cho đến khi vận hành nhập view cho ngày thiếu (hệ thống trừ phần đó khỏi ngày bị dồn) hoặc chọn Bỏ qua để chấp nhận dồn |
| Hôm nay crawl được, mai lỗi | Số đã ghi giữ nguyên; video vào danh sách theo loại lỗi |
| Video bị xoá | Giữ nguyên view đã ghi, không thu hồi thưởng đã trả, ngừng crawl video đó |
| Event kết thúc | Dừng crawl đúng ngày kết thúc, không crawl qua ngày kết thúc. Nếu đợt crawl cuối của ngày kết thúc bị lỗi hoặc thiếu, video vẫn vào danh sách với lý do "Không có số trong ngày" và vận hành nhập view tay cho ngày kết thúc, trước ngày chốt kỳ |

### Thứ tự làm

| Đợt | Vận hành nhận được | Việc phía kỹ thuật |
| --- | --- | --- |
| P0 – Phát hiện và xử lý từng video | Màn Tổng quan và Danh sách cần xử lý; phát hiện video không có số trong chu kỳ ngày; 8 lý do kể trên; Crawl lại gọi ngay (từng video, hàng loạt, cả event × nguồn); nhập view tay chọn ngày hiệu lực, đủ mọi nguồn, bắt buộc ảnh; đánh dấu đã xử lý; creator được nhắc kết nối lại TikTok | Ghi trạng thái crawl từng video; phân loại lỗi theo mã trả về; đánh dấu nguồn view "Crawl" / "Nhập tay"; đặt thời gian chờ tối đa; job không còn "chết lặng lẽ" |
| P1 – Tự phục hồi | Ít video phải xử lý tay hơn | Dọn kết quả treo; tự gửi lại theo nhịp dài hơn khi bị giới hạn tần suất; khoá chạy dùng chung giữa các máy chủ |
| P2 – Khắc phục hàng loạt | Bù view theo ngày cho cả event (xem trước, duyệt, hoàn tác); runbook và phân công | Chặn view giảm; giữ log 90 ngày |

Phát hiện thiếu số trong ngày và nhập view đúng ngày được đưa lên P0 vì đây là bài toán gốc của tính năng. Thiếu hai phần này thì thưởng, ngân sách và đối soát vẫn sai ngày.

Ngoài phạm vi: tự crawl Instagram và Shopee; gửi cảnh báo qua Telegram (thay bằng màn hình trong admin).

## Cách dùng màn hình trong công việc hằng ngày

Vận hành kiểm tra màn Theo dõi crawl mỗi ngày vào một giờ cố định, sau mốc chốt chu kỳ 12:00. Giờ cụ thể còn chờ chốt (xem Câu hỏi mở).

### Quy trình kiểm tra hằng ngày

1. Mở admin, nhìn số đếm "Sự cố" trên menu Theo dõi crawl.
2. Vào Tổng quan. Dòng nào ở "Sự cố" hoặc "Không chạy" là cả một nguồn lỗi hàng loạt: báo ngay kỹ thuật, chưa cần xử lý từng video. Khi kỹ thuật báo đã khắc phục, bấm **Crawl lại cả event × nguồn**.
3. Vào Danh sách cần xử lý, lọc theo ADV mình phụ trách. Danh sách đã xếp video sắp tới hạn lên đầu.
4. Chọn các video lý do "Không có số trong ngày", "Giới hạn tần suất", "Lỗi nhà cung cấp", bấm **Crawl lại hàng loạt**. Hệ thống gọi crawl ngay; kết quả có sau lượt xử lý kế tiếp (phút 50 mỗi giờ).
5. Với video còn lại, hoặc video crawl lại vẫn lỗi, xử lý theo từng tình huống bên dưới.
6. Mỗi video xử lý xong: đánh dấu "Đã xử lý" hoặc "Bỏ qua", ghi chú lý do.
7. Cuối buổi, kiểm tra không còn video nào quá hạn xử lý.

### Xử lý theo tình huống

| Tình huống | Các bước |
| --- | --- |
| Crawl lại vẫn lỗi | Mở link video, đọc số view trên nền tảng → chụp màn hình → Nhập view tay, chọn ngày hiệu lực, đính ảnh → Đã xử lý |
| Hôm nay lỗi, mai crawl được | Video vẫn ở danh sách lý do "Không có số trong ngày". Có ảnh hoặc số của ngày thiếu → nhập view cho ngày đó, hệ thống tự trừ khỏi ngày bị dồn. Không có → Bỏ qua, ghi chú "chấp nhận dồn" |
| View = 0 | Mở link. View thật khác 0 → nhập view tay kèm ảnh. View thật bằng 0 → Bỏ qua, ghi chú "view thật = 0" |
| Link bị chặn | Mở link. Xem được → nhập view tay kèm ảnh, báo kỹ thuật. Link sai hoặc để riêng tư → yêu cầu creator sửa |
| Video bị xoá | Mở link xác nhận đã xoá → Đã xử lý. Hệ thống giữ view đã ghi, không thu hồi thưởng đã trả, ngừng crawl video |
| Token TikTok hết hạn | Kiểm tra creator đã nhận nhắc kết nối lại → trong lúc chờ, nhập view tay → creator kết nối xong thì video tự rời danh sách |
| View giảm | Kiểm tra video trên nền tảng; ghi chú nguyên nhân. Hệ thống không ghi số âm |
| Cả event lỡ nhiều ngày (từ P2) | Mở Bù view theo ngày → chọn event, khoảng ngày → xem trước cách chia view → gửi duyệt → áp dụng |
| Event sắp kết thúc, vừa kết thúc hoặc sắp chốt kỳ | Lọc theo event → xử lý hết trước hạn. Sau ngày kết thúc, kiểm tra danh sách ở mốc 12:00 hôm sau: video thiếu số ngày cuối thì nhập view tay cho ngày kết thúc → báo kế toán khi danh sách của event trống |

View nhập tay được tính thưởng và đối soát theo mục Quy tắc nghiệp vụ ở trên.

## Đo thành công, rủi ro và việc còn mở

Tính năng thành công khi lỗi crawl hiện trên màn hình trong 2 giờ và không video nào quá hạn xử lý. Ba câu hỏi nghiệp vụ cần chốt trước khi dev bắt đầu P0.

### Chỉ số

| Chỉ số | Hiện tại | Mục tiêu |
| --- | --- | --- |
| Từ lúc crawl hỏng đến lúc hiện trên màn hình | Không có màn hình | < 2 giờ |
| Từ lúc video vào danh sách đến lúc được xử lý | Không đo được | < 24 giờ và trước hạn xử lý |
| % video đang chạy có view mới trong 24 giờ | Không đo được | ≥ 98% |
| Video quá hạn mà còn trong danh sách | Không đo được | 0 |
| Cách khắc phục khi lỡ ngày crawl | Dev viết script riêng | Thao tác trên admin |

### Rủi ro

| Rủi ro | Ảnh hưởng | Cách giảm |
| --- | --- | --- |
| P0 lớn hơn phân tích ban đầu (thêm chu kỳ ngày, ngày hiệu lực, phân loại lỗi) | Ra mắt chậm hơn dự kiến | Ước lượng lại P0; nếu cần thì tách P0a (phát hiện, danh sách, crawl lại) và P0b (nhập view đúng ngày, phân loại lỗi) |
| Danh sách quá dài khi một nguồn lỗi hàng loạt | Vận hành quá tải, bỏ sót video quan trọng | Lỗi hàng loạt chỉ hiện "Sự cố" ở Tổng quan; sau khi khắc phục dùng Crawl lại cả event × nguồn |
| View nhập tay sai hoặc bị lợi dụng | Trả thưởng sai, khiếu nại | Bắt buộc ảnh chụp; lưu người nhập; đối soát lọc riêng view nhập tay |
| Mã lỗi từ nền tảng không đủ để phân loại đúng | Vận hành chọn sai cách xử lý | Hiện "Không tìm thấy video" khi không chắc, vận hành chọn loại khi xử lý |
| Ngưỡng "Cần chú ý / Sự cố" chưa có số cụ thể | Báo động quá nhiều hoặc quá ít | Chốt ngưỡng mặc định trước khi dev, chạy thử 2 tuần rồi chỉnh |
| Chưa có người trực và runbook | Có màn hình nhưng không ai xử lý | Phân công người xử lý theo ADV ngay khi ra P0 |

### Câu hỏi mở

- [ ] Giờ vận hành kiểm tra danh sách hằng ngày (sau mốc 12:00).
- [ ] Ngưỡng "Cần chú ý / Sự cố" và thời gian chờ kết quả tối đa trước khi tính là "Lỗi nhà cung cấp".
- [ ] Nhập view cho ngày cũ khi ngân sách event đã hết hoặc thưởng mốc view đã hết hạn thì xử lý thế nào.

### Bước tiếp theo

- [ ] PO chi tiết hoá BRD theo từng tình huống người dùng. Dev viết phân tích kỹ thuật song song. Hai bên đọc chéo và phản biện.
- [ ] QC lập checklist kiểm thử cho các tình huống crawl lỗi (action item meeting 10/12/2026).
- [ ] Chốt các câu hỏi mở ở trên, rồi ước lượng và xếp lịch P0.

### Nguồn

- [Crawl view: rà soát điểm yếu và đề xuất nâng cấp (PO, 27/11/2026)](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md)
- [Meeting "Rà soát cào dữ liệu video, kiểm thử và mở rộng dán link" (10/12/2026)](https://diso.doraverse.com/meetings/shared/VViWobyM)
