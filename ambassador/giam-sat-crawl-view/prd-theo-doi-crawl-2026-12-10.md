# PRD Theo dõi crawl view – phân tích cho người dùng

| Mục | Nội dung |
| --- | --- |
| Dự án | Ambassador – admin |
| Ngày | 10/12/2026 (cập nhật 11/12/2026) |
| Phiên bản | 1.2 |
| Trạng thái | Nháp, chờ review |
| Người viết | DISO |
| Người review | PO |
| Bản online | https://claude.ai/artifact/Y649qLbgQxBP5Xkf1F2ayN |

## Tóm tắt

Ambassador cần một màn hình **Theo dõi crawl** trong admin. Màn hình này giúp đội vận hành biết ngay video nào không lấy được view và vì sao, để xử lý trước khi chiến dịch kết thúc hoặc chốt kỳ đối soát. Hiện nay crawl lỗi thì không ai biết, và đã lỡ ngày thì không có công cụ lấy lại số đúng ngày.

| Mục | Nội dung |
| --- | --- |
| Vấn đề | Lỗi crawl không có cảnh báo; view của ngày bị lỡ dồn vào ngày crawl lại, làm lệch biểu đồ, thưởng và ngân sách |
| Mục tiêu | Hệ thống **tự phát hiện** video thiếu số liệu, không chờ creator hay vận hành tự thấy (chốt trong họp 10/12/2026) |
| Người dùng chính | Đội vận hành (admin), theo phạm vi ADV mình phụ trách |
| Cách làm | Một danh sách "cần xử lý" vận hành kiểm tra vào **13:00 mỗi ngày**; xử lý xong thì video rời danh sách |
| Đo thành công | Sự cố hàng loạt hiện trên màn hình trong 2 giờ; video thiếu số được phát hiện trước 13:00 hôm sau; video được xử lý trước hạn; ≥ 98% video đang theo dõi có lần crawl thành công trong 24 giờ |

