# Use case: Theo dõi crawl

| Mục | Nội dung |
| --- | --- |
| Dự án | Ambassador – admin |
| Ngày | 25/12/2026 |
| Phiên bản | 1.1 |
| Trạng thái | Nháp |
| Đi kèm | [Yêu cầu](yeu-cau-2026-12-25.md), [Tech-spec](tech-spec-theo-doi-crawl-2026-12-25.md) |

Mỗi use case một dòng. Tiêu chí nghiệm thu viết theo cái vận hành thấy trên màn hình hoặc kiểm được trong dữ liệu. Thuật ngữ:

- **Dòng theo dõi**: một dòng trong `content-metrics-daily`, ứng với một video trong một ngày.
- **Nhóm**: phân loại đầu ngày của video (`WAIT_CRAWL`, `MANUAL`, `USER_SOCIAL`, `LINK_RECHECKING`, `LINK_CHECK`), xem tech-spec mục 5.
- **Có số trong ngày**: video có ít nhất một lần lấy được view trong ngày (crawl, nộp bài, nhập tay, crawl lại).

## Ghi nhận dữ liệu

| ID | Use case | Tiêu chí nghiệm thu (gồm trường hợp lỗi) | Trạng thái |
| --- | --- | --- | --- |
| UC-15 | Hệ thống tạo dòng theo dõi đầu ngày cho mọi video cần lấy số | Lúc 00:05, mỗi bài `status != rejected` thuộc event đang chạy có đúng một dòng của ngày đó, có đối tác và event để lọc. Bài `rejected`, bài của event không chạy, bài của mission không có dòng. Chạy lại job trong cùng ngày không tạo dòng thứ hai. Video có dòng hôm qua thì dòng hôm nay mang sang lần cập nhật tự động, thủ công gần nhất | DRAFT |
| UC-16 | Hệ thống phân nhóm và ghi lý do cho từng video lúc tạo dòng | Instagram, Instagram Reels, Shopee vào `MANUAL` / `manual_source`. Facebook, Facebook Reels, Facebook Post khi Facebook đang tắt vào `MANUAL` / `source_disabled`. TikTok có tài khoản liên kết đã xoá, không active hoặc token hết hạn vào `USER_SOCIAL` với lý do tương ứng. TikTok `totalNotFound` 3–5 vào `LINK_RECHECKING`; từ 6 vào `LINK_CHECK`. Còn lại vào `WAIT_CRAWL`. Một video chỉ có một nhóm, xét theo thứ tự trên | DRAFT |
| UC-17 | Hệ thống tạo dòng theo dõi khi creator nộp bài | Nộp bài thành công vào event thì có dòng của hôm nay ngay sau khi nộp. Lượt crawl lúc nộp có số thật thì dòng ở trạng thái thành công, có view. Bài dùng dữ liệu mặc định (Instagram, Facebook đang tắt) thì dòng ở trạng thái chưa có số. Nộp lỗi (crawl lỗi, trùng link…) thì không có dòng. Bài nộp vào mission không có dòng | DRAFT |
| UC-18 | Hệ thống ghi tiến trình crawl của từng video trong ngày | Job gửi được thì dòng chuyển "đang crawl" và tăng số lần gửi. Gửi lỗi tạm thời thì "đang gửi lại". Gửi lỗi hết lượt thì "lỗi" / `send_failed`. Kết quả về có view thì "thành công", tăng số lần thành công. Kết quả báo lỗi thì "lỗi" kèm lý do và câu lỗi gốc, tăng số lần lỗi. Đã thành công trong ngày thì lượt sau lỗi vẫn giữ "thành công", chỉ tăng bộ đếm. Mỗi lượt chạy (ví dụ TikTok 11:30 và 23:30) xem được riêng. Việc chọn video và gửi crawl của job không đổi | DRAFT |
| UC-19 | Hệ thống ghi kết quả về muộn vào đúng ngày gửi | Lượt 23:30 có kết quả sau 0h thì kết quả ghi vào dòng của ngày gửi, không vào dòng ngày hôm sau | DRAFT |
| UC-09 | Hệ thống đánh dấu video quá 2 giờ chưa có kết quả | Mỗi giờ, sau khi xử lý kết quả crawl, video "đang crawl" quá 2 giờ chuyển "lỗi" / `timeout`, tăng số lần quá hạn. Kết quả về muộn sau đó vẫn được ghi và trừ lại số lần quá hạn | DRAFT |
| UC-20 | Hệ thống chuyển video sang nhóm tài khoản liên kết khi không lấy được token lúc crawl | Job TikTok đã liên kết không lấy được access token của một tài khoản thì mọi video của tài khoản đó trong ngày chuyển `USER_SOCIAL` / `token_unavailable` | DRAFT |
| UC-10 | Hệ thống ghi lần cập nhật view tự động và thủ công gần nhất | Crawl có view thì cập nhật lần tự động. Cập nhật thông số, Cộng trừ thủ công, Bù view, Crawl lại ghi được view thì cập nhật lần thủ công, tăng số lần thủ công, dòng hôm nay thành "thành công". Thao tác tay không ghi được view thì không đổi gì | DRAFT |

