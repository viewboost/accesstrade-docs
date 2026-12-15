# PRD Theo dõi crawl view – phân tích cho người dùng

| Mục | Nội dung |
| --- | --- |
| Dự án | Ambassador – admin |
| Ngày | 10/12/2026 (cập nhật 15/12/2026) |
| Phiên bản | 2.1 |
| Trạng thái | Đang review vòng 2 |
| Người viết | DISO |
| Người review | Anh Vĩnh (AccessTrade), Định (DISO) |
| Người chốt quy tắc | Huyền (PO) |

## Tóm tắt

Ambassador cần bộ màn hình **Theo dõi crawl** trong admin. Mục tiêu là **bổ sung view liên tục cho video trong suốt thời gian event**: video nào trong ngày chưa lấy được view thì vận hành biết ngay và nhập tay kịp, không để lỡ ngày nào, không chờ event kết thúc.

| Mục | Nội dung |
| --- | --- |
| Vấn đề | Lỗi crawl không có cảnh báo. Ngày không lấy được view thì view dồn sang ngày crawl lại, làm lệch số liệu theo ngày mà ADV dùng để theo dõi chất lượng video và sức khoẻ event. Ngày cuối event thiếu số thì không ai bù; muốn sửa phải nhờ dev chạy migration |
| Mục tiêu | Hệ thống **tự phát hiện** video chưa có view trong ngày. Vận hành nhập tay kịp trong hạn SLA, **không lỡ ngày nào; trường hợp xấu nhất chỉ lỡ 1 ngày** |
| Người dùng chính | Đội vận hành (admin), theo phạm vi ADV mình phụ trách |
| Cách làm | Ba màn: **Thống kê** (crawl có khoẻ không), **Danh sách request** (xem từng request và kết quả, chỉ để xem), **Video chưa có view trong ngày** (việc vận hành phải làm, xếp theo SLA). Lỗi hàng loạt cả một nguồn thì vận hành báo kỹ thuật, kỹ thuật bù bằng công cụ có sẵn |
| Đo thành công | Sự cố hàng loạt hiện trên màn hình trong 2 giờ. 100% dòng ở màn Video chưa có view được xử lý trong hạn SLA. Ít nhất 98% video đang theo dõi có lần crawl thành công trong 24 giờ |

