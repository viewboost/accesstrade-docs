# So sánh hai phương án nâng cấp HDBank Creator

| Mục | Nội dung |
| --- | --- |
| Dự án | Ambassador – creator portal |
| ADV | HDBank (`creator.hdbank.com.vn`) |
| Ngày | 21/12/2026 |
| Phiên bản | 1.0 |
| Code đối chiếu | `origin/release` của AT-Core/ambassador, commit `b1306521b` (10/12/2026) |

## Bối cảnh

HDBank cần chức năng **mã nhân viên**. Chức năng này đã có trên portal dùng chung (`creator-app`), còn trang HDBank Creator đang chạy trên một bản frontend riêng (`hdbank/`) chưa có. Có hai cách đưa chức năng tới HDBank:

| | Phương án 1 | Phương án 2 |
| --- | --- | --- |
| Tên | Chuyển HDBank sang portal dùng chung | Giữ frontend riêng, bổ sung và nâng nền tảng |
| Tài liệu | [prd-migrate-hdbank-2026-12-21.md](prd-migrate-hdbank-2026-12-21.md) | [prd-hdbank-giu-frontend-rieng-2026-12-21.md](prd-hdbank-giu-frontend-rieng-2026-12-21.md) |
| Ý chính | `creator.hdbank.com.vn` chạy trên portal dùng chung. Phần cấu hình được thì giống bản hiện tại; phần không cấu hình được theo chuẩn chung của portal | Giữ `hdbank/` và giao diện; mang sang mã nhân viên, 4 bản sửa lỗi, cách đọc cấu hình qua API; nâng Node, umi, React |

Cả hai đều giữ nguyên số liệu, đăng nhập, link cũ và có mã nhân viên. Khác nhau ở giao diện: phương án 2 giữ nguyên; phương án 1 đổi một số chỗ theo chuẩn chung của portal, cần HDBank chấp nhận.

## So sánh

| Tiêu chí | Phương án 1: chuyển sang portal | Phương án 2: giữ frontend riêng |
| --- | --- | --- |
| **Giao diện** | Phần cấu hình được giống bản hiện tại: logo, màu thương hiệu, nội dung, chân trang, trang Liên hệ, trang Q&A. Phần không cấu hình được theo chuẩn chung: đã dựng thử và chụp so, có 18 điểm khác (bố cục banner, thứ tự khối, màu tiêu đề, kiểu nút, khung chiến dịch…) và trang cá nhân kiểu mới. HDBank cần chấp nhận các điểm này | Không đổi. Nghiệm thu bằng ảnh chụp trước và sau |
| **Mã nhân viên** | Có sẵn | Mang sang khoảng 700 dòng từ portal; backend có sẵn |
| **4 lỗi của bản riêng** (có 1 lỗi bảo mật) | Hết ngay khi chuyển | Vá theo 4 commit có sẵn trên portal |
| **Nền tảng** | Node 22, umi 4, React 18 có sẵn | Phải nâng: Node 14 → 22, umi 3 → 4, React 16 → 18, Koa → Express, `node-sass` → `sass`. Giữ Bootstrap, antd 4, moment để giao diện không đổi |
| **Sửa nội dung trên admin** | Toàn bộ: nội dung, ảnh, màu, bố cục, tính năng | Phần nội dung: liên hệ, mạng xã hội, bài viết, SEO, GTM, đoạn giới thiệu. Màu và bố cục vẫn trong code |
| **Phải làm thêm trên portal** | Banner cảnh báo ngân sách, nút "Tải App HDBank", giờ làm việc trang Liên hệ, sửa chữ viết cứng. Làm dạng tuỳ chọn theo ADV. Không làm riêng cho HDBank các điểm giao diện không cấu hình được | Không. Các phần trên bản riêng đã có |
| **Backend** | Không sửa | Không sửa |
| **Phát hành** | Đổi đích tên miền `creator.hdbank.com.vn` sang portal; cần diễn tập quay lại bản cũ | Deploy bản `hdbank` như mọi lần, không đổi tên miền |
| **Kiểm thử** | Kiểm phần cấu hình hiển thị đúng; gửi HDBank bộ ảnh so sánh để duyệt các điểm khác | So mọi trang trước và sau trên cùng một bản |
| **Rủi ro chính** | HDBank không chấp nhận một số điểm giao diện khác, phải làm thêm; trang cần đăng nhập và khối chiến dịch với 6 chiến dịch thật chưa so được | Nâng umi 4 làm hỏng SSR, hydrate, hoặc mất GTM ở `document.ejs` (đều đã gặp và có cách xử lý khi portal nâng) |
| **Thời gian tới khi có mã nhân viên** | Sau khi HDBank duyệt giao diện, xong 4 việc làm thêm và chuyển tên miền | Phát hành được ngay sau việc mang chức năng sang, trước khi nâng nền tảng |
| **Về lâu dài** | Một bản code chung; tính năng mới của portal HDBank có ngay | Vẫn hai bản; tính năng mới của portal phải mang sang thủ công |
| **Dùng lại cho ADV khác** | HDBank dùng chung chuẩn giao diện với các ADV khác; cải tiến của portal áp ngay cho HDBank | Cách nâng umi 4 dùng lại được cho các bản riêng khác (fecredit, vpbank, tpbank, mbbank… đều đang ở umi 3) |