Tài liệu dựa trên [phân tích crawl view của anh Vĩnh (27/11/2026)](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md) và [meeting "Rà soát cào dữ liệu video" (10/12/2026)](https://diso.doraverse.com/meetings/shared/VViWobyM).

### Thuật ngữ

| Từ | Nghĩa |
| --- | --- |
| Crawl (cào) | Hệ thống tự vào link video để lấy số view |
| Event | Chiến dịch |
| Mission | Nhiệm vụ có crawl view; xử lý giống event trong tài liệu này |
| Nguồn | Nền tảng: TikTok, YouTube, Facebook… |
| Ngày ghi số | Ngày theo lịch (00:00–24:00, giờ Việt Nam) mà view được ghi vào. Hệ thống lấy theo giờ kết quả crawl trả về |
| Có số | Video có ít nhất một lần crawl thành công (trả về số view) trong ngày ghi số. View không tăng vẫn tính là có số |
| Video đang theo dõi | Video ở trạng thái chờ duyệt hoặc đã duyệt, thuộc event/mission đang chạy, nguồn có tự crawl. Không gồm video đã bị từ chối, Instagram, Shopee |

### Trạng thái các quyết định

Họp 10/12 chỉ chốt ba điều: hệ thống tự phát hiện; vận hành kiểm tra vào một giờ cố định mỗi ngày; lấy mốc sau 12 giờ trưa. Biên bản ghi các điểm còn lại (thưởng và đối soát khi nhập tay, ảnh bằng chứng, nút thử lại, video bị xoá) là chưa chốt. Ngày 11/12, PO chốt thêm: nhập view tay là tính năng mới cho vận hành; chấp nhận view dồn; video bị xoá theo luật tự từ chối hiện có; event kết thúc thì dừng crawl. Trong tài liệu này, mỗi quy tắc ghi rõ **Đã chốt** hay **Đề xuất**. Quy tắc "Đề xuất" là cách làm mặc định; ai muốn khác thì góp ý khi review.

## Crawl view hiện nay chạy thế nào

Mỗi nguồn được crawl tự động 2 lần/ngày, cách nhau 12 tiếng, và chỉ cho event đang chạy. Vào phút 50 mỗi giờ, hệ thống xử lý kết quả đã trả về, ghi view vào ngày kết quả trả về, rồi tính daily, thưởng và mốc view.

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

### Các luật đang chạy mà tính năng này phải tính tới

| Luật hiện tại | Ảnh hưởng tới tính năng |
| --- | --- |
| Video TikTok không tìm thấy 3 lần thì ngừng crawl; hệ thống kiểm lại 3 giờ/lần, đủ 6 lần thì job 04:30 **tự từ chối bài** | Từ chối bài thì thưởng chưa chi chuyển "Bị từ chối", ngân sách tính lại. Xem quy tắc Video bị xoá |
| Bài bị gỡ hashtag được phát hiện lúc crawl và **tự từ chối** | Không thuộc lỗi crawl; bài không vào danh sách cần xử lý |
| Có hai công cụ tay: **Cập nhật thông số** (nhập tổng view, ghi như một lần crawl, chỉ Facebook, FB Reels, Instagram, Threads, Shopee) và **Cộng trừ thủ công** (cộng/trừ một lượng view, tính riêng, cộng chồng lên số crawl). Cả hai ghi vào hôm nay | View nhập tay của tính năng này theo kiểu **Cập nhật thông số**, không theo kiểu Cộng trừ thủ công. Xem quy tắc View nhập tay |
| Bản release có công cụ bù view theo ngày `backfill-daily-view` (AT PR #1543, 27/11): dev chạy migration theo từng đợt lỗi (dry-run → duyệt CSV → apply, có hoàn tác). Vận hành không tự dùng được | Đây là cách chữa từng vụ, chưa phải tính năng. Tính năng này làm **chức năng nhập view tay trên admin** để vận hành tự xử lý, không cần dev chạy migration. Kỹ thuật có thể dùng lại logic ghi số của backfill bên dưới |
| Thưởng mốc view và số liệu ngày của event chỉ được tính lại cho hôm nay | Nhập cho ngày cũ phải tính lại ngày đó. Xem quy tắc Nhập cho ngày cũ |
| Chi tiết view theo ngày (flow) của ngày đã kiểm xong bị xoá sau 30 ngày; chỉ còn số tổng theo ngày | Chỉ cho nhập view trong vòng 30 ngày |
| Lưu trữ: lịch sử crawl theo video 3 ngày; log gửi request 30 ngày; kết quả crawl trả về 3 tháng | P0 dùng kết quả trả về (3 tháng) làm lịch sử của video; P2 đưa log lên 90 ngày |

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
| Cập nhật thông số không hỗ trợ TikTok, YouTube, Facebook Post | Giới hạn công cụ | Ba nguồn lớn nhất không có đường bù tay |

Chi tiết kỹ thuật và vị trí trong code nằm ở [phân tích của anh Vĩnh](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md), mục 2.

## Ai dùng và cần gì

Người dùng chính là vận hành. Leader vận hành, kế toán đối soát và creator được lợi gián tiếp.

| # | Vai trò | Tôi muốn | Để |
| --- | --- | --- | --- |
| US1 | Vận hành | Mở admin là thấy ngay có bao nhiêu event × nguồn đang "Sự cố" | Không phải đợi creator khiếu nại mới biết |
| US2 | Vận hành | Mỗi ngày lúc 13:00, mở một danh sách video cần xử lý, xếp theo hạn | Xử lý đủ trước khi event kết thúc hoặc chốt kỳ |
| US3 | Vận hành | Biết lý do từng video bị lỗi (giới hạn tốc độ, view 0, video bị xoá, hết token…) | Chọn đúng cách xử lý, không đoán |
| US4 | Vận hành | Bấm "Crawl lại" cho một hoặc nhiều video | Không phải nhờ dev chạy tay |
| US5 | Vận hành | Nhập view tay **cho đúng ngày bị lỡ**, với mọi nguồn | Biểu đồ, thưởng mốc view và ngân sách tính đúng ngày |
| US6 | Vận hành | Đánh dấu "Đã xử lý" hoặc "Bỏ qua" kèm ghi chú (và ảnh chụp nếu cần) | Có bằng chứng khi creator khiếu nại |
| US7 | Leader vận hành | Xem ai xử lý gì, lúc nào; thấy video nào đã quá hạn | Phân công và kiểm soát hạn xử lý |
| US8 | Kế toán đối soát | Biết trước ngày chốt kỳ còn video nào thiếu số; lọc riêng view nhập tay | Không chốt kỳ trên số liệu thiếu hoặc chưa kiểm |
| US9 | Creator | Được nhắc kết nối lại TikTok khi token hết hạn | Không bị mất view, mất thưởng |

Vận hành chỉ thấy event của ADV mình được phân, giống các màn admin khác.

## Màn Theo dõi crawl gồm những gì

Màn hình có hai phần: **Tổng quan** cho biết crawl đang khoẻ hay không, **Danh sách cần xử lý** cho biết cụ thể video nào cần làm gì. Menu admin hiện số đếm event × nguồn đang "Sự cố" để vận hành thấy ngay khi đăng nhập.

### Phần 1: Tổng quan

Mỗi dòng là một cặp event × nguồn đang chạy, ví dụ "Event Vietjet × TikTok".

| Cột | Vận hành đọc thế nào |
| --- | --- |
| Đợt crawl gần nhất | Giờ bắt đầu, kết thúc. Quá giờ dự kiến 30 phút mà chưa chạy thì hiện "Không chạy" |
| Đã gửi / thành công / lỗi | Số video trong đợt gần nhất |
| Gửi lại hết lượt | Số video đã gửi lại 3 lần vẫn lỗi |
| Đang chờ kết quả | Số video đã gửi nhưng chưa có kết quả, kèm thời gian chờ lâu nhất |
| % cập nhật 24 giờ | Số video đang theo dõi có lần crawl thành công trong 24 giờ qua, chia cho tổng số video đang theo dõi. Mục tiêu ≥ 98% |
| Trạng thái | **Bình thường / Cần chú ý / Sự cố**, theo ngưỡng ở mục Quy tắc nghiệp vụ |

Trên mỗi dòng có nút **Crawl lại cả event × nguồn**, dùng sau khi kỹ thuật báo đã khắc phục sự cố hàng loạt.

### Phần 2: Danh sách cần xử lý

Mỗi dòng là một video. Một video có nhiều lý do cùng lúc thì vẫn là **một dòng**, hiện lý do theo thứ tự ưu tiên của bảng dưới (dòng trên ưu tiên hơn), các lý do khác hiện ở phần chi tiết.

| Ưu tiên | Lý do hiển thị | Nghĩa là | Ai xử lý | Cách xử lý |
| --- | --- | --- | --- | --- |
| 1 | Token TikTok hết hạn | Creator cần kết nối lại TikTok | Vận hành; creator được nhắc tự động | Trong lúc chờ, nhập view tay |
| 2 | Video bị xoá | Video không còn trên nền tảng | Vận hành | Mở link xác nhận. Xem quy tắc Video bị xoá |
| 3 | Link bị chặn | Nền tảng chặn truy cập link (riêng tư, giới hạn vùng, chặn bot) | Vận hành | Mở link. Xem được thì nhập view tay và báo kỹ thuật; link sai thì yêu cầu creator sửa |
| 4 | Không tìm thấy video | Mã lỗi không đủ để phân biệt "Link bị chặn" với "Video bị xoá" | Vận hành | Mở link, chọn đúng loại khi xử lý |
| 5 | View = 0 hoặc trống | Dịch vụ trả kết quả nhưng không có số view | Vận hành | Mở link kiểm tra, nhập view tay |
| 6 | Lỗi nhà cung cấp | Dịch vụ crawl của vendor báo lỗi, hoặc chờ kết quả quá 2 giờ | Vận hành; kỹ thuật báo vendor nếu kéo dài quá 1 ngày | Crawl lại; vẫn lỗi thì nhập view tay |
| 7 | Giới hạn tần suất | Lỗi phía hệ thống mình: gửi quá nhanh, bị chặn tạm thời, đã gửi lại hết lượt | Hệ thống tự gửi lại; vận hành nếu vẫn lỗi | Crawl lại sau; vẫn lỗi thì nhập view tay |
| 8 | Không có số trong ngày | Video đang theo dõi không có số trong ngày ghi số hôm qua, dù không có lỗi rõ ràng | Vận hành | Crawl lại; vẫn không có thì nhập view tay cho ngày thiếu |

"View giảm" (lần crawl này thấp hơn lần trước) thuộc P2, không có trong danh sách P0.

Lỗi hàng loạt (cả một nguồn hoặc cả đợt crawl hỏng) không đổ vào danh sách từng video. Lỗi này hiện thành "Sự cố" ở Tổng quan và kỹ thuật xử lý.

Danh sách có các cột: video, link, creator, event/mission, nguồn, lý do, ngày thiếu số, lần crawl thành công cuối, lỗi gần nhất, số ngày chưa cập nhật, **hạn xử lý**, người xử lý, ghi chú.

- Lọc được theo event, nguồn, lý do, ADV, trạng thái xử lý.
- Mọi thao tác được lưu lịch sử: ai, lúc nào, làm gì, số view trước và sau.
- Hai người cùng mở một video: người đầu tiên bấm xử lý được gắn tên; người sau thấy "Đang được xử lý bởi …" và không ghi đè được.

### Vào và rời danh sách

| Sự kiện | Kết quả |
| --- | --- |
| Lỗi theo lý do 1–7 | Video vào danh sách ngay khi kết quả được xử lý (phút 50) |
| 13:00 mỗi ngày | Hệ thống kiểm ngày ghi số hôm qua. Video đang theo dõi không có số hôm qua **và** từ đó tới 13:00 hôm nay vẫn chưa crawl thành công lần nào thì vào danh sách với lý do 8, ghi "ngày thiếu số". Đã crawl thành công sau đó thì view đã dồn vào ngày crawl được, video không vào danh sách |
| Crawl lại thành công | Video tự rời danh sách. View của ngày thiếu dồn vào ngày crawl được |
| Vận hành chọn Đã xử lý hoặc Bỏ qua | Video rời danh sách. Ngày sau hệ thống vẫn kiểm lại bình thường; lỗi mới thì video vào lại |
| Video bị từ chối, hoặc event/mission đã qua hạn xử lý | Video rời danh sách, ghi lý do tự đóng |

### Quy tắc nghiệp vụ

| Chủ đề | Quy tắc | Trạng thái |
| --- | --- | --- |
| Phát hiện tự động | Hệ thống tự phát hiện video thiếu số, không chờ creator hay vận hành | Đã chốt (họp 10/12) |
| Giờ kiểm tra | Hệ thống chốt danh sách lúc 13:00, sau khi kết quả của đợt crawl cuối (11:30) đã được xử lý lúc 12:50. Vận hành kiểm tra từ 13:00 | Đã chốt khung "giờ cố định, sau 12 giờ trưa" (họp 10/12); mốc 13:00 là đề xuất |
| Đơn vị kiểm | Kiểm theo ngày ghi số (00:00–24:00), cùng đơn vị với daily, thưởng và ngân sách. Lúc 13:00 hôm nay kiểm ngày hôm qua | Đề xuất |
| Ngưỡng trạng thái event × nguồn | Cần chú ý: tỉ lệ lỗi của đợt từ 5% hoặc % cập nhật 24 giờ dưới 98%. Sự cố: tỉ lệ lỗi từ 30%, đợt "Không chạy", hoặc đợt không gửi được request nào. Ngưỡng cấu hình được; chạy thử 2 tuần rồi chỉnh | Đề xuất |
| Thời gian chờ kết quả | Quá 2 giờ chưa có kết quả thì tính là "Lỗi nhà cung cấp" | Đề xuất |
| Nút Crawl lại | Gọi crawl ngay, không chờ đợt sau. Kết quả được ghi ở lượt xử lý kế tiếp (phút 50 mỗi giờ), vào ngày kết quả trả về. Chỉ dùng cho event/mission đang chạy | Đề xuất |
| View nhập tay | Là tính năng mới trên admin cho vận hành, không phải công cụ backfill của dev. Số nhập là **tổng view của video tại cuối ngày hiệu lực**, thay cho lần crawl của ngày đó, giống công cụ Cập nhật thông số hiện có. Áp dụng cho mọi nguồn. Ví dụ ở bảng dưới | Đã chốt là tính năng mới (PO 11/12); cách ghi số là đề xuất |
| Ngày hiệu lực | Vận hành chọn ngày; mặc định là ngày thiếu số. Chỉ chọn được ngày mà **sau đó chưa có lần crawl thành công** (đã có thì view đã dồn, không nhập lại), trong thời gian event/mission chạy, và trước khi kỳ đối soát chứa ngày đó được chốt | Đề xuất |
| Tính thưởng view nhập tay | Tính điểm, thưởng mốc view và ngân sách như view crawl được của ngày hiệu lực. Hệ thống tính lại thưởng mốc view và số liệu ngày của event cho ngày đó | Đề xuất (họp 10/12 nêu là chưa rõ) |
| Nhập cho ngày cũ khi ngân sách đã hết hoặc mốc thưởng đã hết hạn | Vẫn ghi view vào ngày hiệu lực để biểu đồ và đối soát đúng, nhưng không phát sinh thưởng mới; dòng được gắn cờ "Không phát sinh thưởng" để kế toán xem | Đề xuất |
| Kiểm soát nhập tay | Cần quyền riêng "Nhập view tay" trong phân quyền admin. Không nhập được số thấp hơn tổng view đã ghi trước ngày hiệu lực. Số nhập làm phần tăng của ngày vượt 50% so với tổng đã ghi thì cần người có quyền duyệt thưởng duyệt trước khi ghi | Đề xuất |
| Bằng chứng | Bắt buộc đính ảnh chụp màn hình số view khi nhập tay | Đề xuất (họp 10/12 nêu là câu hỏi) |
| Đối soát | Mỗi bản ghi view mang nguồn "Crawl" hoặc "Nhập tay", kèm người nhập, người duyệt (nếu có) và ảnh. Báo cáo đối soát lọc riêng được view nhập tay | Đề xuất |
| Kết quả crawl về sau ngày đã nhập tay | Không thay số đã nhập tay của ngày đó. Lần crawl sau **không cộng dồn lại phần view của ngày đã nhập tay**, chỉ tính phần tăng so với số đã nhập. Kết quả crawl vẫn được lưu trong lịch sử của video để đối chiếu khi có khiếu nại | Đã chốt (PO 11/12) |
| Hôm nay lỗi, mai crawl được | Chấp nhận view dồn: view của ngày lỗi dồn vào ngày crawl được, không tách lại về ngày lỗi. Video tự rời danh sách khi crawl được | Đã chốt (PO 11/12) |
| Hôm nay crawl được, mai lỗi | Số đã ghi giữ nguyên; video vào danh sách theo loại lỗi | Đề xuất |
| Video bị xoá | Giữ luật hiện tại: video TikTok không tìm thấy đủ 6 lần thì hệ thống tự từ chối bài; **thưởng chưa được duyệt (chưa approved) bị huỷ**, thưởng đã duyệt hoặc đã chi không thu hồi; view đã ghi giữ nguyên trong báo cáo. Video vào danh sách từ lần không tìm thấy thứ 3 để vận hành xác nhận trước khi bị từ chối. Nguồn khác: vận hành xác nhận rồi từ chối bài bằng thao tác có sẵn, thưởng xử lý như trên | Đã chốt (PO 11/12) |
| Token TikTok hết hạn | Creator được nhắc qua thông báo trên web và email khi token hết hạn, nhắc lại 3 ngày/lần cho đến khi kết nối lại. Trong lúc chờ, vận hành nhập view tay nếu cần. Kết nối lại xong thì crawl tiếp; phần view của các ngày lỡ chưa nhập tay dồn vào ngày crawl được | Đề xuất |
| Event kết thúc | Dừng crawl đúng ngày kết thúc, không crawl qua ngày kết thúc. Nếu đợt crawl cuối của ngày kết thúc bị lỗi hoặc thiếu, video vào danh sách với lý do 8 lúc 13:00 hôm sau; vận hành nhập view tay cho ngày kết thúc. Nút Crawl lại bị khoá với event đã kết thúc | Đã chốt (PO 11/12), thay cho đề xuất crawl thêm 5 ngày trong phân tích 27/11 |
| Hạn xử lý | Event/mission đang chạy: 24 giờ kể từ lúc video vào danh sách. Đã kết thúc: 2 ngày sau ngày kết thúc (cấu hình được), để kịp trước khi kế toán chốt kỳ. Danh sách xếp theo hạn | Đề xuất |
| Instagram, Shopee | Không tự crawl nên không vào lý do 8 và không tính vào % cập nhật | Đề xuất |

Ví dụ view nhập tay (video có 10.000 view tới hết ngày 01/12):

| Ngày | Chuyện xảy ra | View ghi nhận của ngày |
| --- | --- | --- |
**Trường hợp A, có nhập tay:**

| Ngày | Chuyện xảy ra | View ghi nhận của ngày |
| --- | --- | --- |
| 02/12 | Crawl lỗi cả ngày | Chưa có |
| 03/12, sáng | Các đợt crawl buổi sáng vẫn lỗi | Chưa có |
| 03/12, 13:00 | Video vào danh sách: thiếu số ngày 02/12. Crawl lại vẫn lỗi | |
| 03/12, 14:00 | Vận hành nhập tổng 11.500 cho ngày 02/12, kèm ảnh | 02/12: 1.500 |
| 03/12, 23:30 | Crawl được, tổng 13.000 | 03/12: 1.500 (chỉ phần tăng so với 11.500, không cộng lại phần của 02/12) |

**Trường hợp B, không nhập tay:**

| Ngày | Chuyện xảy ra | View ghi nhận của ngày |
| --- | --- | --- |
| 02/12 | Crawl lỗi cả ngày | Chưa có |
| 03/12, 11:30 | Crawl được, tổng 13.000 | 03/12: 3.000 (dồn cả phần của 02/12) |
| 03/12, 13:00 | Đã có lần crawl thành công sau ngày thiếu, chấp nhận dồn | Video không vào danh sách |

Cả hai trường hợp, tổng các ngày luôn bằng tổng view thật (13.000), không đếm hai lần.

### Thứ tự làm

| Đợt | Vận hành nhận được | Việc phía kỹ thuật |
| --- | --- | --- |
| P0 – Phát hiện và xử lý từng video | Màn Tổng quan và Danh sách cần xử lý; kiểm 13:00 theo ngày ghi số; 8 lý do kể trên; Crawl lại gọi ngay (từng video, hàng loạt, cả event × nguồn); nhập view tay chọn ngày hiệu lực, đủ mọi nguồn, bắt buộc ảnh, có quyền riêng và duyệt khi vượt ngưỡng; đánh dấu Đã xử lý / Bỏ qua; creator được nhắc kết nối lại TikTok | Ghi trạng thái crawl từng video; phân loại lỗi theo mã trả về; đánh dấu nguồn view "Crawl" / "Nhập tay"; tính lại thưởng mốc view và số liệu event cho ngày hiệu lực; đặt thời gian chờ tối đa; job không còn "chết lặng lẽ" |
| P1 – Tự phục hồi | Ít video phải xử lý tay hơn | Dọn kết quả treo; tự gửi lại theo nhịp dài hơn khi bị giới hạn tần suất; khoá chạy dùng chung giữa các máy chủ |
| P2 – Khắc phục hàng loạt | Bù view theo ngày cho cả event (xem trước, duyệt, hoàn tác); lý do "View giảm"; runbook và phân công | Chặn view giảm; giữ log 90 ngày |

Phát hiện thiếu số trong ngày và nhập view đúng ngày được đưa lên P0 vì đây là bài toán gốc của tính năng. Thiếu hai phần này thì thưởng, ngân sách và đối soát vẫn sai ngày.

Ngoài phạm vi: tự crawl Instagram và Shopee; gửi cảnh báo qua Telegram (thay bằng màn hình trong admin); thay đổi luật tự từ chối bài bị gỡ hashtag.

## Cách dùng màn hình trong công việc hằng ngày

Vận hành kiểm tra màn Theo dõi crawl mỗi ngày lúc 13:00.

### Quy trình kiểm tra hằng ngày

1. Mở admin, nhìn số đếm "Sự cố" trên menu Theo dõi crawl.
2. Vào Tổng quan. Dòng nào ở "Sự cố" hoặc "Không chạy" là cả một nguồn lỗi hàng loạt: báo ngay kỹ thuật, chưa cần xử lý từng video. Khi kỹ thuật báo đã khắc phục, bấm **Crawl lại cả event × nguồn**.
3. Vào Danh sách cần xử lý, lọc theo ADV mình phụ trách. Danh sách đã xếp video sắp tới hạn lên đầu.
4. Chọn các video lý do "Không có số trong ngày", "Giới hạn tần suất", "Lỗi nhà cung cấp", bấm **Crawl lại hàng loạt**. Kết quả có sau lượt xử lý kế tiếp (phút 50 mỗi giờ).
5. Với video còn lại, hoặc video crawl lại vẫn lỗi, xử lý theo từng tình huống bên dưới.
6. Mỗi video xử lý xong: đánh dấu "Đã xử lý" hoặc "Bỏ qua", ghi chú lý do.
7. Cuối buổi, kiểm tra không còn video nào quá hạn xử lý.

### Xử lý theo tình huống

| Tình huống | Các bước |
| --- | --- |
| Crawl lại vẫn lỗi | Mở link video, đọc số view trên nền tảng → chụp màn hình → Nhập view tay, chọn ngày hiệu lực, đính ảnh → Đã xử lý |
| Hôm nay lỗi, mai crawl được | Không cần làm gì: view dồn vào ngày crawl được, video tự rời danh sách. Chỉ nhập tay khi tới lúc kiểm tra mà crawl lại vẫn lỗi |
| View = 0 | Mở link. View thật khác 0 → nhập view tay kèm ảnh. View thật bằng 0 → Bỏ qua, ghi chú "view thật = 0" |
| Link bị chặn | Mở link. Xem được → nhập view tay kèm ảnh, báo kỹ thuật. Link sai hoặc để riêng tư → yêu cầu creator sửa |
| Video bị xoá | Mở link xác nhận đã xoá → Đã xử lý. TikTok: hệ thống tự từ chối bài khi đủ 6 lần không tìm thấy. Nguồn khác: từ chối bài bằng thao tác có sẵn |
| Token TikTok hết hạn | Kiểm tra creator đã nhận nhắc kết nối lại → trong lúc chờ, nhập view tay → creator kết nối xong thì video rời danh sách nếu không còn ngày thiếu số |
| Số nhập vượt ngưỡng 50% | Nhập như bình thường → bản ghi chờ duyệt → người có quyền duyệt xem ảnh rồi duyệt hoặc từ chối |
| Cả event lỡ nhiều ngày (từ P2) | Mở Bù view theo ngày → chọn event, khoảng ngày → xem trước cách chia view → gửi duyệt → áp dụng |
| Event sắp kết thúc, vừa kết thúc hoặc sắp chốt kỳ | Lọc theo event → xử lý hết trước hạn. Sau ngày kết thúc, kiểm tra danh sách lúc 13:00 hôm sau: video thiếu số ngày cuối thì nhập view tay cho ngày kết thúc → báo kế toán khi danh sách của event trống |

## Tiêu chí nghiệm thu

| # | Cho trước | Khi | Thì |
| --- | --- | --- | --- |
| AC1 | Video TikTok đang theo dõi, cả hai đợt crawl ngày 02/12 và đợt 11:30 ngày 03/12 đều lỗi | 13:00 ngày 03/12 | Video có trong danh sách, lý do theo lỗi gần nhất, ngày thiếu số 02/12 |
| AC2 | Video crawl thành công ngày 02/12 nhưng view không đổi | 13:00 ngày 03/12 | Video không vào danh sách |
| AC3 | Video Instagram không có số ngày 02/12 | 13:00 ngày 03/12 | Video không vào danh sách và không tính vào % cập nhật |
| AC4 | Video thiếu số 02/12, đợt 11:30 ngày 03/12 crawl được tổng 13.000 | 13:00 ngày 03/12 | Video không vào danh sách; ngày 03/12 ghi 3.000 (dồn cả 02/12) |
| AC5 | Video đang trong danh sách, thiếu số 02/12 | Vận hành nhập tổng 11.500 cho 02/12 | Ngày 02/12 = 1.500 |
| AC6 | Đã nhập tay 11.500 cho 02/12 | Ngày 03/12 crawl được 13.000 | Ngày 03/12 ghi 1.500; số của 02/12 không đổi; tổng các ngày bằng 13.000 |
| AC6b | Video thiếu số 02/12, ngày 03/12 đã crawl thành công | Vận hành mở Nhập view tay cho 02/12 | Không chọn được ngày 02/12 |
| AC7 | Video có tổng đã ghi 10.000 | Vận hành nhập 9.000 | Hệ thống không cho lưu, báo số nhập thấp hơn số đã ghi |
| AC8 | Video có tổng đã ghi 10.000 | Vận hành nhập 16.000 cho một ngày | Bản ghi chờ duyệt; chưa tính view và thưởng cho tới khi được duyệt |
| AC9 | Nhân viên không có quyền "Nhập view tay" | Mở danh sách | Không thấy nút Nhập view tay |
| AC10 | Nhập view tay không đính ảnh | Bấm lưu | Không lưu được |
| AC11 | Event đã kết thúc 05/12 | Mở video của event đó | Nút Crawl lại bị khoá; nhập tay chỉ chọn được ngày trong thời gian event |
| AC12 | Nhập view cho ngày mà mốc thưởng đã hết hạn | Lưu | View ghi vào ngày đó, không phát sinh thưởng mới, dòng có cờ "Không phát sinh thưởng" |
| AC13 | Video TikTok không tìm thấy lần thứ 3 | Kết quả được xử lý | Video vào danh sách với lý do "Không tìm thấy video" |
| AC14 | Creator TikTok bị hết hạn token | Hệ thống đánh dấu hết hạn | Creator nhận thông báo web và email; video của creator vào danh sách với lý do "Token TikTok hết hạn" |
| AC15 | Đợt crawl TikTok 23:30 không gửi được request nào | Sau giờ dự kiến 30 phút | Dòng event × TikTok ở trạng thái "Sự cố"; video không đổ vào danh sách từng video |
| AC16 | Hai vận hành cùng mở một video | Người thứ hai bấm xử lý | Thấy "Đang được xử lý bởi …", không ghi đè được |
| AC17 | Mọi thao tác trên danh sách | Xem lịch sử video | Có người, giờ, thao tác, số view trước và sau |
| AC18 | Vận hành chỉ được phân ADV A | Mở màn hình | Chỉ thấy event của ADV A ở cả Tổng quan và Danh sách |

## Đo thành công, rủi ro và việc còn mở

### Chỉ số

| Chỉ số | Hiện tại | Mục tiêu |
| --- | --- | --- |
| Từ lúc một đợt crawl hỏng hàng loạt đến lúc hiện "Sự cố" | Không có màn hình | < 2 giờ |
| Video thiếu số của một ngày được phát hiện | Không phát hiện | Trước 13:00 hôm sau |
| Video được xử lý | Không đo được | Trước hạn xử lý |
| % video đang theo dõi có lần crawl thành công trong 24 giờ | Không đo được | ≥ 98% |
| Video quá hạn mà còn trong danh sách | Không đo được | 0 |
| Cách khắc phục khi lỡ ngày crawl | Dev viết script riêng | Thao tác trên admin |

### Rủi ro

| Rủi ro | Ảnh hưởng | Cách giảm |
| --- | --- | --- |
| P0 lớn hơn phân tích ban đầu (thêm kiểm theo ngày, ngày hiệu lực, tính lại thưởng ngày cũ, duyệt nhập tay); nhập view tay là tính năng mới, không dùng lại được công cụ backfill của dev ở tầng giao diện | Ra mắt chậm hơn dự kiến | Ước lượng lại P0; nếu cần thì tách P0a (phát hiện, danh sách, crawl lại) và P0b (nhập view đúng ngày, tính lại thưởng, duyệt) |
| Danh sách quá dài khi một nguồn lỗi hàng loạt | Vận hành quá tải, bỏ sót video quan trọng | Lỗi hàng loạt chỉ hiện "Sự cố" ở Tổng quan; sau khi khắc phục dùng Crawl lại cả event × nguồn |
| View nhập tay sai hoặc bị lợi dụng | Trả thưởng sai, khiếu nại | Quyền riêng; bắt buộc ảnh; chặn số thấp hơn đã ghi; duyệt khi vượt 50%; đối soát lọc riêng view nhập tay |
| Tính lại thưởng cho ngày cũ làm lệch số kế toán đã xem | Đối soát phải làm lại | Chỉ cho nhập trước khi kỳ chứa ngày đó được chốt |
| Mã lỗi từ nền tảng không đủ để phân loại đúng | Vận hành chọn sai cách xử lý | Hiện "Không tìm thấy video" khi không chắc, vận hành chọn loại khi xử lý |
| Ngưỡng mặc định chưa sát thực tế | Báo động quá nhiều hoặc quá ít | Ngưỡng cấu hình được; chạy thử 2 tuần rồi chỉnh |
| Chưa có người trực và runbook | Có màn hình nhưng không ai xử lý | Phân công người xử lý theo ADV ngay khi ra P0 |

### Bước tiếp theo

- [ ] PO duyệt các quy tắc còn ở trạng thái "Đề xuất".
- [ ] Dev viết phân tích kỹ thuật song song; PO và dev đọc chéo, phản biện (họp 10/12).
- [ ] QC lập checklist kiểm thử từ mục Tiêu chí nghiệm thu (action item họp 10/12).
- [ ] Ước lượng và xếp lịch P0.

### Nguồn

- [Crawl view: rà soát điểm yếu và đề xuất nâng cấp (anh Vĩnh, 27/11/2026)](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md)
- [Meeting "Rà soát cào dữ liệu video, kiểm thử và mở rộng dán link" (10/12/2026)](https://diso.doraverse.com/meetings/shared/VViWobyM)

## Lịch sử thay đổi

| Phiên bản | Ngày | Nội dung |
| --- | --- | --- |
| 1.0 | 10/12/2026 | Bản đầu, đối chiếu meeting 10/12 |
| 1.1 | 11/12/2026 | Đánh dấu Đã chốt / Đề xuất theo biên bản họp; kiểm theo ngày ghi số lúc 13:00; định nghĩa "có số" và video đang theo dõi; view nhập tay là tổng view của ngày (kèm ví dụ); kiểm soát nhập tay; nhập ngày cũ và mốc thưởng hết hạn; video bị xoá theo luật tự từ chối hiện có; khoá Crawl lại khi event đã kết thúc; hạn xử lý; ngưỡng mặc định; thứ tự lý do và luật vào/rời danh sách; tiêu chí nghiệm thu; đóng 3 câu hỏi mở bằng cách làm mặc định |
| 1.2 | 11/12/2026 | Theo quyết định PO 11/12: nhập view tay là tính năng mới cho vận hành (backfill của release chỉ là công cụ chữa từng vụ của dev); chấp nhận view dồn, ngày đã nhập tay thì lần crawl sau không cộng dồn lại; video chỉ vào danh sách khi tới 13:00 vẫn chưa crawl được; video bị xoá huỷ thưởng chưa duyệt; event kết thúc dừng crawl; sửa nguồn 27/11 là của anh Vĩnh |