Tài liệu dựa trên:
- [phân tích crawl view của anh Vĩnh (27/11/2026)](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md);
- [meeting "Rà soát cào dữ liệu video" (10/12/2026)](https://diso.doraverse.com/meetings/shared/VViWobyM);
- [meeting "Rà soát luồng cào view, nhập thủ công và chuẩn bị phát hành" (14/12/2026)](https://diso.doraverse.com/meetings/shared/1Y861IyD);
- review trên PR #47: Định (11/12, 14/12), anh Vĩnh (15/12: review PRD 1.6, review tech spec 1.5, yêu cầu cấu trúc màn hình và SLA).

### Thuật ngữ

| Từ | Nghĩa |
| --- | --- |
| Crawl (cào) | Hệ thống tự vào link video để lấy số view |
| Event | Chiến dịch |
| Mission | Nhiệm vụ có crawl view. Trong tài liệu này, mission được xử lý giống event, trừ phần thưởng (xem quy tắc Mission) |
| Nguồn | Nền tảng: TikTok, YouTube, Facebook… |
| Request | Một lần hệ thống gửi yêu cầu crawl sang nhà cung cấp. Một request gồm nhiều link; kết quả về riêng cho từng link (callback) |
| Lượt crawl | Kết quả crawl của một video trong một request. Mỗi video có 2–5 lượt crawl mỗi ngày |
| Ngày ghi số | Ngày theo lịch (00:00–24:00, giờ Việt Nam) mà view được ghi vào. Hệ thống lấy theo **ngày gửi request**, không theo giờ kết quả trả về |
| Có view trong ngày | Video có ít nhất một lượt crawl thành công (trả về số view) trong ngày ghi số, hoặc đã được nhập tay cho ngày đó. View không tăng vẫn tính là có view |
| Video đang theo dõi | Video chưa bị từ chối, thuộc event/mission đang chạy, nguồn có tự crawl (không gồm Instagram, Shopee). Riêng TikTok: chưa bị "không tìm thấy" từ 3 lần trở lên |
| Ngày có số cuối (L) | Ngày gần nhất của video có view ghi nhận, từ crawl hoặc nhập tay |
| Thời điểm đóng của ngày D | Thời điểm sau đó ngày D **không nhập tay được nữa**: lượt crawl thành công đầu tiên sau ngày D (view đã dồn vào ngày đó), hoặc ngày D bị khoá đối soát, hoặc ngày D đã quá 30 ngày |
| Hạn SLA | Thời điểm vận hành phải xử lý xong một dòng ở màn Video chưa có view. Luôn trước thời điểm đóng. Cách tính ở mục SLA |
| Giờ làm việc của vận hành | Giả định 08:00–17:30, thứ Hai tới thứ Sáu. Cuối tuần và ngày lễ xem mục SLA |
| Ngày bị khoá đối soát | Ngày D của event X bị khoá khi có bản đối soát chứa event X và khoảng thời gian chứa D, ở **mọi trạng thái trừ "Từ chối"** (gồm đang chờ, đang chạy, hoàn thành) |
| Event đã hết hạn | Event/mission đã qua ngày kết thúc, hệ thống đã ngừng crawl |

### Trạng thái các quyết định

Họp 10/12 chốt ba điều: hệ thống tự phát hiện, vận hành kiểm tra theo giờ cố định, mốc kiểm tra sau 12 giờ trưa.

Họp 14/12 thống nhất:
- Nhập tay là công cụ theo dõi và bổ sung **video thiếu view theo ngày**, không chỉ chờ hết event. ADV cần số view hằng ngày để theo dõi chất lượng video và sức khoẻ event, không chỉ để tính thưởng.
- Nhập tay chỉ xử lý video crawl lỗi, không thay hệ thống crawl. Lỗi crawl phải báo nhà cung cấp sửa trước; vận hành nhập tay khi chưa sửa kịp.
- Ảnh chụp màn hình là bằng chứng bắt buộc. Form nhập hiện thêm số bằng chữ để người nhập kiểm tra lại. Có màn xem lịch sử nhập (người nhập, lượt nhập, ảnh). OCR để cải thiện sau.
- Thông báo cho creator: chỉ gửi trên web.
- Việc support và migration là task có tính phí, không mặc định xử lý tay miễn phí.
- Còn mở: ngưỡng thiếu view để đưa video vào danh sách, quy tắc chấp nhận số nhập thấp hơn số đang có, cơ chế review và tỉ lệ audit, kênh báo cho vận hành.

PO đã chốt và vẫn giữ:
- 11/12: nhập view tay là tính năng mới cho vận hành; chấp nhận view dồn khi không nhập tay; từ chối bài thì huỷ thưởng chưa chi; event kết thúc thì dừng crawl, không crawl thêm.
- 14/12: video bị xoá giữ như hiện nay (hệ thống gắn tag, vận hành tự từ chối); bỏ kiểm riêng đợt crawl cuối của ngày kết thúc; quá hạn thì không tự rời danh sách; nhắc creator khi token hết hạn chỉ bằng thông báo web.
- 14/12, ghi chú của PO trên PR: vận hành nhập số cao hơn thực tế làm sai thưởng thì vận hành chịu trách nhiệm, phía product không chạy migration.

PO đổi lại ngày 15/12, theo review của anh Vĩnh:
- Bỏ "nhập tay chỉ cho event đã hết hạn". **Nhập tay được cho cả event đang chạy**.
- Bỏ "chia đều". Nhập một tổng cho nhiều ngày thì hệ thống **nội suy theo ngày tới ngày đọc số**, cùng công thức với `backfill-daily-view`; chỉ ghi các ngày trong event.
- Bỏ "khoá đối soát khi Hoàn thành". Khoá ngay khi có bản đối soát chứa ngày đó ở mọi trạng thái trừ Từ chối.
- Tách màn hình thành 3 màn; màn việc của vận hành là "Video chưa có view trong ngày", xếp theo SLA.
- Lỗi hàng loạt không làm công cụ nhập hàng loạt cho vận hành; kỹ thuật bù bằng `backfill-daily-view`.

Mỗi quy tắc trong tài liệu ghi rõ **Đã chốt**, **Theo họp 14/12**, **Theo review 15/12** hay **Đề xuất**. "Đề xuất" là cách làm mặc định, ai muốn khác thì góp ý khi review.

## Crawl view hiện nay chạy thế nào

Hệ thống chỉ crawl cho event/mission đang chạy, tự động 2 lần mỗi ngày cho mỗi nguồn, cách nhau 12 tiếng. Vào phút 50 mỗi giờ, hệ thống xử lý các kết quả đã trả về. View được ghi vào ngày gửi request, sau đó hệ thống tính lại số liệu ngày, thưởng và mốc view.

| Giờ crawl (2 đợt/ngày) | Nguồn |
| --- | --- |
| 04:00 và 16:00 | Facebook, FB Reels |
| 05:30 và 17:30 | Threads |
| 07:00 và 19:00 | YouTube, Shorts |
| 08:30 và 20:30 | Facebook Post |
| 10:00 và 22:00 | TikTok của creator đã liên kết tài khoản |
| 11:30 và 23:30 | TikTok còn lại |
| Không tự crawl | Instagram, Shopee: chỉ nhập view tay |

Hệ thống chỉ gửi lại khi **gửi request sang nhà cung cấp không thành công** (lỗi mạng, giới hạn tần suất, lỗi máy chủ): tối đa 3 lần, cách nhau 5 phút. Request đã gửi thành công thì chỉ chờ callback, không gửi lại (họp 14/12).

### Các luật đang chạy mà tính năng này phải tính tới

| Luật hiện tại | Ảnh hưởng tới tính năng |
| --- | --- |
| Callback chỉ phân biệt được: hết hạn token, không tìm thấy video, view 0 hoặc trống, mã lỗi khác, và lỗi mạng hoặc giới hạn tần suất sau khi đã gửi lại hết lượt. **Không phân biệt được** video bị xoá với link bị chặn | Chỉ có lý do "Không tìm thấy video". Vận hành mở link rồi chọn loại khi xử lý |
| Kết quả cũ về **sau** kết quả mới (ví dụ request ngày 3 về sau request ngày 4) **chưa được bỏ qua**: hệ thống vẫn ghi theo ngày gửi request cũ và đè tổng view. Họp 14/12 có ý cho rằng code đã xử lý, nhưng kiểm code `release` và `develop` ngày 15/12 thì chưa có, khớp với review của anh Vĩnh | Chặn kết quả trễ là code mới, nằm trong P0b. Xem quy tắc Lượt crawl sau khi đã nhập tay |
| Mỗi lượt crawl ghi phần chênh = view mới trừ tổng đã ghi, vào ngày gửi request. Hệ thống **không so** số mới với số đang có: số mới thấp hơn thì ghi phần chênh âm và đè tổng view của video xuống | Phải đổi cách xử lý khi lượt crawl về sau thấp hơn số đã nhập tay, và khi kết quả về trễ. Xem quy tắc Lượt crawl sau khi đã nhập tay |
| Video TikTok không tìm thấy 3 lần thì ngừng crawl, sau đó kiểm lại 3 giờ một lần. Đủ 6 lần thì job 04:30 **chỉ gắn tag "khong quet duoc video"**, không tự từ chối bài | Vận hành xác nhận rồi từ chối bằng thao tác có sẵn. Xem quy tắc Video bị xoá |
| Khi từ chối bài, thưởng chưa chi (chờ, chờ duyệt) chuyển "Bị từ chối", số liệu ngày chưa chi chuyển theo. Thưởng đã chi giữ nguyên | Dùng lại đúng hành vi này |
| Bài bị gỡ hashtag được phát hiện lúc crawl và **tự bị từ chối** | Không phải lỗi crawl, không vào danh sách |
| Creator TikTok bị đánh dấu "hết hạn token" khi làm mới token thất bại 2 lần trong 24 giờ. App creator đã hiện nhãn "hết hạn". Khi bị đánh dấu, video của creator đó không được crawl | Dùng lại cờ này. Thêm thông báo web nhắc creator kết nối lại |
| Có hai công cụ tay. **Cập nhật thông số** (add-statistic): nhập tổng view, ghi như một lượt crawl vào hôm nay, chỉ cho Facebook, FB Reels, Instagram, Threads, Shopee, và **không chặn event đã hết hạn**. **Cộng trừ thủ công**: cộng hoặc trừ một lượng view, tính riêng, cộng chồng lên số crawl | Chặn Cập nhật thông số cho event đã hết hạn: nếu không, view sau event vẫn được ghi và video không nhập tay được nữa. Nhập tay của tính năng này theo kiểu tổng view, không theo kiểu Cộng trừ |
| Bản release có `backfill-daily-view` (AT PR #1543, 27/11): xem trước, áp dụng, có hoàn tác, cần quyền duyệt thưởng. Công cụ nội suy tuyến tính từ ngày có số cuối tới ngày đọc, chỉ ghi tới ngày kết thúc; tính lại số liệu ngày D, mốc view; gắn mã truy vết để hoàn tác. Không bù ngày trống ở giữa, không áp dụng cho mission | **Nhập tay dùng lại đúng đường ghi số này cho một video.** Về sản phẩm là tính năng mới; về kỹ thuật là backfill cho một content. Lỗi hàng loạt thì kỹ thuật chạy backfill như hiện nay |
| Khi ngân sách hết, hệ thống tự sinh thưởng vượt ngân sách (không chi); kế toán xem qua sheet "Vượt ngân sách" | Không cần cờ mới. Nhập tay đi cùng đường nên tự áp dụng |
| Bản đối soát đi Chờ → Đang chạy → Hoàn thành. Danh sách mục được chụp lúc "Lấy danh sách". Lúc chạy, mục content có tổng thưởng chờ khác số đã chụp bị **từ chối cả mục** | Nhập tay sau khi lấy danh sách làm creator mất trọn khoản của video trong kỳ. Vì vậy khoá nhập tay từ khi có bản đối soát ở mọi trạng thái trừ Từ chối |
| Chi tiết view theo ngày (flow) của ngày đã kiểm xong bị xoá sau 30 ngày | Chỉ cho nhập trong vòng 30 ngày |
| Thời gian lưu: lịch sử crawl theo video 3 ngày, log gửi request 30 ngày, kết quả crawl trả về 3 tháng | Màn Danh sách request xem được 30 ngày request, 3 tháng kết quả. P2 tăng lưu log lên 90 ngày |
| Cron crawl chỉ chạy ở instance chính; chưa có bản ghi theo từng đợt chạy | Cột "Đợt crawl gần nhất / Không chạy" ở màn Thống kê cần bản ghi đợt chạy mới (việc kỹ thuật P0a) |

### Điểm yếu, nhìn từ phía người vận hành

| Vận hành đang gặp | Vì sao | Hậu quả |
| --- | --- | --- |
| Không biết crawl lỗi | Không có cảnh báo, lỗi chỉ nằm trong log kỹ thuật | Creator khiếu nại mới phát hiện, thường đã muộn |
| Không biết video nào "lâu rồi chưa có view" | Không lưu thời điểm có view gần nhất của từng video | Không rà soát chủ động được |
| Không phân biệt được lỗi nhà cung cấp với việc hệ thống không gửi request | Không có màn xem request và response | Báo sai bên, xử lý chậm |
| Video trả view 0 bị bỏ qua lặng lẽ | Hệ thống đánh lỗi rồi dừng | Video có view thật nhưng không được ghi |
| Creator TikTok hết hạn token thì ngừng được crawl | Admin không có danh sách | Creator mất view, mất thưởng |
| Job crawl có thể đứng im cả đợt | Không giới hạn thời gian chờ, đợt sau tự bỏ qua | Cả nguồn mất số trong ngày |
| Nhập view tay hay crawl lại đều ghi vào **hôm nay**, không chọn được ngày | Giới hạn công cụ | View dồn sai ngày; event đã kết thúc thì phải nhờ dev |
| Cập nhật thông số không hỗ trợ TikTok, YouTube, Facebook Post | Giới hạn công cụ | Ba nguồn lớn nhất không có cách bù tay |

## Ai dùng và cần gì

| # | Vai trò | Tôi muốn | Để |
| --- | --- | --- | --- |
| US1 | Vận hành | Mở admin là thấy ngay có bao nhiêu cặp event × nguồn đang "Sự cố" | Báo kỹ thuật sớm, không đợi creator khiếu nại |
| US2 | Vận hành | Xem từng request gửi sang nhà cung cấp và kết quả của từng link | Biết lỗi do nhà cung cấp hay do hệ thống không gửi |
| US3 | Vận hành | Có danh sách video chưa có view trong ngày, xếp theo hạn SLA | Nhập tay kịp, không lỡ ngày nào |
| US4 | Vận hành | Nhập tổng view đọc được, kèm ảnh, cho video của event đang chạy hoặc đã hết hạn, mọi nguồn | Số liệu theo ngày đúng, thưởng và ngân sách tính đúng ngày, không cần dev chạy migration |
| US5 | Người duyệt | Xem và duyệt các lượt nhập lớn, xem lịch sử nhập, hoàn tác lượt nhập sai | Kiểm soát sai số, sửa được khi nhập nhầm |
| US6 | Leader vận hành | Thấy ai xử lý gì, video nào quá hạn SLA | Phân công và kiểm soát hạn |
| US7 | Kế toán đối soát | Biết trước khi lấy danh sách đối soát còn video nào chưa xử lý; lọc riêng view nhập tay | Không chốt kỳ trên số liệu thiếu |
| US8 | ADV | Có số view từng ngày đúng | Theo dõi chất lượng video và sức khoẻ event |
| US9 | Creator | Được nhắc kết nối lại TikTok trên web khi token hết hạn | Không mất view, mất thưởng |
| US10 | Đội vận hành, quản lý | Nhận báo cáo chỉ số crawl theo ngày, tuần, tháng | Thấy bất thường và tình trạng xử lý mà không cần mở admin |

Vận hành chỉ thấy event của ADV mình được phân, giống các màn admin khác.

## Ba màn hình

| Màn | Mục đích | Thao tác |
| --- | --- | --- |
| **1. Thống kê** | Crawl có khoẻ không, theo event × nguồn | Bấm một dòng thì sang màn Danh sách request, lọc sẵn theo đợt đó |
| **2. Danh sách request** | Xem hết mọi request, thành công lẫn lỗi, xem được request và response | Chỉ để xem, không có thao tác xử lý |
| **3. Video chưa có view trong ngày** | Danh sách video vận hành phải nhập tay, xếp theo SLA | Nhập view tay, Crawl lại, chọn loại lỗi, Bỏ qua |

Một lượt crawl lỗi **chưa phải việc của vận hành**: mỗi video có 2–5 lượt crawl mỗi ngày, lỗi một lượt thì chưa cần nhập tay. Lượt lỗi chỉ hiện ở màn Thống kê và màn Danh sách request. Màn 3 chỉ chứa video **chưa có view trong ngày**. (Theo review 15/12)

Lỗi hàng loạt cả một nguồn (hàng trăm video cùng ngày) không có tính năng gom nhóm hay nhập tay hàng loạt cho vận hành. Vận hành báo kỹ thuật, kỹ thuật bù bằng `backfill-daily-view` như đã làm. (Theo review 15/12)

Menu admin hiện số cặp event × nguồn đang "Sự cố" và số dòng ở màn 3 sắp tới hạn SLA.

### Màn 1: Thống kê

Mỗi dòng là một cặp event × nguồn đang chạy, ví dụ "Event Vietjet × TikTok".

| Cột | Vận hành đọc thế nào |
| --- | --- |
| Đợt crawl gần nhất | Giờ bắt đầu và kết thúc. Quá giờ dự kiến 30 phút mà chưa chạy thì hiện "Không chạy" |
| Đã gửi / thành công / lỗi / đang chờ | Số link trong đợt gần nhất |
| Gửi lại hết lượt | Số link đã gửi lại 3 lần vẫn không gửi được |
| Chờ callback lâu nhất | Thời gian chờ lâu nhất của link chưa có kết quả |
| % cập nhật 24 giờ | Tỉ lệ video đang theo dõi có lượt crawl thành công trong 24 giờ qua. Không tính video có tag "Lỗi dữ liệu creator". Mục tiêu từ 98% trở lên |
| Video chưa có view hôm nay | Số dòng của cặp này ở màn 3 |
| Trạng thái | **Bình thường**, **Cần chú ý** hoặc **Sự cố** |

Ngưỡng (Đề xuất, cấu hình được, chạy thử 2 tuần rồi chỉnh):
- **Cần chú ý**: tỉ lệ lỗi của đợt từ 5%, hoặc % cập nhật 24 giờ dưới 98%.
- **Sự cố**: tỉ lệ lỗi từ 30%, đợt "Không chạy", hoặc đợt không gửi được request nào.

Bộ lọc: khoảng thời gian (tới giờ), nguồn, event, ADV, trạng thái.

### Màn 2: Danh sách request

Hai cấp, theo đúng cách hệ thống gửi:
- **Cấp request**: giờ gửi, nguồn, đợt (cron hay Crawl lại), số link, trạng thái gửi (Thành công, Thất bại, Đang chờ gửi lại), số lần gửi lại, mã lỗi khi gửi.
- **Cấp link** (bấm vào request): video, link, trạng thái callback (Thành công, Lỗi, Đang chờ, Quá 2 giờ chưa có kết quả), giờ callback, số view trả về, mã lỗi và thông báo lỗi.

Xem được nội dung request và response của từng cấp. **Che API key và token trước khi hiện.**

Màn này để phân biệt hai trường hợp (họp 14/12):
- **Lỗi nhà cung cấp**: request đã gửi được nhưng callback lỗi hoặc không về.
- **Hệ thống không gửi**: không có request nào cho video trong đợt, hoặc gửi thất bại hết lượt.

Bộ lọc: thời gian tới giờ, nguồn (TikTok, YouTube…), trạng thái (thất bại, thành công, chờ gửi lại, chờ callback), event, video.

Lưu: request 30 ngày, kết quả 3 tháng.

### Màn 3: Video chưa có view trong ngày

Mỗi dòng là **một video × một ngày thiếu**, không phải một lượt crawl lỗi. Một video thiếu 2 ngày thì có 2 dòng; nhập tay một lần xử lý được cả hai (xem quy tắc Nhập tổng cho nhiều ngày).

Cột:
- video, link, creator, event/mission, nguồn, event đang chạy / đã hết hạn;
- **ngày thiếu**;
- lần có view gần nhất (giờ) và số giờ chưa có view;
- lý do (lỗi gần nhất của ngày thiếu, xem bảng dưới);
- **hạn SLA** và thời gian còn lại; cờ "Quá hạn";
- loại lỗi và trạng thái xử lý; người xử lý; ghi chú.

Danh sách mặc định xếp theo hạn SLA, gần hạn lên đầu. Vận hành đổi được sang xếp theo **lần có view gần nhất** (lâu nhất lên đầu). Lọc được theo nguồn, event, ADV, lý do, trạng thái, và "chưa có view trên 24 giờ / 48 giờ". Video càng lâu chưa có view thì càng nổi màu (ví dụ quá 48 giờ hiện đỏ) để ưu tiên nhập trước. (Họp 14/12)

Hệ thống chỉ hiện ra ngày nào video chưa có view và chừa chỗ để nhập đúng ngày đó. Nhập lúc nào trong hạn là do vận hành chọn; để lỡ ngày là trách nhiệm của vận hành, gắn với KPI vận hành (họp 14/12).

| Lý do | Nghĩa là |
| --- | --- |
| Token TikTok hết hạn | Creator bị đánh dấu hết hạn token, video không được gửi crawl |
| Không tìm thấy video | Nền tảng báo không tìm thấy: có thể là video bị xoá, link bị chặn hoặc lỗi tạm thời |
| View = 0 hoặc trống | Kết quả trả về không có số view |
| Lỗi nhà cung cấp | Callback báo lỗi, hoặc chờ quá 2 giờ chưa có kết quả |
| Không gửi được | Gửi request thất bại hết lượt, hoặc không có request nào cho video trong đợt |

Màn 3 có thêm tab **Lịch sử nhập tay** (họp 14/12): mỗi lượt nhập có người nhập, giờ nhập, số nhập, giờ đọc số, ảnh, người duyệt (nếu có), các ngày được ghi và số ghi từng ngày, trạng thái (đã ghi, chờ duyệt, bị từ chối, tự huỷ, đã hoàn tác).

## Rule của màn "Video chưa có view trong ngày"

### Đối tượng

Video đang theo dõi, nguồn có tự crawl, thuộc event/mission đang chạy **trong ngày thiếu**. Gồm cả ngày kết thúc event.

Loại trừ:
- Instagram, Shopee (không tự crawl);
- video đã bị từ chối;
- ngày đã có view (crawl hoặc nhập tay);
- video đã được vận hành gắn loại "Lỗi dữ liệu creator" cho ngày đó (link riêng tư, không tồn tại, link sai): không tính vào chỉ số, vẫn hiện để theo dõi tới khi creator sửa link hoặc bài bị từ chối.

### Khi nào vào danh sách

Video × ngày D vào danh sách khi **cả hai** điều sau đúng (Đề xuất):
1. Đã qua ít nhất một đợt crawl của ngày D cho nguồn đó: đợt đã được xử lý (phút 50), hoặc video không được gửi trong đợt (ví dụ hết token), hoặc request chờ quá 2 giờ.
2. Ngày D chưa có lượt crawl thành công và chưa được nhập tay.

Request đã gửi nhưng chờ chưa tới 2 giờ thì chưa tính.

Vì đợt đầu tiên trong ngày của mọi nguồn đều trước 11:30, video thiếu view của ngày D luôn hiện **trong buổi sáng hoặc đầu giờ chiều ngày D** (chậm nhất khoảng 13:50 với TikTok nếu request chờ đủ 2 giờ). Vận hành không phải chờ hết ngày mới biết.

### Khi nào rời danh sách

| Sự kiện | Kết quả |
| --- | --- |
| Lượt crawl sau trong ngày D thành công | Dòng tự đóng, ghi "Đã có view" |
| Vận hành nhập tay cho ngày D (hoặc nhập tổng phủ ngày D) và lượt nhập đã được ghi | Dòng chuyển "Đã xử lý" |
| Vận hành chọn Bỏ qua (ví dụ view thật bằng 0) hoặc chọn loại "Lỗi dữ liệu creator" | Dòng chuyển "Bỏ qua" hoặc giữ ở trạng thái chờ creator, có ghi chú |
| Tới thời điểm đóng mà chưa xử lý: crawl thành công sau ngày D (view đã dồn), ngày D bị khoá đối soát, ngày D quá 30 ngày, hoặc bài bị từ chối | Dòng tự đóng, ghi lý do. Nếu chưa được nhập tay thì tính là **lỡ ngày** trong chỉ số |
| Qua hạn SLA nhưng chưa tới thời điểm đóng | Dòng **không** tự rời. Gắn cờ "Quá hạn", vẫn xếp theo hạn (Đã chốt PO 14/12) |

### SLA

**Yêu cầu bắt buộc** (Theo review 15/12): từ lúc dòng hiện ra tới hạn SLA phải nằm **trước** thời điểm đóng của ngày D, để vận hành không lỡ ngày nào; trường hợp xấu nhất chỉ lỡ 1 ngày.

Cách tính hạn SLA (Đề xuất):
1. **Event còn chạy ngày D+1**: thời điểm đóng sớm nhất là giờ gửi đợt crawl đầu tiên của ngày D+1 (nếu đợt đó thành công thì view của D dồn sang D+1). Hạn SLA = 30 phút trước giờ đó.
2. Nếu hạn tính ở bước 1 rơi ngoài giờ làm việc, lùi về **17:30 của ngày làm việc gần nhất trước đó**, nhưng không sớm hơn lúc dòng hiện ra.
3. **Ngày D là ngày kết thúc event**: không còn crawl sau D, thời điểm đóng là khi ngày D bị khoá đối soát hoặc quá 30 ngày. Hạn SLA = 17:30 của ngày làm việc thứ 2 sau ngày D (cấu hình được).

Hạn SLA theo nguồn, ngày thường:

| Nguồn | Đợt crawl | Dòng hiện ra (chậm nhất) | Thời điểm đóng sớm nhất | Hạn SLA |
| --- | --- | --- | --- | --- |
| Facebook, FB Reels | 04:00, 16:00 | D 07:00 | D+1 04:00 | **D 17:30** |
| Threads | 05:30, 17:30 | D 07:50 | D+1 05:30 | **D 17:30** |
| YouTube, Shorts | 07:00, 19:00 | D 09:50 | D+1 07:00 | **D 17:30** |
| Facebook Post | 08:30, 20:30 | D 10:50 | D+1 08:30 | **D 17:30** (08:00 ngày D+1 sát giờ vào làm, nên lùi về D) |
| TikTok đã liên kết | 10:00, 22:00 | D 12:50 | D+1 10:00 | **D+1 09:30** |
| TikTok còn lại | 11:30, 23:30 | D 13:50 | D+1 11:30 | **D+1 11:00** |

Với Facebook, Threads, YouTube, Facebook Post, vận hành phải nhập **ngay trong ngày D**, kể cả khi đợt thứ hai của ngày D có thể thành công. Đợt thứ hai thành công thì phần tăng được tính tiếp từ số nhập tay, không sai số. Đây là đánh đổi bắt buộc: nếu chờ kết quả đợt thứ hai (16:50–19:50) thì thời điểm đóng (sáng D+1) rơi ngoài giờ làm việc.

Với TikTok, vận hành có thể chờ kết quả đợt tối (23:30) rồi xử lý sáng D+1. Đợt tối thành công thì dòng tự đóng, giảm việc.

**Cuối tuần và ngày lễ** (cần chốt, xem Câu hỏi mở Q2):
- Nếu không có ai trực: ngày thứ Bảy thiếu view mà sáng Chủ nhật crawl được thì thứ Bảy bị lỡ (1 ngày). Nếu cả thứ Bảy và Chủ nhật thiếu mà sáng thứ Hai Facebook crawl được lúc 04:00 thì lỡ 2 ngày, **vi phạm yêu cầu "xấu nhất lỡ 1 ngày"**. Lễ dài (Tết) có thể lỡ nhiều ngày hơn.
- Đề xuất: có **một người trực mỗi ngày cuối tuần, lễ, một lượt 13:00–15:00**, xử lý **toàn bộ** dòng đang có (không chờ). Lúc 13:00 mọi nguồn đã hiện dòng của ngày hôm đó (trừ TikTok chờ quá 2 giờ, hiện chậm nhất 13:50), nên một lượt là đủ. Hạn SLA ngày cuối tuần, lễ khi đó tính là 15:00 cùng ngày.

**Lịch đối soát của kế toán** (cần kế toán xác nhận, xem Câu hỏi mở Q3):
- Lấy danh sách đối soát làm khoá ngay các ngày trong kỳ. Muốn không lỡ ngày thì kế toán chỉ lấy danh sách khi đã qua hạn SLA của mọi ngày trong kỳ.
- Đề xuất: kỳ có ngày cuối là T chỉ được lấy danh sách **từ 17:30 của ngày làm việc thứ 2 sau T**. Lúc tạo đối soát, hệ thống cảnh báo nếu màn 3 còn dòng chưa xử lý thuộc kỳ đó (không chặn).

### Timeline chứng minh

Các ví dụ dùng tháng 12/2026: 01/12 là thứ Ba, 05/12 và 06/12 là thứ Bảy, Chủ nhật. Giờ làm việc 08:00–17:30 thứ Hai–thứ Sáu.

**T1. Nguồn crawl sớm (Facebook 04:00/16:00), ngày thường.** Tổng view tới hết 01/12 là 10.000.

| Thời điểm | Chuyện xảy ra | Kết quả |
| --- | --- | --- |
| 02/12 (T4) 04:00 | Đợt crawl lỗi | |
| 02/12 04:50 | Kết quả được xử lý | Dòng "video × 02/12" hiện ở màn 3, hạn SLA 02/12 17:30 |
| 02/12 09:00 | Vận hành mở link, đọc 10.600, chụp ảnh, nhập | 02/12 ghi 600. Dòng chuyển Đã xử lý |
| 02/12 16:00 | Đợt crawl thành công, tổng 10.900 | 02/12 ghi thêm 300 (tính từ số nhập tay) |
| Nếu vận hành bỏ lỡ | 03/12 04:00 crawl thành công, tổng 11.500 | 03/12 ghi 1.500, ngày 02/12 bị lỡ (dồn sang 03/12). Đây là trường hợp xấu nhất: lỡ 1 ngày |

**T2. Nguồn crawl muộn (TikTok 11:30/23:30), ngày thường.**

| Thời điểm | Chuyện xảy ra | Kết quả |
| --- | --- | --- |
| 02/12 11:30 | Đợt crawl lỗi | |
| 02/12 12:50 | Kết quả được xử lý | Dòng "video × 02/12" hiện, hạn SLA 03/12 11:00 |
| 02/12 23:30 | Đợt tối thành công | Dòng tự đóng "Đã có view". Vận hành không phải làm gì |
| Hoặc: 02/12 23:30 cũng lỗi | | Dòng vẫn ở màn 3 |
| 03/12 09:00 | Vận hành đọc 11.000, nhập (ngày có số cuối là 01/12, tổng 10.000) | Hệ thống nội suy 01/12 → 03/12: 02/12 ghi 500, 03/12 ghi 500 |
| 03/12 11:30 | Crawl thành công, tổng 11.200 | 03/12 ghi thêm 200 |

**T3. Lỗi liên tiếp nhiều ngày (TikTok, token hết hạn từ 02/12), event còn chạy.**

| Thời điểm | Chuyện xảy ra | Kết quả |
| --- | --- | --- |
| 02/12 12:50 | Video không được gửi crawl (hết token) | Dòng × 02/12 hiện, lý do "Token TikTok hết hạn". Creator nhận thông báo web |
| 02/12 14:00 | Vận hành nhập tổng đọc được | 02/12 có view. Dòng đóng |
| 03/12 12:50 | Vẫn chưa kết nối lại | Dòng × 03/12 hiện. Vận hành nhập trong hạn (04/12 11:00) |
| Nếu 03/12 bị bỏ sót, 04/12 09:00 vận hành nhập một lần | | Nội suy từ 02/12 tới 04/12: ghi 03/12 và 04/12. Không lỡ ngày |
| Creator kết nối lại, 05/12 11:30 crawl thành công | | Phần tăng tính từ số nhập tay cuối |

**T4. Ngày kết thúc event.** Event kết thúc 04/12 (T6), nguồn Facebook, tổng tới hết 03/12 là 11.000.

| Thời điểm | Chuyện xảy ra | Kết quả |
| --- | --- | --- |
| 04/12 04:00 | Đợt crawl lỗi | Dòng × 04/12 hiện 04:50. Event còn chạy trong ngày 04/12 nên hạn SLA tính như ngày thường: 04/12 17:30 |
| 04/12 10:00 | Vận hành đọc 11.600, nhập | 04/12 ghi 600 (đọc trong ngày kết thúc nên ghi trọn) |
| 04/12 16:00 | Đợt crawl lỗi tiếp | Không ảnh hưởng: ngày 04/12 đã có view |
| Nếu vận hành bỏ lỡ ngày 04/12 | Event đã kết thúc, không còn crawl. Dòng vẫn ở màn 3, hạn SLA mới 08/12 17:30 (ngày làm việc thứ 2 sau 04/12) | |
| 07/12 (T2) 10:00 | Vận hành đọc 12.500, nhập | Nội suy 03/12 → 07/12 (4 ngày, tăng 1.500, 375 mỗi ngày). Chỉ ghi 04/12: 375. Phần của 05–07/12 nằm ngoài event nên bỏ |
| Nếu đợt 04:00 thành công, đợt 16:00 lỗi | | Ngày 04/12 đã có view, không vào danh sách. View sau 04:00 ngày 04/12 không được tính, đúng như thiết kế (Đã chốt PO 14/12) |

**T5. Cuối tuần.** Facebook, event còn chạy.

| Thời điểm | Không có người trực | Có người trực (đề xuất) |
| --- | --- | --- |
| 05/12 (T7) 04:00 lỗi | Dòng × 05/12 hiện 04:50 | Dòng hiện 04:50, hạn 05/12 15:00 |
| 05/12 13:00–15:00 | Không ai xử lý | Người trực nhập. Không lỡ |
| 06/12 (CN) 04:00 thành công | 05/12 bị lỡ (dồn sang 06/12): lỡ 1 ngày | |
| Hoặc 06/12 cũng lỗi cả ngày, 07/12 (T2) 04:00 thành công | 05/12 và 06/12 cùng bị lỡ: **lỡ 2 ngày** | Người trực ngày 06/12 nhập. Không lỡ |

**T6. Đối soát.** Kỳ đối soát 01/12–07/12 của event X. Theo đề xuất, kế toán lấy danh sách từ 09/12 17:30 (ngày làm việc thứ 2 sau 07/12). Mọi dòng của các ngày trong kỳ đã qua hạn SLA trước đó. Kế toán lấy danh sách lúc 08/12 10:00 (sớm hơn đề xuất): ngày 07/12 bị khoá, video × 07/12 chưa xử lý tự đóng và tính là lỡ ngày. Hệ thống đã cảnh báo lúc tạo đối soát.

## Nhập view tay

### Phạm vi

| Chủ đề | Quy tắc | Trạng thái |
| --- | --- | --- |
| Event được nhập | **Cả event đang chạy và event đã hết hạn**. Mục tiêu là bổ sung view liên tục trong suốt event | Theo review 15/12, thay quyết định 14/12 |
| Video được nhập | Chỉ video đang có dòng ở màn 3 (ngày chưa có view, chưa tới thời điểm đóng). Không nhập cho ngày đã có view: nhập tay chỉ xử lý video crawl lỗi, không thay hệ thống crawl | Theo họp 14/12 |
| Nguồn | Mọi nguồn có tự crawl. Instagram, Shopee vẫn dùng Cập nhật thông số như hiện nay | Đề xuất |
| Quyền | Quyền riêng "Nhập view tay" trong phân quyền admin | Đề xuất |
| Thời hạn | Trong vòng 30 ngày; ngày chưa bị khoá đối soát; hệ thống kiểm lại **ngay lúc lưu** | Theo review 15/12 |
| Đang chờ kết quả | Video còn request đang chờ callback (dưới 2 giờ) cho ngày cần nhập thì chưa cho nhập; form báo "Đang chờ kết quả lượt crawl HH:MM" | Theo review 15/12 |
| Cập nhật thông số cho event đã hết hạn | Chặn. Nhập cho event đã hết hạn chỉ qua tính năng này | Theo review 15/12 |

### Nhập gì và hệ thống ghi thế nào

| Chủ đề | Quy tắc | Trạng thái |
| --- | --- | --- |
| Số nhập | **Tổng view của video đọc được trên nền tảng lúc nhập**, kèm **giờ đọc** (lấy theo giờ chụp ảnh). Form hiện thêm **số bằng chữ** để người nhập kiểm tra lại trước khi lưu | Theo họp 14/12 |
| Bằng chứng | Bắt buộc ảnh chụp màn hình thấy số view và giờ chụp | Theo họp 14/12 |
| Số nhập thấp hơn tổng đã ghi | Không cho lưu. Lý do: số nhập là tổng hiện tại, thấp hơn thì phần tăng âm, nội suy ra số ngày âm. Ví dụ DB đang 1.000, nhập 900 thì báo lỗi | Đề xuất (họp 14/12 còn tranh luận, xem Câu hỏi mở Q4) |
| Cách chia vào các ngày | Nhập **một tổng** cho mọi ngày thiếu từ sau ngày có số cuối (L) tới ngày đọc. Hệ thống nội suy tuyến tính: gọi B là tổng tới hết ngày L, V là số nhập, N là số ngày từ L tới ngày đọc; ngày thứ k sau L có tổng lũy kế B + (V − B) × k / N, làm tròn xuống, ngày đọc nhận phần dư. **Chỉ ghi các ngày nằm trong event**; phần của các ngày sau ngày kết thúc bị bỏ. Cùng công thức với `backfill-daily-view` | Theo review 15/12, thay quyết định chia đều 14/12 |
| Event đang chạy | Ngày đọc là hôm nay, nằm trong event, nên toàn bộ phần tăng được ghi vào các ngày thiếu | Theo review 15/12 |
| Event đã hết hạn | Ngày đọc sau ngày kết thúc, phần view phát sinh sau event tự rơi ra, không trả thưởng thừa | Theo review 15/12 |
| Ngày không ghi được ở giữa | Ngày nằm giữa L và ngày đọc mà đã bị khoá đối soát hoặc quá 30 ngày thì không ghi; phần nội suy của ngày đó bỏ, không dồn sang ngày khác | Đề xuất (cần PO chốt trả bù hay bỏ, xem Câu hỏi mở Q5) |
| Xem trước | Trước khi lưu, form hiện các ngày sẽ được ghi và số ghi từng ngày, kèm phần bị bỏ (nếu có) | Đề xuất |
| Đường ghi số | Ghi đúng đường của `backfill-daily-view` cho một video: view theo ngày → số liệu ngày → thưởng → mốc view của từng ngày được ghi, có mã truy vết để hoàn tác | Theo review 15/12 |
| Mission | Nhập tay cho mission chỉ cập nhật số liệu. Thưởng mission cố định theo bài nên không đổi | Đề xuất |
| Ngân sách hết | Dùng cơ chế thưởng vượt ngân sách có sẵn (không chi), kế toán xem qua sheet "Vượt ngân sách". Không thêm cờ mới | Theo review 15/12 |
| Mốc thưởng đã hết hạn khi ghi cho ngày cũ | Dev xác nhận hành vi thực tế rồi ghi vào AC | Chờ dev xác nhận |
| Có tính mốc thưởng cho view nhập tay không | Họp 14/12 nêu khả năng thêm cờ "có tính milestone hay không" cho lượt nhập. Mặc định trong tài liệu này: **có tính** như view crawl | Đề xuất, xem Câu hỏi mở Q6 |

### Lượt crawl sau khi đã nhập tay

| Trường hợp | Quy tắc | Trạng thái |
| --- | --- | --- |
| Kết quả về trễ của request gửi **trước giờ nhập**, cho ngày đã nhập tay | Không ghi. Chỉ lưu vào lịch sử để đối chiếu. Áp dụng cho mọi ngày từ ngày nhập tay cuối trở về trước | Đã chốt (PO 11/12); là code mới (Theo review 15/12) |
| Lượt crawl về sau có số **cao hơn** số nhập tay | Ghi phần tăng tính từ số nhập tay, vào ngày gửi request | Đã chốt (PO 11/12) |
| Lượt crawl về sau có số **thấp hơn** số nhập tay | **Không ghi phần chênh âm, không đè tổng view.** Tổng view giữ ở số nhập tay. Kết quả lưu vào lịch sử; lượt nhập được gắn cờ "Crawl thấp hơn số nhập tay" và đưa vào danh sách cần review. Khi lượt crawl sau đó vượt số nhập tay thì ghi phần tăng như bình thường. Nghĩa là nhập cao hơn thực tế thì những ngày sau không phát sinh thêm view và thưởng cho tới khi view thật vượt số đã nhập | Đề xuất, khớp ý họp 14/12 (hiện code ghi phần chênh âm và đè tổng) |
| Số nhập tay cao hơn thực tế đã sinh thưởng | Vận hành chịu trách nhiệm. Phía product không chạy migration. Muốn sửa thì người duyệt **hoàn tác** lượt nhập trước khi bị khoá đối soát | Đã chốt (PO 14/12) |
| Hôm nay lỗi, mai crawl được, không ai nhập tay | Chấp nhận view dồn sang ngày crawl được | Đã chốt (PO 11/12) |

### Kiểm soát

| Chủ đề | Quy tắc | Trạng thái |
| --- | --- | --- |
| Ngưỡng duyệt | Lượt nhập cần người thứ hai duyệt trước khi ghi khi **cả hai** điều kiện đúng: phần tăng của cả lượt nhập vượt 50% tổng đã ghi, **và** vượt một số view tuyệt đối (mặc định 5.000, cấu hình được). Tính trên tổng phần tăng của lượt nhập, không theo từng ngày | Đề xuất (theo review 15/12) |
| Màn duyệt | Danh sách lượt chờ duyệt: video, số nhập, số bằng chữ, giờ đọc, ảnh, tổng đã ghi, phần tăng, các ngày sẽ ghi, hạn SLA. Người duyệt đối chiếu giờ đọc với giờ trên ảnh rồi Duyệt hoặc Từ chối kèm lý do. Quyền duyệt: quyền duyệt thưởng | Đề xuất |
| Crawl thành công trước khi duyệt | Lượt nhập đang chờ duyệt **tự huỷ**: dữ liệu crawl thật được ưu tiên | Đề xuất |
| Hoàn tác | Người có quyền duyệt thưởng hoàn tác được một lượt nhập theo mã truy vết, khi ngày được ghi chưa bị khoá đối soát. Hoàn tác trả số liệu, thưởng, mốc view về như trước lượt nhập | Theo review 15/12 |
| Người nhập, người review, audit | Ban đầu có hai vai trò: **người nhập** và **người review**. Lượt nhập dưới ngưỡng duyệt được ghi ngay để kịp SLA; người review xem lại các lượt nhập trong ngày, đối chiếu ảnh với số, đánh dấu Đúng hoặc Sai. Cuối ngày một người **audit ngẫu nhiên 20%** lượt nhập. Tỉ lệ sai trong tháng trên 5% thì rà lại toàn bộ quy tắc và cải tiến công cụ; dưới 5% thì chấp nhận rủi ro | Theo họp 14/12 (chưa chốt triển khai, xem Câu hỏi mở Q8) |
| Đối soát | Mỗi bản ghi view mang nguồn "Crawl" hoặc "Nhập tay", kèm người nhập, người duyệt và ảnh. Báo cáo đối soát lọc riêng được view nhập tay | Đề xuất |
| OCR | Nhận diện số view trên ảnh để đối chiếu và cảnh báo sai lệch. Có thể tự làm dịch vụ OCR riêng; có chi phí, tính cho AccessTrade như một tính năng tạo giá trị | P2 (họp 14/12) |

## Các quy tắc khác

| Chủ đề | Quy tắc | Trạng thái |
| --- | --- | --- |
| Video bị xoá | Giữ như hiện nay. TikTok không tìm thấy 3 lần thì ngừng crawl, video × ngày hiện ở màn 3 với lý do "Không tìm thấy video". Đủ 6 lần thì hệ thống gắn tag "khong quet duoc video", không tự từ chối. Vận hành mở link, xác nhận, từ chối bài bằng thao tác có sẵn. Khi từ chối: thưởng chờ và chờ duyệt chuyển "Bị từ chối"; thưởng đã chi không thu hồi; view đã ghi giữ nguyên | Đã chốt (PO 14/12) |
| Lỗi do dữ liệu creator | Khi xử lý, vận hành chọn loại: **Link riêng tư**, **Link không tồn tại** (gồm video đã xoá), **Link sai**. Ba loại này gắn "Lỗi dữ liệu creator", không tính vào SOW của crawl service: không tính vào % cập nhật 24 giờ, tỉ lệ lỗi của đợt và các chỉ số chất lượng crawl | Theo email chị Vui (plan tháng 12) |
| Loại lỗi và trạng thái xử lý | Lưu thành **trường riêng của màn Theo dõi crawl**, có lịch sử thay đổi. Không dùng tag cảnh báo có sẵn của bài đăng (ai cũng gắn/bỏ tay được và không lưu lịch sử). Loại lỗi: Lỗi crawl hoặc Lỗi dữ liệu creator. Trạng thái: Chưa xử lý, Đang xử lý, Chờ duyệt, Đã xử lý, Bỏ qua, Tự đóng; kèm cờ "Quá hạn" | Theo review 15/12 |
| Token TikTok hết hạn | Dùng cờ hết hạn token có sẵn. Khi cờ bật, hệ thống gửi **một thông báo trong creator-app** (chuông thông báo có sẵn, bấm vào mở trang Quản lý tài khoản có nút Kết nối lại), mỗi lần hết hạn gửi một lần. Không email, không nhắc lặp. Trong lúc chờ, video hiện ở màn 3 mỗi ngày và vận hành nhập tay | Đã chốt (PO 14/12, họp 14/12) |
| Crawl lại | Ở màn 3, vận hành bấm Crawl lại một video hoặc nhiều video đã chọn của event đang chạy. Gọi crawl ngay; kết quả được ghi ở lượt xử lý kế tiếp (phút 50), vào ngày gửi request. Event đã kết thúc thì khoá. Không có nút Crawl lại cả event × nguồn: lỗi hàng loạt báo kỹ thuật | Đề xuất |
| Event kết thúc | Dừng crawl đúng ngày kết thúc. Ngày kết thúc được xét như mọi ngày: chỉ vào màn 3 khi cả ngày chưa có view. View sau lượt crawl thành công cuối của ngày kết thúc không được tính | Đã chốt (PO 11/12 và 14/12) |
| Báo cáo email | Gửi báo cáo cho operation@interspace.vn hằng ngày, tuần, tháng: % cập nhật 24 giờ, tỉ lệ lỗi theo nguồn, số cặp ở trạng thái Cần chú ý / Sự cố, số dòng màn 3 theo lý do và trạng thái, số dòng quá hạn SLA, số ngày bị lỡ, số lượt nhập tay, link về màn hình. Hệ thống chưa có job gửi email báo cáo và mã template cần AccessTrade cấp | Theo email chị Vui; **phạm vi mới**, kênh báo cho vận hành chưa chốt (họp 14/12) |
| Công cụ điều chỉnh khi đối soát | Cộng trừ view và thưởng trước khi hoàn tất đối soát; khoản đã trả xử lý âm ở kỳ sau | Chưa làm ở giai đoạn này (họp 14/12) |
| Support và migration | Việc kỹ thuật bù hàng loạt bằng backfill là task có tính phí | Theo họp 14/12 |

## Thứ tự làm

| Đợt | Vận hành nhận được | Việc phía kỹ thuật |
| --- | --- | --- |
| **P0a – Phát hiện** | Màn Thống kê, màn Danh sách request, màn Video chưa có view (chưa có nhập tay); Crawl lại; chọn loại lỗi và trạng thái; thông báo creator khi hết token | Bản ghi theo từng đợt chạy crawl; ghi trạng thái từng lượt crawl; xác định video × ngày chưa có view và hạn SLA; trường loại lỗi và trạng thái riêng có lịch sử; che API key và token khi hiện request; đặt thời gian chờ tối đa cho job |
| **P0b – Nhập tay** | Nhập view tay (event đang chạy và đã hết hạn, mọi nguồn), xem trước, số bằng chữ, ảnh bắt buộc, duyệt theo ngưỡng kép, hoàn tác, lịch sử nhập | Nhập tay qua đường `backfill-daily-view` cho một video (nội suy tới ngày đọc, chỉ ghi ngày trong event); khoá theo đối soát mọi trạng thái trừ Từ chối; kiểm lại lúc lưu; chặn kết quả trễ cho ngày đã nhập tay; không ghi phần chênh âm khi crawl thấp hơn số nhập tay; chặn Cập nhật thông số cho event đã hết hạn; hoàn tác theo mã truy vết |
| **P0c – Báo cáo** (phạm vi mới) | Email báo cáo ngày, tuần, tháng | Job gửi email; cần AccessTrade cấp mã template |
| P1 – Tự phục hồi | Ít dòng phải xử lý tay hơn | Dọn kết quả treo; tự gửi lại với khoảng cách dài hơn khi bị giới hạn tần suất (không trùng đợt sau) |
| P2 – Cải thiện | OCR đối chiếu số trên ảnh; lý do "View giảm"; công cụ điều chỉnh khi đối soát | Giữ log 90 ngày |

P0a không đụng tiền và không phụ thuộc câu hỏi nào còn mở, nên làm trước.

Ngoài phạm vi:
- tự crawl Instagram và Shopee;
- nhập tay hàng loạt, gom nhóm cho lỗi cả nguồn (kỹ thuật dùng backfill);
- tự từ chối video bị xoá;
- email hoặc nhắc lặp cho creator;
- gửi cảnh báo qua Telegram;
- thay đổi luật tự từ chối bài bị gỡ hashtag.

## Cách dùng trong công việc hằng ngày

1. Đầu giờ sáng: mở màn Thống kê. Dòng nào "Sự cố" hoặc "Không chạy" là lỗi hàng loạt: **báo kỹ thuật ngay**, kèm link màn Danh sách request đã lọc. Không nhập tay từng video cho lỗi hàng loạt; kỹ thuật bù bằng backfill.
2. Mở màn Video chưa có view, lọc theo ADV mình. Xử lý từ trên xuống theo hạn SLA.
3. Với mỗi dòng: mở link video.
   - Xem được view: chụp màn hình thấy số view và giờ, bấm Nhập view tay, nhập số, kiểm tra số bằng chữ và các ngày sẽ ghi, đính ảnh, lưu.
   - Video đã xoá, link riêng tư, link sai: chọn loại tương ứng. Video đã xoá thì từ chối bài bằng thao tác có sẵn; link riêng tư hoặc sai thì yêu cầu creator sửa.
   - View thật bằng 0: Bỏ qua, ghi chú.
   - Token TikTok hết hạn: nhập tay như bình thường; creator đã được thông báo trên web.
   - Muốn thử crawl lại trước (event đang chạy, còn xa hạn SLA): bấm Crawl lại, xem lại sau lượt xử lý kế tiếp.
4. Facebook, Threads, YouTube, Facebook Post: xử lý xong **trong ngày**, trước 17:30. TikTok: có thể để sáng hôm sau, trước 09:30 / 11:00.
5. Người duyệt: xử lý màn duyệt trong ngày, trước hạn SLA của dòng tương ứng. Cuối ngày kiểm ngẫu nhiên các lượt nhập.
6. Cuối buổi: không còn dòng nào gần hạn mà chưa xử lý. Cuối tuần, lễ: người trực xử lý toàn bộ danh sách trong lượt 13:00–15:00.
7. Trước khi kế toán lấy danh sách đối soát: lọc theo event và kỳ, bảo đảm không còn dòng chưa xử lý.

## Tiêu chí nghiệm thu

**Màn hình và phát hiện**

| # | Cho trước | Khi | Thì |
| --- | --- | --- | --- |
| AC1 | Đợt crawl TikTok 23:30 không gửi được request nào | Sau giờ dự kiến 30 phút | Màn Thống kê: dòng event × TikTok ở "Sự cố" hoặc "Không chạy" |
| AC2 | Bấm một dòng ở màn Thống kê | | Sang màn Danh sách request, lọc sẵn theo đợt đó |
| AC3 | Một request 50 link, 3 link lỗi | Mở request | Thấy trạng thái gửi, nội dung request và response; bấm vào thấy kết quả từng link; API key và token bị che |
| AC4 | Video Facebook, đợt 04:00 ngày 02/12 lỗi | 02/12 04:50 | Video × 02/12 hiện ở màn 3, hạn SLA 02/12 17:30 |
| AC5 | Video Facebook, đợt 04:00 ngày 02/12 thành công, đợt 16:00 lỗi | Cả ngày 02/12 | Video không hiện ở màn 3; lượt lỗi chỉ hiện ở màn Thống kê và Danh sách request |
| AC6 | Video TikTok, đợt 11:30 ngày 02/12 lỗi, đợt 23:30 thành công | 03/12 00:50 | Dòng video × 02/12 tự đóng, ghi "Đã có view" |
| AC7 | Video TikTok, đợt 11:30 ngày 02/12 đã gửi, tới 12:50 chưa có kết quả | 12:50 | Chưa hiện ở màn 3. Quá 2 giờ chưa có kết quả thì hiện với lý do "Lỗi nhà cung cấp" |
| AC8 | Video TikTok, đợt 11:30 ngày 02/12 lỗi | 02/12 12:50 | Video × 02/12 hiện, hạn SLA 03/12 11:00 |
| AC9 | Video Instagram không có view ngày 02/12 | | Không hiện ở màn 3, không tính vào % cập nhật |
| AC10 | Dòng đã qua hạn SLA, chưa tới thời điểm đóng | | Dòng vẫn ở màn 3, có cờ "Quá hạn", xếp lên đầu |
| AC11 | Dòng video × 02/12 chưa xử lý, 03/12 04:00 crawl thành công | 03/12 04:50 | Dòng tự đóng, ghi lỡ ngày; chỉ số "số ngày bị lỡ" tăng 1 |
| AC12 | Ca thật: 3 video TikTok của cùng một creator ở event Parkway (`6af2d9354109091a4e2300e2`) dừng crawl từ 25/11, event chạy tới 30/11 | Chạy lại kịch bản trên bản sao dữ liệu | Mỗi video hiện ở màn 3 từ 25/11 mỗi ngày tới 30/11; nhập tay theo từng ngày hoặc một lần sau khi kết thúc đều ra số từng ngày; đối chiếu với số đếm tay ngày 30/11 |
| AC13 | Video có cờ hết hạn token | Cờ bật | Creator nhận một thông báo web, bấm vào mở trang Quản lý tài khoản; không có email; video hiện ở màn 3 với lý do "Token TikTok hết hạn" |
| AC14 | Vận hành chỉ được phân ADV A | Mở 3 màn | Chỉ thấy event của ADV A |
| AC15 | Vận hành chọn loại "Link riêng tư" cho một video | Lưu | Video có loại "Lỗi dữ liệu creator", không tính vào % cập nhật và tỉ lệ lỗi; lịch sử ghi người và giờ đổi |

**Nhập tay**

| # | Cho trước | Khi | Thì |
| --- | --- | --- | --- |
| AC16 | Event đang chạy; tổng tới hết 01/12 là 10.000; 02/12 chưa có view | 02/12 09:00 nhập 10.600 kèm ảnh | 02/12 ghi 600; dòng chuyển Đã xử lý |
| AC17 | Như AC16, sau khi nhập | 02/12 16:00 crawl được 10.900 | 02/12 ghi thêm 300 |
| AC18 | Như AC16, sau khi nhập | 02/12 16:00 crawl được 10.400 | Không ghi phần chênh âm; tổng giữ 10.600; lượt nhập có cờ "Crawl thấp hơn số nhập tay" |
| AC19 | Tổng tới hết 01/12 là 10.000; 02/12 và 03/12 chưa có view; event đang chạy | 03/12 09:00 nhập 11.000 | 02/12 ghi 500, 03/12 ghi 500 |
| AC20 | Event kết thúc 04/12; tổng tới hết 03/12 là 11.000; 04/12 chưa có view | 07/12 10:00 nhập 12.500 | 04/12 ghi 375; phần của 05–07/12 bị bỏ; xem trước hiện rõ phần bị bỏ |
| AC21 | Đã nhập tay cho 05/12 lúc 06/12 14:00 | Kết quả trễ của request gửi 05/12 23:30 về lúc 06/12 14:50 | Số của 05/12 không đổi; kết quả có trong lịch sử |
| AC22 | Video có request đang chờ callback (dưới 2 giờ) cho ngày cần nhập | Mở form nhập | Không nhập được, báo đang chờ kết quả |
| AC23 | Video đã ghi tổng 1.000 | Nhập 900 | Không lưu được |
| AC24 | Form nhập 1234567 | | Form hiện "một triệu hai trăm ba mươi bốn nghìn năm trăm sáu mươi bảy" |
| AC25 | Nhập không đính ảnh | Lưu | Không lưu được |
| AC26 | Tổng đã ghi 10.000 | Nhập 16.000 (tăng 60%, 6.000 view) | Chờ duyệt; chưa ghi view và thưởng |
| AC27 | Tổng đã ghi 1.000 | Nhập 1.600 (tăng 60%, 600 view) | Ghi ngay, không cần duyệt (chưa vượt ngưỡng tuyệt đối) |
| AC28 | Lượt nhập đang chờ duyệt | Crawl thành công trước khi duyệt | Lượt nhập tự huỷ, ghi theo crawl |
| AC29 | Có bản đối soát ở trạng thái Chờ chứa ngày 05/12 của event | Lưu lượt nhập cho 05/12 | Không lưu được, báo ngày đã khoá đối soát; dòng tự đóng |
| AC30 | Mở form lúc chưa có đối soát; trước khi lưu kế toán lấy danh sách đối soát chứa ngày đó | Bấm lưu | Không lưu được |
| AC31 | Bản đối soát chứa ngày 05/12 bị Từ chối | Nhập cho 05/12 | Lưu được |
| AC32 | Lượt nhập đã ghi, ngày chưa bị khoá | Người có quyền duyệt thưởng bấm Hoàn tác | Số liệu, thưởng, mốc view về như trước lượt nhập; lịch sử ghi người hoàn tác |
| AC33 | Event đã hết hạn | Dùng Cập nhật thông số cho video của event đó | Bị chặn |
| AC34 | Mission đã hết hạn, video thiếu view một ngày | Nhập tay | Số liệu ngày cập nhật; thưởng mission không đổi |
| AC35 | Ngân sách event đã hết | Nhập tay làm phát sinh thưởng | Thưởng sinh theo cơ chế vượt ngân sách có sẵn, không chi |
| AC36 | Nhân viên không có quyền "Nhập view tay" | Mở màn 3 | Không thấy nút Nhập view tay |
| AC37 | Có lượt nhập bất kỳ | Mở tab Lịch sử nhập tay | Thấy người nhập, giờ nhập, số nhập, giờ đọc, ảnh, người duyệt, các ngày được ghi và số từng ngày |

**Báo cáo** (P0c)

| # | Cho trước | Khi | Thì |
| --- | --- | --- | --- |
| AC38 | Tới giờ gửi báo cáo ngày | Hệ thống gửi | operation@interspace.vn nhận email đủ các chỉ số ở quy tắc Báo cáo email |
| AC39 | Sáng thứ Hai và ngày 1 hằng tháng | Hệ thống gửi | Có báo cáo tuần và tháng, kèm so sánh kỳ trước |

## Đo thành công, rủi ro và việc còn mở

### Chỉ số

| Chỉ số | Hiện tại | Mục tiêu |
| --- | --- | --- |
| Từ lúc một đợt crawl hỏng hàng loạt tới lúc hiện "Sự cố" | Không có màn hình | Dưới 2 giờ |
| Dòng ở màn 3 được xử lý trong hạn SLA | Không đo được | 100% |
| Số ngày bị lỡ (video × ngày tới thời điểm đóng mà chưa có view) | Không đo được | 0 ngày thường; tối đa 1 ngày mỗi video trong trường hợp xấu nhất |
| % video đang theo dõi có lượt crawl thành công trong 24 giờ | Không đo được | Từ 98% trở lên |
| Tỉ lệ lượt nhập sai qua audit | Không có | Dưới 5% |
| Cách khắc phục khi thiếu view | Dev chạy migration | Vận hành thao tác trên admin trong ngày |

### Rủi ro

| Rủi ro | Ảnh hưởng | Cách giảm |
| --- | --- | --- |
| Vận hành phải nhập trong ngày cho Facebook, Threads, YouTube, Facebook Post kể cả khi đợt thứ hai có thể thành công | Khối lượng nhập tay cao hơn mức thật sự cần | Đánh đổi để không lỡ ngày. Theo dõi tỉ lệ dòng tự đóng sau khi đã nhập; nếu cao thì xem lại lịch crawl (dời đợt thứ hai sớm hơn) |
| Không có người trực cuối tuần, lễ | Lỡ 2 ngày trở lên, vi phạm yêu cầu SLA | Phân công trực (Câu hỏi mở Q2) |
| Kế toán lấy danh sách đối soát sớm | Ngày chưa xử lý bị khoá, tính là lỡ | Lịch lấy danh sách sau hạn SLA; hệ thống cảnh báo khi tạo đối soát |
| Số nhập tay sai hoặc cao hơn thực tế | Trả thưởng sai; lượt crawl sau thấp hơn | Ảnh bắt buộc, số bằng chữ, ngưỡng duyệt kép, audit 20%, hoàn tác trước khoá đối soát. Sai đã chi thì vận hành chịu, không migration |
| Facebook hiện số view làm tròn (ví dụ 1,2K) | Không đọc được số chính xác | Nhập theo số hiện; ghi chú làm tròn; người review chấp nhận sai số do làm tròn |
| Nội suy theo ngày không khớp view thật từng ngày | Số từng ngày là ước lượng | Chấp nhận, cùng công thức với backfill; tổng luôn đúng tới ngày đọc |
| P0 lớn | Ra mắt chậm | Tách P0a / P0b / P0c; P0a không đụng tiền nên làm trước |
| Lỗi hàng loạt cả nguồn | Màn 3 rất dài | Báo kỹ thuật, kỹ thuật bù bằng backfill; không nhập tay từng video |

### Câu hỏi mở

| # | Câu hỏi | Trạng thái |
| --- | --- | --- |
| Q1 | Giờ làm việc của vận hành có đúng 08:00–17:30, thứ Hai–thứ Sáu không? | Cần vận hành xác nhận |
| Q2 | Cuối tuần, lễ: có người trực một lượt 13:00–15:00 không? Nếu không, chấp nhận lỡ ngày cuối tuần (vi phạm "xấu nhất 1 ngày") | Cần PO và vận hành chốt |
| Q3 | Lịch lấy danh sách đối soát thực tế của kế toán; có đồng ý chỉ lấy từ 17:30 ngày làm việc thứ 2 sau ngày cuối kỳ không? | Cần kế toán xác nhận |
| Q4 | Số nhập thấp hơn số đang có: chặn (đề xuất) hay cho phép? | Họp 14/12 chưa kết luận |
| Q5 | Ngày nằm giữa bị khoá đối soát: phần view của ngày đó bỏ (đề xuất) hay trả bù ở kỳ sau? | Cần PO chốt |
| Q6 | View nhập tay có tính mốc thưởng không, hay thêm cờ cho từng lượt nhập? | Họp 14/12 chưa chốt |
| Q7 | Ngưỡng duyệt kép: 50% là con số tạm đặt (họp 14/12); ngưỡng tuyệt đối 5.000 view hay theo số tiền thưởng? | Cần PO chốt |
| Q8 | Cơ chế review: audit 20% cuối ngày và ngưỡng sai 5% có áp dụng không? | Họp 14/12 chưa chốt |
| Q9 | Kênh báo cho vận hành? Họp 14/12 nghiêng về: vận hành tự vào màn hình xem, không cần đẩy thông báo. Báo cáo email theo email chị Vui là phạm vi mới (P0c) | Họp 14/12 chưa chốt |

### Bước tiếp theo

- [ ] PO, vận hành, kế toán trả lời Q1–Q9.
- [ ] Định cập nhật tech spec theo PRD 2.0.
- [ ] Ước lượng công P0a, P0b, P0c.
- [ ] QC lập checklist từ mục Tiêu chí nghiệm thu, gồm ca thật AC12.
- [ ] Sau 1 tháng vận hành, Ngân gửi đánh giá để chỉnh ngưỡng, SLA và báo cáo.

### Nguồn

- [Crawl view: rà soát điểm yếu và đề xuất nâng cấp (anh Vĩnh, 27/11/2026)](https://github.com/viewboost/accesstrade-docs/blob/main/ambassador/giam-sat-crawl-view/phan-tich-crawl-view-2026-11-27.md)
- [Meeting "Rà soát cào dữ liệu video, kiểm thử và mở rộng dán link" (10/12/2026)](https://diso.doraverse.com/meetings/shared/VViWobyM)
- [Meeting "Rà soát luồng cào view, nhập thủ công và chuẩn bị phát hành hệ thống" (14/12/2026)](https://diso.doraverse.com/meetings/shared/1Y861IyD), gồm transcript đầy đủ
- Review trên PR #47: Định (11/12, 14/12), anh Vĩnh (15/12)

## Lịch sử thay đổi

| Phiên bản | Ngày | Nội dung |
| --- | --- | --- |
| 1.0 | 10/12/2026 | Bản đầu, đối chiếu meeting 10/12 |
| 1.1 | 11/12/2026 | Đánh dấu Đã chốt / Đề xuất; kiểm theo ngày lúc 13:00; view nhập tay là tổng view; kiểm soát nhập tay; tiêu chí nghiệm thu |
| 1.2 | 11/12/2026 | Quyết định PO 11/12: nhập tay là tính năng mới; chấp nhận view dồn; từ chối bài huỷ thưởng chưa chi; event kết thúc dừng crawl |
| 1.3 | 14/12/2026 | Nhập tay chỉ cho event đã hết hạn; video bị xoá gắn tag, vận hành tự từ chối; sửa theo review dev 14/12 |
| 1.4 | 14/12/2026 | Theo email chị Vui: lỗi dữ liệu creator ngoài SOW; tag; báo cáo email |
| 1.5 | 14/12/2026 | Bỏ kiểm riêng đợt crawl cuối của ngày kết thúc |
| 1.6 | 14/12/2026 | Chia đều nhiều ngày; quá hạn không tự rời; kỳ chốt là Hoàn thành; nhắc creator chỉ thông báo web |
| 2.0 | 15/12/2026 | Viết lại theo họp 14/12 và review của anh Vĩnh 15/12. Tách 3 màn: Thống kê, Danh sách request, Video chưa có view trong ngày (video × ngày thiếu, xếp theo SLA). Thêm rule vào/rời, cách tính SLA theo nguồn và timeline chứng minh (nguồn sớm, nguồn muộn, lỗi nhiều ngày, ngày kết thúc, cuối tuần, đối soát). Nhập tay cho cả event đang chạy. Thay chia đều bằng nội suy tới ngày đọc (công thức backfill). Khoá theo đối soát mọi trạng thái trừ Từ chối. Crawl thấp hơn số nhập tay thì không ghi phần chênh âm. Ngưỡng duyệt kép, màn duyệt, hoàn tác, số bằng chữ, lịch sử nhập. Dùng cơ chế vượt ngân sách có sẵn. Loại lỗi và trạng thái lưu thành trường riêng. Lỗi hàng loạt do kỹ thuật bù. Tách P0a / P0b / P0c. AC1–AC39 |
| 2.1 | 15/12/2026 | Đối chiếu transcript đầy đủ họp 14/12: thêm xếp theo lần có view gần nhất và tô màu video lâu chưa có view; ghi rõ hệ thống chỉ hiện và chừa chỗ nhập, lỡ ngày là trách nhiệm vận hành; vai trò người nhập, người review, audit 20%, ngưỡng sai 5%; nhập cao hơn thực tế thì ngày sau không phát sinh thêm view; 50% là số tạm đặt; kênh báo vận hành nghiêng về tự vào màn hình; OCR có chi phí. Thêm luật hiện tại: kết quả cũ về sau kết quả mới chưa được bỏ qua (đã kiểm code 15/12) |