## Màn hình

Bộ lọc chung: đối tác, event, khoảng ngày (mặc định 7 ngày gần nhất, tối đa 90). Chỉ thấy đối tác trong phạm vi được phân.

| ID | Use case | Tiêu chí nghiệm thu (gồm trường hợp lỗi) | Trạng thái |
| --- | --- | --- | --- |
| UC-01 | Vận hành xem sức khoẻ: thẻ số và biểu đồ theo ngày | Có thẻ tổng số bài đăng và mỗi trạng thái một thẻ; tổng các thẻ trạng thái bằng thẻ tổng. Biểu đồ theo ngày: mỗi trạng thái một đường một màu, thêm đường tổng màu riêng. Bài chỉ được đếm ở ngày có dòng theo dõi: event kết thúc thì từ hôm sau không còn. Đổi bộ lọc thì thẻ và biểu đồ đổi theo | DRAFT |
| UC-22 | Vận hành xem thống kê lỗi và bỏ qua theo lý do | Hai bảng: lỗi và bỏ qua, mỗi lý do một dòng kèm số lượng, nhiều nhất lên trước. Bấm một lý do thì sang màn Lượt đã lọc sẵn trạng thái và lý do đó | DRAFT |
| UC-23 | Vận hành xem danh sách lượt theo dõi, mới nhất trước | Mỗi dòng là một bài trong một ngày: ngày, bài, creator, đối tác, event, nền tảng, nhóm, trạng thái, lý do kèm câu lỗi gốc, view, số lần gửi / thành công / lỗi / quá hạn / thủ công, lần cập nhật tự động và thủ công gần nhất. Ngày mới nhất lên trước. Lọc theo đối tác, event, trạng thái, lý do, khoảng ngày. Mở một dòng thấy từng lượt chạy trong ngày. Khoảng quá 90 ngày thì báo lỗi | DRAFT |

## Để sau

| ID | Use case |
| --- | --- |
| UC-11 | Vận hành tự thêm, sửa danh sách tag tay |
| UC-12 | Vận hành giao video cho người xử lý |
| UC-13 | Vận hành bấm crawl lại ngay từ màn Theo dõi video |
| UC-21 | Báo creator liên kết lại tài khoản tự động (nhóm `USER_SOCIAL` sẽ sửa lại sau) |
| UC-24 | Màn Content: đánh giá một bài đang ở mức nào (founder đang cân nhắc) |
| UC-04, UC-05, UC-07 | Danh sách video, lọc video cần xử lý, tag tay: xem lại khi thiết kế màn Content |

## Thay đổi so với danh sách đã duyệt

| ID | Thay đổi |
| --- | --- |
| UC-01 | Thành thẻ số theo trạng thái và biểu đồ theo ngày (gộp UC-14) |
| UC-02, UC-03 | Thay bằng UC-23 (màn Lượt, đọc dòng theo dõi). Không còn danh sách request và chi tiết request, response |
| UC-04, UC-05, UC-07 | Chuyển sang chờ màn Content |
| UC-06 | Bỏ. Tag tự động được thay bằng nhóm và lý do ghi trên dòng theo dõi |
| UC-08 | Bỏ. Không còn màn nào dùng bản ghi theo request |
| UC-14 | Gộp vào UC-01 |
| UC-15 – UC-20, UC-22, UC-23 | Mới |
| UC-21, UC-24 | Mới, để sau |
