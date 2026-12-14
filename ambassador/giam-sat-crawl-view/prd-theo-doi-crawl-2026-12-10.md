# PRD Theo dõi crawl view – phân tích cho người dùng

| Mục | Nội dung |
| --- | --- |
| Dự án | Ambassador – admin |
| Ngày | 10/12/2026 (cập nhật 14/12/2026) |
| Phiên bản | 1.6 |
| Trạng thái | Nháp, chờ review |
| Người viết | DISO |
| Người review | Huyền (PO) |

## Tóm tắt

Ambassador cần một màn hình **Theo dõi crawl** trong admin. Màn hình này giúp đội vận hành biết ngay video nào không lấy được view và vì sao, để xử lý trước khi chiến dịch kết thúc hoặc chốt kỳ đối soát. Hiện nay crawl lỗi thì không ai biết. Khi đã lỡ ngày thì cũng không có công cụ trên admin để lấy lại số đúng ngày.

| Mục | Nội dung |
| --- | --- |
| Vấn đề | Lỗi crawl không có cảnh báo. View của ngày bị lỡ dồn vào ngày crawl lại. Ngày cuối của chiến dịch thiếu số thì không ai bù |
| Mục tiêu | Hệ thống **tự phát hiện** video thiếu số liệu, không chờ creator hay vận hành tự thấy (chốt trong họp 10/12/2026) |
| Người dùng chính | Đội vận hành (admin), theo phạm vi ADV mình phụ trách |
| Cách làm | Vận hành kiểm tra một danh sách "cần xử lý" vào **13:00 mỗi ngày**. Chiến dịch đang chạy thì crawl lại. Chiến dịch đã hết hạn thì nhập view tay cho ngày thiếu. Xử lý xong thì video rời danh sách |
| Đo thành công | Sự cố hàng loạt hiện trên màn hình trong 2 giờ. Video thiếu số được phát hiện trước 13:00 hôm sau và được xử lý trước hạn. Ít nhất 98% video đang theo dõi có lần crawl thành công trong 24 giờ |