## Khối lượng công việc

| Hạng mục | Phương án 1 | Phương án 2 |
| --- | --- | --- |
| Nhập cấu hình trên admin | Toàn bộ (định danh, hình ảnh, giao diện, nội dung, SEO, tính năng) | Phần nội dung, SEO, GTM |
| Chức năng mới trên frontend | 5.1 banner ngân sách, 5.2 nút Tải App, 5.3 giờ làm việc, 5.4 sửa chữ viết cứng | Mã nhân viên |
| Giao diện | Không làm riêng; theo chuẩn chung | Không |
| Sửa lỗi | Không | 4 lỗi |
| Nền tảng | Không | Nâng umi 4, React 18, Node 22 theo danh sách bẫy đã biết |
| Máy chủ | Đổi đích tên miền | Chèn cấu hình vào trang ở máy chủ SSR |
| Chụp so | Để HDBank duyệt các điểm khác ([Phụ lục A](prd-migrate-hdbank-2026-12-21.md#phụ-lục-a-ảnh-so-sánh-bản-hdbank-hiện-nay-và-portal)) | Mọi trang, trước và sau, để nghiệm thu |

Mốc tham khảo: portal dùng chung nâng từ umi 3 lên umi 4 trong commit `219249f80` (11/09/2026), các lỗi nền tảng phát sinh được sửa xong trong khoảng 13–14/09/2026. Công cụ thể cho từng phương án: chờ dev ước lượng theo danh sách việc ở mỗi PRD.

## Khi nào chọn phương án nào

**Chọn phương án 1 khi:**
- HDBank chấp nhận giao diện thay đổi một số chỗ theo chuẩn chung của portal. Phần không cấu hình được sẽ giữ theo chuẩn chung, không làm riêng cho HDBank.
- Muốn bỏ hẳn bản riêng, gom HDBank về một bản code chung với các ADV khác.

**Chọn phương án 2 khi:**
- HDBank muốn giữ nguyên giao diện hiện tại.
- Cần đưa mã nhân viên tới HDBank sớm.
- Muốn tránh bước chuyển tên miền và quay lại.

## Đề xuất

**Phương án 2.** Lý do:

1. Giao diện không đổi, không cần HDBank duyệt thay đổi giao diện.
2. Mã nhân viên ra được sớm nhất: phát hành cùng 4 bản sửa lỗi trước, trên nền hiện tại.
3. Rủi ro của việc nâng nền tảng đã biết trước: portal đã đi qua đúng các bước này và ghi lại từng bẫy.
4. Không đổi tên miền, không cần kế hoạch quay lại.

Phương án 1 vẫn để ngỏ. Sau khi HDBank lên umi 4 (phương án 2, việc 3), khoảng cách giữa hai bản nhỏ đi, việc chuyển sang portal về sau sẽ nhẹ hơn.