Tài liệu dựa trên [phân tích crawl view của anh Vĩnh (27/11/2026)](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md), [meeting "Rà soát cào dữ liệu video" (10/12/2026)](https://diso.doraverse.com/meetings/shared/VViWobyM) và review của dev trên PR #47 (11/12 và 14/12).

### Thuật ngữ

| Từ | Nghĩa |
| --- | --- |
| Crawl (cào) | Hệ thống tự vào link video để lấy số view |
| Event | Chiến dịch |
| Mission | Nhiệm vụ có crawl view. Trong tài liệu này, mission được xử lý giống event, trừ phần thưởng (xem quy tắc Mission) |
| Nguồn | Nền tảng: TikTok, YouTube, Facebook… |
| Ngày ghi số | Ngày theo lịch (00:00–24:00, giờ Việt Nam) mà view được ghi vào. Hệ thống lấy theo **ngày gửi yêu cầu crawl**, không theo giờ kết quả trả về. Ví dụ: đợt crawl 23:30 ngày 05/12 có kết quả lúc 00:50 ngày 06/12 thì view vẫn ghi vào ngày 05/12 |
| Có số | Video có ít nhất một lần crawl thành công (trả về số view) trong ngày ghi số. View không tăng vẫn tính là có số |
| Video đang theo dõi | Video chưa bị từ chối, thuộc event/mission đang chạy, nguồn có tự crawl (không gồm Instagram, Shopee). Riêng TikTok: chưa bị "không tìm thấy" từ 3 lần trở lên |
| Event đã hết hạn | Event/mission đã qua ngày kết thúc, hệ thống đã ngừng crawl |
| Kỳ đối soát đã chốt | Kỳ đối soát ở trạng thái **Hoàn thành** |

### Trạng thái các quyết định

Họp 10/12 chỉ chốt ba điều: hệ thống tự phát hiện, vận hành kiểm tra vào một giờ cố định mỗi ngày, và mốc kiểm tra sau 12 giờ trưa. Các điểm còn lại trong biên bản (thưởng và đối soát khi nhập tay, ảnh bằng chứng, nút thử lại, video bị xoá) là chưa chốt.

PO đã chốt thêm như sau.

Ngày 11/12:
- Nhập view tay là tính năng mới cho vận hành.
- Chấp nhận view dồn, nhưng ngày đã nhập tay thì không bị cộng dồn lại.
- Khi bài bị từ chối, thưởng chưa chi bị huỷ.
- Event kết thúc thì dừng crawl.

Ngày 14/12:
- Video bị xoá: giữ như hiện nay. Hệ thống gắn tag, vận hành tự từ chối.
- Nhập view tay **chỉ áp dụng cho content thuộc event đã hết hạn**.
- Bỏ kiểm riêng đợt crawl cuối của ngày kết thúc: ngày kết thúc chỉ vào danh sách khi cả ngày không có lần crawl thành công, giống mọi ngày khác.
- Nhập một tổng cho nhiều ngày thiếu thì hệ thống chia đều phần tăng cho các ngày, dư lẻ dồn vào ngày cuối.
- Quá hạn xử lý thì video không tự rời danh sách mà gắn cờ "Quá hạn".
- Kỳ đối soát đã chốt là kỳ ở trạng thái **Hoàn thành**.
- Nhắc creator khi token TikTok hết hạn: làm trong đợt này, chỉ gửi thông báo trên web, không gửi email.

Email chị Vui về plan tháng 12:
- Lỗi do dữ liệu của creator (link riêng tư, link không tồn tại, link sai…) **không tính vào phạm vi công việc (SOW) của crawl service**.
- Gửi báo cáo chỉ số theo ngày, tuần, tháng qua email cho operation@interspace.vn, để nhận diện bất thường và biết tình trạng xử lý theo tag.
- Sau 1 tháng vận hành, vận hành (Ngân) gửi đánh giá.

Mỗi quy tắc trong tài liệu ghi rõ **Đã chốt** hay **Đề xuất**. Quy tắc "Đề xuất" là cách làm mặc định, ai muốn khác thì góp ý khi review. Câu hỏi chưa có câu trả lời nằm ở mục Câu hỏi mở.

## Crawl view hiện nay chạy thế nào

Hệ thống chỉ crawl cho event/mission đang chạy, tự động 2 lần mỗi ngày cho mỗi nguồn, cách nhau 12 tiếng. Vào phút 50 mỗi giờ, hệ thống xử lý các kết quả đã trả về. View được ghi vào ngày gửi yêu cầu, sau đó hệ thống tính lại số liệu ngày, thưởng và mốc view.

| Giờ crawl (2 đợt/ngày) | Nguồn |
| --- | --- |
| 04:00 và 16:00 | Facebook, FB Reels |
| 05:30 và 17:30 | Threads |
| 07:00 và 19:00 | YouTube, Shorts |
| 08:30 và 20:30 | Facebook Post |
| 10:00 và 22:00 | TikTok của creator đã liên kết tài khoản |
| 11:30 và 23:30 | TikTok còn lại |
| Không tự crawl | Instagram, Shopee: chỉ nhập view tay |

Khi lỗi mạng, bị giới hạn tốc độ hoặc nhà cung cấp lỗi tạm thời, hệ thống gửi lại tối đa 3 lần, cách nhau 5 phút.

### Các luật đang chạy mà tính năng này phải tính tới

| Luật hiện tại | Ảnh hưởng tới tính năng |
| --- | --- |
| Hệ thống chỉ phân biệt được các loại kết quả sau: hết hạn token, không tìm thấy video, view 0 hoặc trống, mã lỗi khác, và lỗi mạng hoặc giới hạn tốc độ sau khi đã gửi lại hết lượt. Hệ thống **không phân biệt được** video bị xoá với link bị chặn | Danh sách chỉ có lý do "Không tìm thấy video". Vận hành mở link rồi chọn loại khi xử lý |
| Video TikTok không tìm thấy 3 lần thì ngừng crawl. Sau đó hệ thống kiểm lại 3 giờ một lần. Đủ 6 lần thì job 04:30 **chỉ gắn tag "khong quet duoc video"**, không tự từ chối bài | Bài không tự bị từ chối. Vận hành xác nhận rồi từ chối bằng thao tác có sẵn. Xem quy tắc Video bị xoá |
| Khi từ chối bài, thưởng chưa chi (trạng thái chờ hoặc chờ duyệt) chuyển "Bị từ chối", số liệu ngày chưa chi cũng chuyển theo. Thưởng đã chi giữ nguyên | Tính năng dùng lại đúng hành vi này, không làm mới |
| Bài bị gỡ hashtag được phát hiện lúc crawl và **tự bị từ chối** | Không phải lỗi crawl, bài không vào danh sách cần xử lý |
| Hệ thống đánh dấu creator TikTok "hết hạn token" khi làm mới token thất bại 2 lần trong 24 giờ. App creator đã hiện nhãn "hết hạn". Trong lúc bị đánh dấu, video của creator đó không được crawl | Tính năng dùng lại cờ này. Thêm thông báo trên web nhắc creator kết nối lại. Xem quy tắc Token TikTok hết hạn |
| Có hai công cụ tay. **Cập nhật thông số**: nhập tổng view, ghi như một lần crawl, chỉ cho Facebook, FB Reels, Instagram, Threads, Shopee. **Cộng trừ thủ công**: cộng hoặc trừ một lượng view, tính riêng, cộng chồng lên số crawl. Cả hai đều ghi vào hôm nay | View nhập tay của tính năng này theo kiểu **Cập nhật thông số**, không theo kiểu Cộng trừ thủ công |
| Bản release có công cụ bù view theo ngày `backfill-daily-view` (AT PR #1543, 27/11). Dev chạy migration theo từng đợt lỗi: chạy thử, duyệt file CSV, áp dụng, có hoàn tác, cần quyền duyệt thưởng. Công cụ không bù ngày trống ở giữa và không áp dụng cho mission | Đây là cách chữa từng vụ, vận hành không tự dùng được. P0 làm **chức năng nhập view tay trên admin**. P2 chỉ làm giao diện trên công cụ backfill có sẵn |
| Thưởng mốc view và số liệu ngày của event chỉ được tính lại cho hôm nay | Nhập cho ngày cũ phải tính lại ngày đó. Xem quy tắc Tính thưởng view nhập tay |
| Chi tiết view theo ngày (flow) của ngày đã kiểm xong bị xoá sau 30 ngày, chỉ còn số tổng theo ngày | Chỉ cho nhập view trong vòng 30 ngày |
| Thời gian lưu dữ liệu: lịch sử crawl theo video 3 ngày, log gửi yêu cầu 30 ngày, kết quả crawl trả về 3 tháng | P0 lấy kết quả trả về (3 tháng) làm lịch sử của video. P2 tăng thời gian lưu log lên 90 ngày |

### Điểm yếu, nhìn từ phía người vận hành

| Vận hành đang gặp | Vì sao | Hậu quả |
| --- | --- | --- |
| Không biết crawl lỗi | Không có cảnh báo nào; lỗi chỉ nằm trong log kỹ thuật | Creator khiếu nại mới phát hiện, thường đã muộn |
| Không biết video nào "lâu rồi chưa có view mới" | Không lưu thời điểm crawl cuối của từng video | Không có cách rà soát chủ động |
| Video trả view 0 bị bỏ qua lặng lẽ | Hệ thống đánh lỗi rồi dừng, không báo ai | Video có view thật nhưng không được ghi |
| Creator TikTok hết hạn token thì ngừng được crawl | Admin không có danh sách, creator chỉ thấy nhãn trong app | Creator mất view, mất thưởng mà vận hành không biết |
| Video TikTok bị gắn tag "khong quet duoc video" | Không có màn nào gom các video này lại | Bài nằm đó, không ai xác nhận và từ chối |
| Job crawl có thể đứng im cả đợt | Không giới hạn thời gian chờ, đợt sau tự bỏ qua | Cả nguồn mất số trong ngày |
| Event kết thúc là ngừng crawl | Đúng thiết kế, nhưng không ai biết khi ngày kết thúc không crawl được lần nào | Ngày cuối thiếu số mà không ai bù |
| Nhập view tay hay crawl lại đều ghi vào **hôm nay** | Công cụ hiện có không chọn được ngày | Event đã kết thúc thì không còn cách nào ghi đúng ngày; muốn sửa phải nhờ dev chạy migration |
| Cập nhật thông số không hỗ trợ TikTok, YouTube, Facebook Post | Giới hạn của công cụ | Ba nguồn lớn nhất không có cách bù tay |

Chi tiết kỹ thuật và vị trí trong code nằm ở [phân tích của anh Vĩnh](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md), mục 2.

## Ai dùng và cần gì

Người dùng chính là vận hành. Leader vận hành, kế toán đối soát và creator được lợi gián tiếp.

| # | Vai trò | Tôi muốn | Để |
| --- | --- | --- | --- |
| US1 | Vận hành | Mở admin là thấy ngay có bao nhiêu cặp event × nguồn đang "Sự cố" | Không phải đợi creator khiếu nại mới biết |
| US2 | Vận hành | Mỗi ngày lúc 13:00, mở một danh sách video cần xử lý, xếp theo hạn | Xử lý đủ trước khi event kết thúc hoặc chốt kỳ |
| US3 | Vận hành | Biết lý do từng video bị lỗi (giới hạn tốc độ, view 0, không tìm thấy, hết token…) | Chọn đúng cách xử lý, không phải đoán |
| US4 | Vận hành | Bấm "Crawl lại" cho một hoặc nhiều video của event đang chạy | Không phải nhờ dev chạy tay |
| US5 | Vận hành | Với event đã hết hạn, nhập view tay **cho đúng ngày bị lỡ**, với mọi nguồn | Biểu đồ, thưởng mốc view và ngân sách tính đúng ngày mà không cần dev chạy migration |
| US6 | Vận hành | Đánh dấu "Đã xử lý" hoặc "Bỏ qua" kèm ghi chú (và ảnh chụp nếu cần) | Có bằng chứng khi creator khiếu nại |
| US7 | Leader vận hành | Xem ai xử lý gì, lúc nào, và thấy video nào đã quá hạn | Phân công và kiểm soát hạn xử lý |
| US8 | Kế toán đối soát | Biết trước ngày chốt kỳ còn video nào thiếu số, và lọc riêng được view nhập tay | Không chốt kỳ trên số liệu thiếu hoặc chưa kiểm |
| US9 | Creator | Được nhắc kết nối lại TikTok trên web khi token hết hạn | Không bị mất view, mất thưởng |
| US10 | Đội vận hành, quản lý | Nhận email báo cáo chỉ số crawl theo ngày, tuần, tháng | Thấy bất thường và tình trạng xử lý mà không cần mở admin |

Vận hành chỉ thấy event của ADV mình được phân, giống các màn admin khác.

## Màn Theo dõi crawl gồm những gì

Màn hình có hai phần:
- **Tổng quan** cho biết crawl đang khoẻ hay không.
- **Danh sách cần xử lý** cho biết cụ thể video nào cần làm gì.

Menu admin hiện số cặp event × nguồn đang "Sự cố", để vận hành thấy ngay khi đăng nhập.

### Phần 1: Tổng quan

Mỗi dòng là một cặp event × nguồn đang chạy, ví dụ "Event Vietjet × TikTok".

| Cột | Vận hành đọc thế nào |
| --- | --- |
| Đợt crawl gần nhất | Giờ bắt đầu và kết thúc. Quá giờ dự kiến 30 phút mà chưa chạy thì hiện "Không chạy" |
| Đã gửi / thành công / lỗi | Số video trong đợt gần nhất |
| Gửi lại hết lượt | Số video đã gửi lại 3 lần vẫn lỗi |
| Đang chờ kết quả | Số video đã gửi nhưng chưa có kết quả, kèm thời gian chờ lâu nhất |
| % cập nhật 24 giờ | Tỉ lệ video đang theo dõi có lần crawl thành công trong 24 giờ qua. Mục tiêu từ 98% trở lên. Không tính video có tag "Lỗi dữ liệu creator" |
| Trạng thái | **Bình thường**, **Cần chú ý** hoặc **Sự cố**, theo ngưỡng ở mục Quy tắc nghiệp vụ |

Trên mỗi dòng có nút **Crawl lại cả event × nguồn**. Vận hành dùng nút này sau khi kỹ thuật báo đã khắc phục sự cố hàng loạt.

### Phần 2: Danh sách cần xử lý

Mỗi dòng là một video. Một video có nhiều lý do cùng lúc thì vẫn là **một dòng**. Dòng đó hiện lý do ưu tiên cao nhất theo bảng dưới (số nhỏ ưu tiên hơn). Các lý do khác hiện ở phần chi tiết.

| Ưu tiên | Lý do hiển thị | Nghĩa là | Ai xử lý | Event đang chạy | Event đã hết hạn |
| --- | --- | --- | --- | --- | --- |
| 1 | Token TikTok hết hạn | Creator bị đánh dấu hết hạn token, video không được crawl | Vận hành nhắc creator kết nối lại | Chờ creator kết nối lại. View của các ngày lỡ dồn vào ngày crawl được | Nhập view tay cho các ngày thiếu |
| 2 | Không tìm thấy video | Nền tảng báo không tìm thấy. Có thể là video bị xoá, link bị chặn (riêng tư, giới hạn vùng, chặn bot) hoặc lỗi tạm thời | Vận hành | Mở link rồi chọn loại: **Đã xoá**: từ chối bài. **Bị chặn**: yêu cầu creator sửa link. **Vẫn xem được**: Crawl lại, báo kỹ thuật | Mở link rồi chọn loại: **Đã xoá**: từ chối bài. **Vẫn xem được**: nhập view tay |
| 3 | View = 0 hoặc trống | Kết quả trả về không có số view | Vận hành | Mở link. View thật khác 0 thì Crawl lại. View thật bằng 0 thì Bỏ qua | Mở link. View thật khác 0 thì nhập view tay. View thật bằng 0 thì Bỏ qua |
| 4 | Lỗi nhà cung cấp | Dịch vụ crawl báo lỗi, hoặc chờ kết quả quá 2 giờ | Vận hành. Kỹ thuật báo nhà cung cấp nếu lỗi kéo dài quá 1 ngày | Crawl lại | Nhập view tay |
| 5 | Giới hạn tần suất | Lỗi phía hệ thống mình: gửi quá nhanh, bị chặn tạm thời, đã gửi lại hết lượt | Hệ thống tự gửi lại; vận hành nếu vẫn lỗi | Crawl lại sau | Nhập view tay |
| 6 | Không có số trong ngày | Video không có số trong một ngày ghi số và tới 13:00 hôm sau vẫn chưa crawl được, dù không có lỗi rõ ràng. Áp dụng cả cho ngày kết thúc event | Vận hành | Crawl lại | Nhập view tay cho ngày thiếu |

"View giảm" (lần crawl này thấp hơn lần trước) thuộc P2, không có trong danh sách P0.

Lỗi hàng loạt (cả một nguồn hoặc cả đợt crawl hỏng) không đổ vào danh sách từng video. Loại lỗi này hiện là "Sự cố" ở Tổng quan và do kỹ thuật xử lý.

Danh sách có các cột:
- video, link, creator, event/mission, nguồn;
- event **đang chạy / đã hết hạn**;
- lý do, ngày thiếu số;
- lần crawl thành công cuối, lỗi gần nhất, số ngày chưa cập nhật;
- **hạn xử lý**, người xử lý, ghi chú.

Cách dùng danh sách:
- Lọc được theo event, nguồn, lý do, ADV, trạng thái event và trạng thái xử lý.
- Mọi thao tác được lưu lịch sử: ai làm, lúc nào, làm gì, số view trước và sau.
- Nếu hai người cùng mở một video, người bấm xử lý trước được gắn tên. Người sau thấy "Đang được xử lý bởi …" và không ghi đè được.

### Vào và rời danh sách

| Sự kiện | Kết quả |
| --- | --- |
| Lỗi theo lý do 1–5 | Video vào danh sách ngay khi kết quả được xử lý (phút 50). Riêng TikTok "không tìm thấy" thì vào từ lần thứ 3 |
| 13:00 mỗi ngày | Hệ thống kiểm ngày ghi số hôm qua. Video không có số hôm qua **và** từ đó tới 13:00 hôm nay chưa crawl thành công lần nào thì vào danh sách với lý do 6, kèm "ngày thiếu số". Nếu đã crawl thành công sau đó thì view đã dồn vào ngày crawl được, video không vào danh sách. Yêu cầu crawl đã gửi nhưng chờ chưa tới 2 giờ thì chưa tính là thiếu số |
| Crawl lại thành công | Video tự rời danh sách. View của ngày thiếu dồn vào ngày crawl được |
| Vận hành chọn Đã xử lý hoặc Bỏ qua | Video rời danh sách. Những ngày sau hệ thống vẫn kiểm bình thường, có lỗi mới thì video vào lại |
| Quá hạn xử lý mà chưa xử lý xong | Video **không** tự rời danh sách. Video được gắn cờ "Quá hạn" và xếp lên đầu danh sách |
| Không còn xử lý được: bài bị từ chối, kỳ đối soát chứa ngày thiếu đã Hoàn thành, hoặc ngày thiếu đã quá 30 ngày | Video tự rời danh sách, trạng thái "Tự đóng", ghi lý do |

### Quy tắc nghiệp vụ

| Chủ đề | Quy tắc | Trạng thái |
| --- | --- | --- |
| Phát hiện tự động | Hệ thống tự phát hiện video thiếu số, không chờ creator hay vận hành | Đã chốt (họp 10/12) |
| Giờ kiểm tra | Hệ thống chốt danh sách lúc 13:00, sau khi kết quả của đợt crawl 11:30 đã được xử lý lúc 12:50. Vận hành kiểm tra từ 13:00 | Đã chốt khung "giờ cố định, sau 12 giờ trưa" (họp 10/12). Mốc 13:00 là đề xuất |
| Đơn vị kiểm | Kiểm theo ngày ghi số (00:00–24:00, lấy theo ngày gửi yêu cầu), cùng đơn vị với số liệu ngày, thưởng và ngân sách. Lúc 13:00 hôm nay kiểm ngày hôm qua | Đề xuất |
| Yêu cầu đang chờ | Lúc 13:00, yêu cầu crawl đã gửi nhưng chờ chưa tới 2 giờ thì chưa tính là "Không có số trong ngày". Quá 2 giờ vẫn chưa có kết quả thì video vào danh sách với lý do "Lỗi nhà cung cấp" | Đề xuất (review dev 14/12) |
| Ngưỡng trạng thái event × nguồn | **Cần chú ý**: tỉ lệ lỗi của đợt từ 5%, hoặc % cập nhật 24 giờ dưới 98%. **Sự cố**: tỉ lệ lỗi từ 30%, đợt "Không chạy", hoặc đợt không gửi được yêu cầu nào. Ngưỡng cấu hình được, chạy thử 2 tuần rồi chỉnh | Đề xuất |
| Nút Crawl lại | Gọi crawl ngay, không chờ đợt sau. Kết quả được ghi ở lượt xử lý kế tiếp (phút 50), vào ngày gửi yêu cầu. Chỉ dùng được cho event/mission đang chạy | Đề xuất |
| Nhập view tay chỉ cho event đã hết hạn | Chỉ nhập view tay được cho content thuộc event/mission **đã hết hạn**. Event đang chạy thì không có nút nhập tay: vận hành Crawl lại hoặc chờ đợt sau, view của ngày lỡ dồn vào ngày crawl được | Đã chốt (PO 14/12) |
| View nhập tay | Đây là tính năng mới trên admin cho vận hành, không phải công cụ backfill của dev. Số nhập là **tổng view của video tại cuối ngày hiệu lực**, thay cho lần crawl của ngày đó, giống công cụ Cập nhật thông số hiện có. Áp dụng cho mọi nguồn. Số nhập được ghi theo đúng đường của một lần crawl: view theo ngày, số liệu ngày, thưởng, mốc view. Ví dụ ở bảng dưới | Đã chốt là tính năng mới (PO 11/12). Cách ghi số là đề xuất |
| Ngày hiệu lực | Vận hành chọn ngày, mặc định là ngày thiếu số. Ngày chọn được phải thoả cả năm điều kiện: nằm trong thời gian event/mission chạy; **sau ngày đó chưa có lần crawl thành công** (nếu đã có thì view đã dồn, không nhập lại); trong vòng 30 ngày; kỳ đối soát chứa ngày đó chưa ở trạng thái Hoàn thành; ngày đó thuộc khoảng thời gian và event của kỳ. Hệ thống kiểm lại các điều kiện này **ngay lúc lưu**, không chỉ lúc mở màn hình | Đề xuất |
| Nhập nhiều ngày | Khi video thiếu nhiều ngày liền nhau, vận hành nhập **một tổng view hiện tại** và chọn các ngày thiếu. Hệ thống chia đều phần tăng (tổng nhập trừ tổng đã ghi trước ngày thiếu đầu tiên) cho các ngày đó, phần dư lẻ dồn vào ngày cuối. Ví dụ: tổng đã ghi tới hết 02/12 là 10.000, thiếu 03/12–05/12, nhập 13.000 thì mỗi ngày 1.000. Vận hành xem trước số chia cho từng ngày rồi mới lưu | Đã chốt (PO 14/12) |
| Tính thưởng view nhập tay | Tính điểm, thưởng mốc view và ngân sách như view crawl được của ngày hiệu lực. Hệ thống tính lại thưởng mốc view và số liệu ngày của event cho ngày đó | Đề xuất (họp 10/12 nêu là chưa rõ) |
| Mission | Nhập view tay cho mission chỉ cập nhật số liệu. Thưởng mission cố định theo bài nên không thay đổi | Đề xuất (review dev 14/12) |
| Nhập cho ngày cũ khi ngân sách đã hết hoặc mốc thưởng đã hết hạn | Vẫn ghi view vào ngày hiệu lực để biểu đồ và đối soát đúng, nhưng không phát sinh thưởng mới. Dòng được gắn cờ "Không phát sinh thưởng" để kế toán xem | Đề xuất |
| Kiểm soát nhập tay | Cần quyền riêng "Nhập view tay" trong phân quyền admin. Không nhập được số thấp hơn tổng view đã ghi trước ngày hiệu lực. Nếu phần tăng của ngày vượt 50% so với tổng đã ghi, bản ghi phải được người có quyền duyệt thưởng duyệt trước khi ghi | Đề xuất |
| Bằng chứng | Bắt buộc đính ảnh chụp màn hình số view khi nhập tay | Đề xuất (họp 10/12 nêu là câu hỏi) |
| Đối soát | Mỗi bản ghi view mang nguồn "Crawl" hoặc "Nhập tay", kèm người nhập, người duyệt (nếu có) và ảnh. Báo cáo đối soát lọc riêng được view nhập tay | Đề xuất |
| Kết quả crawl về sau ngày đã nhập tay | Không thay số đã nhập tay của ngày đó, kể cả kết quả về trễ của một yêu cầu gửi trong ngày đó. Nếu sau này video còn được crawl, lần crawl đó **không cộng dồn lại phần view của ngày đã nhập tay**, chỉ tính phần tăng so với số đã nhập. Kết quả crawl vẫn được lưu trong lịch sử của video để đối chiếu khi có khiếu nại | Đã chốt (PO 11/12) |
| Hôm nay lỗi, mai crawl được | Chấp nhận view dồn: view của ngày lỗi dồn vào ngày crawl được, không tách lại về ngày lỗi. Video tự rời danh sách khi crawl được | Đã chốt (PO 11/12) |
| Hôm nay crawl được, mai lỗi | Số đã ghi giữ nguyên. Video vào danh sách theo loại lỗi | Đề xuất |
| Video bị xoá | Giữ như hiện nay. Video TikTok không tìm thấy 3 lần thì vào danh sách với lý do "Không tìm thấy video". Đủ 6 lần thì hệ thống gắn tag "khong quet duoc video", **không tự từ chối**. Vận hành mở link, xác nhận đã xoá, rồi từ chối bài bằng thao tác có sẵn. Nguồn khác làm tương tự. Khi từ chối: thưởng chưa chi (chờ, chờ duyệt) chuyển "Bị từ chối", số liệu ngày chưa chi chuyển theo; thưởng đã chi không thu hồi; view đã ghi giữ nguyên trong báo cáo | Đã chốt (PO 14/12) |
| Token TikTok hết hạn | Dùng cờ hết hạn token có sẵn (làm mới thất bại 2 lần trong 24 giờ). Video của creator bị đánh dấu vào danh sách với lý do 1. Event đang chạy: chờ creator kết nối lại, view của các ngày lỡ dồn vào ngày crawl được. Event đã hết hạn: nhập view tay cho các ngày thiếu. Khi creator bị đánh dấu hết hạn token, hệ thống gửi **thông báo trên web** nhắc creator kết nối lại; không gửi email | Đã chốt phần nhắc creator (PO 14/12); còn lại là đề xuất |
| Event kết thúc | Dừng crawl đúng ngày kết thúc, không crawl qua ngày kết thúc. Ngày kết thúc được kiểm như mọi ngày khác: chỉ vào danh sách (lý do 6, lúc 13:00 hôm sau) khi **cả ngày không có lần crawl thành công**; khi đó vận hành nhập view tay cho ngày kết thúc. Ngày kết thúc đã có ít nhất một lần crawl thành công thì không vào danh sách, kể cả khi đợt cuối bị lỗi. View từ lần crawl thành công cuối tới 24:00 ngày kết thúc không được tính; đây là giới hạn sẵn có của thiết kế (đợt cuối của Facebook là 16:00, YouTube 19:00, TikTok 23:30). Cách này khớp với `backfill-daily-view`: ngày đã có dữ liệu thì không bù. Nút Crawl lại bị khoá với event đã kết thúc | Đã chốt (PO 11/12: dừng crawl, không crawl thêm 5 ngày; PO 14/12: bỏ kiểm riêng đợt cuối) |
| Hạn xử lý | Event/mission đang chạy: 24 giờ kể từ lúc video vào danh sách. Event đã hết hạn: 2 ngày sau ngày kết thúc (cấu hình được), để kịp trước khi kế toán chốt kỳ. Danh sách xếp theo hạn. Quá hạn thì video gắn cờ "Quá hạn", vẫn nằm trong danh sách và được xếp lên đầu | Đề xuất; phần quá hạn không tự rời đã chốt (PO 14/12) |
| Instagram, Shopee | Không tự crawl nên không vào lý do 6 và không tính vào % cập nhật | Đề xuất |
| Lỗi do dữ liệu creator | Khi xử lý, vận hành chọn loại lỗi. Ba loại **Link riêng tư**, **Link không tồn tại** (gồm video đã xoá) và **Link sai** được gắn tag "Lỗi dữ liệu creator". Video có tag này không tính vào SOW của crawl service: không tính vào % cập nhật 24 giờ, tỉ lệ lỗi của đợt và các chỉ số chất lượng crawl. Video vẫn nằm trong danh sách cho tới khi được xử lý (creator sửa link hoặc bài bị từ chối). Hệ thống không tự phân biệt được các loại này nên tag do vận hành gắn | Theo email chị Vui (plan tháng 12) |
| Tag tình trạng xử lý | Mỗi video trong danh sách mang hai tag. **Loại lỗi**: Lỗi crawl (lý do 1, 3–6 và "Vẫn xem được") hoặc Lỗi dữ liệu creator. **Trạng thái**: Chưa xử lý, Đang xử lý, Đã xử lý, Bỏ qua, Tự đóng; kèm cờ "Quá hạn" khi qua hạn xử lý. Lọc và đếm được theo tag trên màn hình và trong báo cáo email | Theo email chị Vui (plan tháng 12); chi tiết là đề xuất |
| Báo cáo email | Hệ thống tự gửi báo cáo cho operation@interspace.vn: **hằng ngày** (sau giờ kiểm 13:00), **hằng tuần** (sáng thứ Hai) và **hằng tháng** (ngày 1). Nội dung: % cập nhật 24 giờ, tỉ lệ lỗi theo nguồn, số cặp event × nguồn ở trạng thái Cần chú ý / Sự cố; số video vào danh sách theo lý do; số video theo tag loại lỗi và trạng thái; số video quá hạn; số view nhập tay; link về màn Theo dõi crawl. Báo cáo tuần và tháng thêm xu hướng so với kỳ trước. Team anh Vĩnh phụ trách | Theo email chị Vui (plan tháng 12); giờ gửi và nội dung là đề xuất |

### Ví dụ

Các ví dụ dưới đây dùng một video có 10.000 view tính tới hết ngày 01/12.

**Trường hợp A: event đang chạy, lỡ một ngày, hôm sau crawl được.** Không nhập tay.

| Ngày | Chuyện xảy ra | View ghi nhận của ngày |
| --- | --- | --- |
| 02/12 | Crawl lỗi cả ngày | Chưa có |
| 03/12, 11:30 | Crawl được, tổng 13.000 | 03/12: 3.000 (dồn cả phần của 02/12) |
| 03/12, 13:00 | Sau ngày thiếu đã có lần crawl thành công, chấp nhận dồn | Video không vào danh sách |

**Trường hợp B: event đang chạy, crawl lại vẫn lỗi.** Không nhập tay vì event còn chạy.

| Ngày | Chuyện xảy ra | View ghi nhận của ngày |
| --- | --- | --- |
| 02/12 | Crawl lỗi cả ngày | Chưa có |
| 03/12, 13:00 | Video vào danh sách: thiếu số ngày 02/12. Vận hành Crawl lại, vẫn lỗi | 03/12: chưa có |
| 04/12, 07:00 | Crawl được, tổng 14.000 | 04/12: 4.000 (dồn cả 02/12 và 03/12). Video tự rời danh sách |

**Trường hợp C: ngày kết thúc không crawl được lần nào.** Event kết thúc ngày 05/12. Video có tổng 11.000 tới hết ngày 04/12.

| Ngày | Chuyện xảy ra | View ghi nhận của ngày |
| --- | --- | --- |
| 05/12, 11:30 | Crawl lỗi | Chưa có |
| 05/12, 23:30 | Đợt cuối cũng lỗi | Chưa có |
| 06/12 | Event đã kết thúc, hệ thống không crawl nữa | |
| 06/12, 13:00 | Video vào danh sách: lý do "Không có số trong ngày", ngày thiếu số 05/12 | |
| 06/12, 14:00 | Vận hành mở link, nhập tổng 12.500 cho ngày 05/12, kèm ảnh có giờ chụp | 05/12: 1.500 (12.500 trừ 11.000). Số này có thể gồm view sau khi event kết thúc; đã chấp nhận (xem Rủi ro) |
| 06/12, 14:50 | Kết quả trễ của đợt 23:30 ngày 05/12 trả về 12.400 | 05/12: vẫn 1.500. Kết quả trễ chỉ được lưu vào lịch sử |

Trong cả ba trường hợp, không có view nào bị đếm hai lần.

Nếu ngày 05/12 đợt 11:30 crawl được tổng 11.800 còn đợt 23:30 lỗi thì ngày 05/12 đã có số (800), video **không** vào danh sách. View sau 11:30 ngày 05/12 không được tính, đúng như thiết kế hiện tại.

Nếu event kết thúc khi video vẫn đang lỗi (ví dụ creator chưa kết nối lại TikTok), sau ngày kết thúc vận hành nhập view tay cho các ngày thiếu, theo quy tắc Nhập nhiều ngày.

### Thứ tự làm

| Đợt | Vận hành nhận được | Việc phía kỹ thuật |
| --- | --- | --- |
| P0 – Phát hiện và xử lý từng video | Màn Tổng quan và Danh sách cần xử lý; kiểm 13:00 theo ngày ghi số, gồm cả ngày kết thúc event; 6 lý do kể trên; Crawl lại gọi ngay (từng video, hàng loạt, cả event × nguồn) cho event đang chạy; nhập view tay cho event đã hết hạn (chọn ngày hiệu lực, đủ mọi nguồn, bắt buộc ảnh, có quyền riêng, duyệt khi vượt ngưỡng); đánh dấu Đã xử lý / Bỏ qua | Ghi trạng thái crawl từng video; phân loại lỗi theo mã trả về; đánh dấu nguồn view "Crawl" / "Nhập tay"; ghi số nhập tay theo đường của crawl (view theo ngày, số liệu ngày, thưởng, mốc view) cho ngày hiệu lực; kiểm kỳ đối soát đã chốt; dùng lại cờ hết hạn token có sẵn; đặt thời gian chờ tối đa; job không còn "chết lặng lẽ" |
| P0 – Báo cáo và tag | Tag loại lỗi và trạng thái xử lý; báo cáo email ngày, tuần, tháng gửi operation@interspace.vn | Lưu tag theo video; tính chỉ số loại trừ "Lỗi dữ liệu creator"; job gửi email theo lịch |
| P0 – Nhắc creator | Creator nhận thông báo trên web nhắc kết nối lại TikTok khi token hết hạn | Gửi thông báo web khi cờ hết hạn token bật |
| P1 – Tự phục hồi | Ít video phải xử lý tay hơn | Dọn kết quả treo; khi bị giới hạn tần suất thì tự gửi lại với khoảng cách dài hơn; dùng chung khoá chạy giữa các máy chủ |
| P2 – Khắc phục hàng loạt | Bù view theo ngày cho cả event (xem trước, duyệt, hoàn tác); lý do "View giảm"; runbook và phân công | Giao diện admin trên công cụ `backfill-daily-view` có sẵn; chặn view giảm; giữ log 90 ngày |

Phát hiện thiếu số trong ngày và nhập view đúng ngày được đưa lên P0 vì đây là bài toán gốc của tính năng. Nếu thiếu hai phần này thì ngày cuối của event vẫn thiếu số và vẫn phải nhờ dev chạy migration.

Ngoài phạm vi:
- tự crawl Instagram và Shopee;
- nhập view tay cho event đang chạy;
- tự từ chối video bị xoá;
- gửi cảnh báo qua Telegram (thay bằng màn hình trong admin và báo cáo email);
- thay đổi luật tự từ chối bài bị gỡ hashtag.

## Cách dùng màn hình trong công việc hằng ngày

Vận hành kiểm tra màn Theo dõi crawl mỗi ngày lúc 13:00.

### Quy trình kiểm tra hằng ngày

1. Mở admin, xem số "Sự cố" trên menu Theo dõi crawl.
2. Vào Tổng quan. Dòng nào ở trạng thái "Sự cố" hoặc "Không chạy" nghĩa là cả một nguồn lỗi hàng loạt. Báo ngay cho kỹ thuật, chưa cần xử lý từng video. Khi kỹ thuật báo đã khắc phục, bấm **Crawl lại cả event × nguồn**.
3. Vào Danh sách cần xử lý, lọc theo ADV mình phụ trách. Video sắp tới hạn đã được xếp lên đầu.
4. Với **event đang chạy**: chọn các video có lý do "Không có số trong ngày", "Giới hạn tần suất" hoặc "Lỗi nhà cung cấp", rồi bấm **Crawl lại hàng loạt**. Kết quả có sau lượt xử lý kế tiếp (phút 50).
5. Với **event đã hết hạn**: mở link từng video, rồi nhập view tay cho ngày thiếu.
6. Các video còn lại: xử lý theo từng tình huống ở bảng dưới.
7. Mỗi video xử lý xong: đánh dấu "Đã xử lý" hoặc "Bỏ qua", ghi chú lý do.
8. Cuối buổi, kiểm tra không còn video nào quá hạn xử lý.

### Xử lý theo tình huống

| Tình huống | Các bước |
| --- | --- |
| Event đang chạy, crawl lại vẫn lỗi | Báo kỹ thuật nếu nhiều video cùng lỗi. Chờ đợt crawl sau: crawl được thì view dồn vào ngày đó và video tự rời danh sách. Không nhập tay |
| Event đã hết hạn, video thiếu số | Mở link, đọc số view trên nền tảng và chụp màn hình. Nhập view tay, chọn ngày hiệu lực, đính ảnh, rồi đánh dấu Đã xử lý |
| Ngày kết thúc không crawl được lần nào | Kiểm tra danh sách lúc 13:00 hôm sau. Nhập view tay cho ngày kết thúc, ảnh chụp có giờ chụp. Báo kế toán khi danh sách của event đã trống |
| View = 0 | Mở link. Nếu view thật khác 0: event đang chạy thì Crawl lại, event đã hết hạn thì nhập view tay kèm ảnh. Nếu view thật bằng 0 thì Bỏ qua, ghi chú "view thật = 0" |
| Không tìm thấy video | Mở link rồi chọn loại (hệ thống gắn tag "Lỗi dữ liệu creator" cho ba loại đầu). **Đã xoá / không tồn tại**: từ chối bài bằng thao tác có sẵn. **Link riêng tư hoặc link sai**: yêu cầu creator sửa. **Vẫn xem được**: event đang chạy thì Crawl lại và báo kỹ thuật, event đã hết hạn thì nhập view tay |
| Video TikTok có tag "khong quet duoc video" | Mở link xác nhận đã xoá, rồi từ chối bài. Thưởng chưa chi tự chuyển "Bị từ chối" |
| Token TikTok hết hạn | Nhắc creator kết nối lại. Event đang chạy: creator kết nối xong và crawl được thì video tự rời danh sách. Event đã hết hạn: nhập view tay cho các ngày thiếu |
| Số nhập vượt ngưỡng 50% | Nhập như bình thường. Bản ghi chờ duyệt. Người có quyền duyệt thưởng xem ảnh rồi duyệt hoặc từ chối |
| Cả event lỡ nhiều ngày (từ P2) | Mở Bù view theo ngày, chọn event và khoảng ngày, xem trước cách chia view, gửi duyệt, rồi áp dụng |
| Event sắp kết thúc hoặc sắp chốt kỳ | Lọc theo event, Crawl lại hết các video lỗi trước ngày kết thúc. Video còn thiếu sau ngày kết thúc thì nhập view tay trước hạn xử lý |

## Tiêu chí nghiệm thu

| # | Cho trước | Khi | Thì |
| --- | --- | --- | --- |
| AC1 | Video TikTok đang theo dõi; cả hai đợt crawl ngày 02/12 và đợt 11:30 ngày 03/12 đều lỗi | 13:00 ngày 03/12 | Video có trong danh sách, lý do theo lỗi gần nhất, ngày thiếu số 02/12 |
| AC2 | Video crawl thành công ngày 02/12 nhưng view không đổi | 13:00 ngày 03/12 | Video không vào danh sách |
| AC3 | Video Instagram không có số ngày 02/12 | 13:00 ngày 03/12 | Video không vào danh sách và không tính vào % cập nhật |
| AC4 | Video thiếu số 02/12; đợt 11:30 ngày 03/12 crawl được tổng 13.000 | 13:00 ngày 03/12 | Video không vào danh sách; ngày 03/12 ghi 3.000 (dồn cả 02/12) |
| AC5 | Đợt crawl 23:30 ngày 05/12 có kết quả lúc 00:50 ngày 06/12 | Kết quả được xử lý | View ghi vào ngày 05/12 |
| AC6 | Video thiếu số 02/12; đợt 11:30 ngày 03/12 đã gửi yêu cầu, tới 13:00 chưa có kết quả (chờ dưới 2 giờ) | 13:00 ngày 03/12 | Video chưa vào danh sách với lý do "Không có số trong ngày"; quá 2 giờ chưa có kết quả thì vào với lý do "Lỗi nhà cung cấp" |
| AC7 | Event đang chạy, video đang trong danh sách | Vận hành mở chi tiết video | Không có nút Nhập view tay; có nút Crawl lại |
| AC8 | Event kết thúc 05/12; đợt 11:30 ngày 05/12 thành công, đợt 23:30 lỗi | 13:00 ngày 06/12 | Video **không** vào danh sách; ngày 05/12 giữ số của đợt 11:30 |
| AC8b | Event kết thúc 05/12; cả hai đợt crawl ngày 05/12 đều lỗi | 13:00 ngày 06/12 | Video vào danh sách với lý do "Không có số trong ngày", ngày thiếu số 05/12 |
| AC9 | Event kết thúc 05/12; video có 11.000 tới hết 04/12 và không có số ngày 05/12 | Vận hành nhập tổng 12.500 cho 05/12 | Ngày 05/12 = 1.500; số liệu ngày, thưởng và mốc view của 05/12 được tính lại |
| AC10 | Đã nhập tay 12.500 cho 05/12 | Kết quả trễ của đợt 23:30 ngày 05/12 trả về 12.400 | Số của 05/12 không đổi; kết quả trễ có trong lịch sử của video |
| AC11 | Event đã hết hạn; video thiếu số 02/12, ngày 03/12 đã crawl thành công | Vận hành mở Nhập view tay cho 02/12 | Không chọn được ngày 02/12 |
| AC12 | Vận hành mở màn nhập tay cho 05/12; trước khi lưu thì kỳ đối soát chứa 05/12 chuyển sang Hoàn thành | Bấm lưu | Không lưu được, báo kỳ đã chốt |
| AC13 | Event đã hết hạn; tổng đã ghi tới hết 02/12 là 10.000; thiếu 03/12–05/12 | Vận hành nhập tổng 13.000, chọn 3 ngày thiếu | Mỗi ngày 03/12, 04/12, 05/12 ghi 1.000 |
| AC13b | Như AC13 | Vận hành nhập tổng 13.001 | 03/12 và 04/12 ghi 1.000; 05/12 ghi 1.001 |
| AC13c | Video quá hạn xử lý, kỳ đối soát chưa Hoàn thành | Qua hạn | Video vẫn trong danh sách, có cờ "Quá hạn", xếp lên đầu |
| AC13d | Video đang trong danh sách | Kỳ đối soát chứa ngày thiếu chuyển sang Hoàn thành | Video tự rời danh sách, trạng thái "Tự đóng", ghi lý do |
| AC14 | Video có tổng đã ghi 10.000 | Vận hành nhập 9.000 | Không lưu được, báo số nhập thấp hơn số đã ghi |
| AC15 | Video có tổng đã ghi 10.000 | Vận hành nhập 16.000 cho một ngày | Bản ghi chờ người có quyền duyệt thưởng duyệt; chưa tính view và thưởng cho tới khi được duyệt |
| AC16 | Nhân viên không có quyền "Nhập view tay" | Mở danh sách | Không thấy nút Nhập view tay |
| AC17 | Nhập view tay không đính ảnh | Bấm lưu | Không lưu được |
| AC18 | Event đã kết thúc 05/12 | Mở video của event đó | Nút Crawl lại bị khoá; nhập tay chỉ chọn được ngày trong thời gian event |
| AC19 | Nhập view cho ngày mà mốc thưởng đã hết hạn | Lưu | View ghi vào ngày đó, không phát sinh thưởng mới, dòng có cờ "Không phát sinh thưởng" |
| AC20 | Mission đã hết hạn, video thiếu số một ngày | Vận hành nhập view tay | Số liệu ngày được cập nhật; thưởng mission không đổi |
| AC21 | Video TikTok không tìm thấy lần thứ 3 | Kết quả được xử lý | Video vào danh sách với lý do "Không tìm thấy video" |
| AC22 | Video TikTok không tìm thấy lần thứ 6 | Job 04:30 chạy | Video có tag "khong quet duoc video"; bài **không** bị từ chối; video vẫn trong danh sách |
| AC23 | Video có thưởng "chờ", "chờ duyệt" và một thưởng đã chi | Vận hành từ chối bài | Thưởng chờ và chờ duyệt chuyển "Bị từ chối"; thưởng đã chi giữ nguyên; view đã ghi giữ nguyên; video rời danh sách |
| AC24 | Creator TikTok bị đánh dấu hết hạn token | Kết quả được xử lý | Video của creator vào danh sách với lý do "Token TikTok hết hạn"; creator nhận thông báo trên web nhắc kết nối lại, không có email |
| AC25 | Đợt crawl TikTok 23:30 không gửi được yêu cầu nào | Sau giờ dự kiến 30 phút | Dòng event × TikTok ở trạng thái "Sự cố"; video không đổ vào danh sách từng video |
| AC26 | Hai vận hành cùng mở một video | Người thứ hai bấm xử lý | Thấy "Đang được xử lý bởi …", không ghi đè được |
| AC27 | Có thao tác bất kỳ trên danh sách | Xem lịch sử video | Có người, giờ, thao tác, số view trước và sau |
| AC28 | Vận hành chỉ được phân ADV A | Mở màn hình | Chỉ thấy event của ADV A ở cả Tổng quan và Danh sách |
| AC29 | Event × TikTok có 100 video đang theo dõi; 5 video lỗi, trong đó 3 video vận hành đã chọn "Link riêng tư" | Xem % cập nhật 24 giờ | Mẫu số là 97 video; 3 video có tag "Lỗi dữ liệu creator" không tính là lỗi crawl |
| AC30 | Vận hành chọn loại "Link sai" cho một video | Lưu | Video có tag "Lỗi dữ liệu creator" và trạng thái "Đã xử lý"; lọc được theo hai tag này |
| AC31 | Tới giờ gửi báo cáo ngày | Hệ thống gửi email | operation@interspace.vn nhận email có đủ các chỉ số, số video theo tag loại lỗi và trạng thái, số video quá hạn, link về màn Theo dõi crawl |
| AC32 | Sáng thứ Hai và ngày 1 hằng tháng | Hệ thống gửi email | Có báo cáo tuần và tháng, kèm so sánh với kỳ trước |

## Đo thành công, rủi ro và việc còn mở

### Chỉ số

| Chỉ số | Hiện tại | Mục tiêu |
| --- | --- | --- |
| Từ lúc một đợt crawl hỏng hàng loạt đến lúc hiện "Sự cố" | Không có màn hình | Dưới 2 giờ |
| Video thiếu số của một ngày được phát hiện | Không phát hiện | Trước 13:00 hôm sau |
| Video được xử lý | Không đo được | Trước hạn xử lý |
| % video đang theo dõi có lần crawl thành công trong 24 giờ | Không đo được | Từ 98% trở lên |
| Video quá hạn mà còn trong danh sách | Không đo được | 0 |
| Báo cáo chỉ số tới vận hành | Không có | Email ngày, tuần, tháng gửi đúng lịch |
| Cách khắc phục khi event đã hết hạn mà thiếu số | Dev chạy migration | Vận hành thao tác trên admin |

### Rủi ro

| Rủi ro | Ảnh hưởng | Cách giảm |
| --- | --- | --- |
| P0 lớn hơn phân tích ban đầu (thêm kiểm theo ngày, ngày hiệu lực, tính lại thưởng ngày cũ, duyệt nhập tay) | Ra mắt chậm hơn dự kiến | Ghi số nhập tay theo đường của crawl có sẵn; dùng lại kỳ đối soát, quyền duyệt thưởng, cờ hết hạn token. Nếu vẫn lớn thì tách P0a (phát hiện, danh sách, crawl lại) và P0b (nhập view đúng ngày) |
| Event đang chạy không được nhập tay nên view của ngày lỡ dồn vào ngày crawl được | Biểu đồ theo ngày lệch; thưởng mốc view có thể rơi vào ngày khác | Đã chấp nhận (PO 11/12 và 14/12). Crawl lại sớm để giảm số ngày dồn |
| Video lỗi kéo dài suốt event (ví dụ hết token) | Sau ngày kết thúc phải nhập tay nhiều ngày | Nhắc creator kết nối lại sớm; theo dõi lý do 1 hằng ngày; quy tắc Nhập nhiều ngày |
| Danh sách quá dài khi một nguồn lỗi hàng loạt | Vận hành quá tải, bỏ sót video quan trọng | Lỗi hàng loạt chỉ hiện "Sự cố" ở Tổng quan; sau khi khắc phục thì dùng Crawl lại cả event × nguồn |
| Số nhập tay đọc sau ngày hiệu lực (event đã hết hạn) nên có thể gồm view sau khi event kết thúc | Ngày hiệu lực bị tính dư view | Chấp nhận: thiếu trắng cả ngày còn tệ hơn. Ảnh chụp phải thấy giờ chụp; vận hành nhập sớm nhất có thể (13:00 hôm sau). Chỉ nhập cho ngày không có lần crawl thành công nào |
| Đợt crawl cuối của ngày kết thúc lỗi, chỉ có đợt sớm hơn thành công | Creator có thể thiếu view của phần cuối ngày kết thúc | Chấp nhận như giới hạn sẵn có của lịch crawl; xử lý theo khiếu nại từng vụ, không đưa vào quy trình hằng ngày |
| View nhập tay sai hoặc bị lợi dụng | Trả thưởng sai, khiếu nại | Quyền riêng; bắt buộc ảnh; chặn số thấp hơn đã ghi; duyệt khi vượt 50%; đối soát lọc riêng view nhập tay |
| Tính lại thưởng cho ngày cũ làm lệch số kế toán đã xem | Đối soát phải làm lại | Chỉ cho nhập trước khi kỳ chứa ngày đó được chốt; kiểm lại lúc lưu |
| Video bị xoá không ai từ chối | Thưởng chưa chi vẫn nằm đó | Video vào danh sách từ lần không tìm thấy thứ 3; có hạn xử lý |
| Mã lỗi từ nền tảng không phân biệt được xoá và chặn | Vận hành chọn sai cách xử lý | Chỉ hiện "Không tìm thấy video"; vận hành mở link và chọn loại khi xử lý |
| Ngưỡng mặc định chưa sát thực tế | Báo động quá nhiều hoặc quá ít | Ngưỡng cấu hình được; chạy thử 2 tuần rồi chỉnh |
| Chưa có người trực và runbook | Có màn hình nhưng không ai xử lý | Phân công người xử lý theo ADV ngay khi ra P0 |

### Câu hỏi mở

| # | Câu hỏi | Trạng thái |
| --- | --- | --- |
| Q1 | Khi event đã hết hạn mà video thiếu nhiều ngày liền nhau, vận hành nhập số cho từng ngày, hay nhập một tổng rồi hệ thống **chia đều cho mỗi ngày**? | Đã trả lời (PO 14/12): nhập một tổng, chia đều phần tăng, dư lẻ dồn ngày cuối. Xem quy tắc Nhập nhiều ngày |

### Bước tiếp theo

- [ ] Team anh Vĩnh triển khai theo plan tháng 12, gồm báo cáo email và tag.
- [ ] Sau 1 tháng vận hành, Ngân gửi đánh giá để chỉnh ngưỡng, chỉ số và nội dung báo cáo.
- [ ] PO duyệt các quy tắc còn ở trạng thái "Đề xuất".
- [ ] Dev viết phân tích kỹ thuật song song; PO và dev đọc chéo, phản biện (họp 10/12).
- [ ] QC lập checklist kiểm thử từ mục Tiêu chí nghiệm thu (action item họp 10/12).
- [ ] Ước lượng và xếp lịch P0.

### Nguồn

- [Crawl view: rà soát điểm yếu và đề xuất nâng cấp (anh Vĩnh, 27/11/2026)](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md)
- [Meeting "Rà soát cào dữ liệu video, kiểm thử và mở rộng dán link" (10/12/2026)](https://diso.doraverse.com/meetings/shared/VViWobyM)
- Review của dev trên PR #47 (11/12 và 14/12/2026)

## Lịch sử thay đổi

| Phiên bản | Ngày | Nội dung |
| --- | --- | --- |
| 1.0 | 10/12/2026 | Bản đầu, đối chiếu meeting 10/12 |
| 1.1 | 11/12/2026 | Đánh dấu Đã chốt / Đề xuất theo biên bản họp; kiểm theo ngày ghi số lúc 13:00; định nghĩa "có số" và video đang theo dõi; view nhập tay là tổng view của ngày (kèm ví dụ); kiểm soát nhập tay; nhập ngày cũ và mốc thưởng hết hạn; khoá Crawl lại khi event đã kết thúc; hạn xử lý; ngưỡng mặc định; thứ tự lý do và luật vào/rời danh sách; tiêu chí nghiệm thu; đóng 3 câu hỏi mở bằng cách làm mặc định |
| 1.2 | 11/12/2026 | Theo quyết định PO 11/12: nhập view tay là tính năng mới cho vận hành; chấp nhận view dồn, ngày đã nhập tay thì lần crawl sau không cộng dồn lại; video chỉ vào danh sách khi tới 13:00 vẫn chưa crawl được; từ chối bài thì huỷ thưởng chưa chi; event kết thúc dừng crawl; sửa nguồn 27/11 là của anh Vĩnh |
| 1.3 | 14/12/2026 | Theo quyết định PO 14/12: nhập view tay chỉ cho content thuộc event đã hết hạn; video bị xoá giữ như hiện nay (gắn tag, vận hành tự từ chối). Thêm kiểm đợt crawl cuối của ngày kết thúc và ví dụ C. Theo review dev 14/12: ngày ghi số theo ngày gửi yêu cầu; bỏ lý do "Video bị xoá" và "Link bị chặn", gộp vào "Không tìm thấy video"; luật TikTok 6 lần chỉ gắn tag; trạng thái thưởng khi từ chối; dùng cờ hết hạn token có sẵn, nhắc creator là phạm vi mới; ghi số nhập tay theo đường của crawl; kiểm kỳ đối soát và điều kiện lúc lưu; nhập nhiều ngày; mission chỉ cập nhật số liệu; P2 là giao diện trên công cụ backfill. Thêm câu hỏi mở Q1 (chia đều cho mỗi ngày). Tiêu chí nghiệm thu AC1–AC28 |
| 1.4 | 14/12/2026 | Theo email chị Vui (plan tháng 12): lỗi do dữ liệu creator (link riêng tư, không tồn tại, sai) gắn tag riêng và không tính vào SOW, chỉ số của crawl service; tag loại lỗi và trạng thái xử lý; báo cáo email ngày, tuần, tháng gửi operation@interspace.vn; đánh giá sau 1 tháng vận hành. Thêm US10, AC29–AC32 |
| 1.5 | 14/12/2026 | Theo quyết định PO 14/12 (sau review dev): bỏ kiểm riêng đợt crawl cuối của ngày kết thúc. Ngày kết thúc chỉ vào danh sách khi cả ngày không có lần crawl thành công, khớp định nghĩa "Có số" và `backfill-daily-view`. Sửa ví dụ C, AC8, thêm AC8b; thêm hai rủi ro: số nhập tay có thể gồm view sau khi event kết thúc, và phần cuối ngày kết thúc không được tính |
| 1.6 | 14/12/2026 | Trả lời câu hỏi của dev (PO 14/12): nhập một tổng cho nhiều ngày thiếu thì chia đều phần tăng, dư lẻ dồn ngày cuối (đóng Q1); quá hạn không tự rời danh sách, gắn cờ "Quá hạn"; chỉ tự đóng khi bài bị từ chối, kỳ đối soát Hoàn thành hoặc quá 30 ngày; kỳ đã chốt là trạng thái Hoàn thành; nhắc creator hết hạn token làm trong đợt này, chỉ thông báo web. Sửa AC12, AC13, AC24; thêm AC13b–AC13d |
