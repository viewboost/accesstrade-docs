# Mapping trang HDBank → creator-app

> Ngày 18/12/2026. Đối chiếu code `hdbank/` và `creator-app/` (repo ambassador, develop 17/12) và kiểm nhanh 2 trang đang chạy:
> - HDBank: https://creator.hdbank.com.vn/hdbank/hdbankvisa/chi-tiet
> - creator-app (đang phục vụ NCB): https://ncb-creators.koc.com.vn/
>
> Bối cảnh: hướng 1 trả lời chị Vui (request CBNV HDBank) là chuyển HDBank về creator-app và đóng trang riêng. Bảng này dùng cho bước 1 "Rà soát chênh lệch tính năng".

**Ký hiệu cột Trạng thái**
- ✅ **Có sẵn**: creator-app đã có, không phải làm gì
- ⚙️ **Cấu hình**: Admin nhập trên màn Cấu hình ứng dụng, không cần code
- ⚠️ **Thiếu**: creator-app chưa có, AT chọn **bỏ** hoặc **phát triển thành tính năng chung**
- ➕ **Thêm mới**: HDBank chưa có, chuyển sang thì được thêm

---

## 1. Đường dẫn

Trên creator-app tên miền đã xác định đối tác, nên đoạn `/hdbank` bị bỏ khỏi link. Link cũ tự chuyển hướng sang link mới (`legacy-url.js`), link đã chia sẻ trên TikTok/Facebook không bị lỗi 404.

| Màn | Link HDBank hiện tại | Link trên creator-app | Trạng thái |
|---|---|---|---|
| Trang chủ | `/hdbank` | `/` | ✅ link cũ tự chuyển hướng |
| Chi tiết chiến dịch | `/hdbank/hdbankvisa/chi-tiet` | `/hdbankvisa/chi-tiet` | ✅ link cũ tự chuyển hướng |
| Bài đăng / Thể lệ / Hướng dẫn | `/hdbank/{chiến dịch}/bai-dang` · `/the-le` · `/huong-dan` | `/{chiến dịch}/bai-dang` · `/the-le` · `/huong-dan` | ✅ link cũ tự chuyển hướng |
| Các trang tài khoản, liên hệ, bài viết, thông báo, hợp đồng, đăng nhập TikTok | `/tai-khoan`, `/lien-he`, `/bai-viet/:id`, `/hop-dong-dien-tu`… | Giữ nguyên đường dẫn | ✅ |
| Hoa hồng affiliate | Không có | `/hoa-hong-affiliate`, `/{chiến dịch}/affiliate/:id` | ➕ phân hệ affiliate, mặc định tắt, không cần bật |

Lưu ý: slug chiến dịch không được trùng tên trang tĩnh (`lien-he`, `tai-khoan`…). Các slug HDBank hiện có (hdbankvisa, tietkiemtyphu, vaynhanhguitot, checkinhdbank…) không trùng.

## 2. Nhận diện thương hiệu và thông tin chung

| Hạng mục | HDBank hiện tại (gán cứng trong code) | Trên creator-app | Trạng thái |
|---|---|---|---|
| Logo, logo mobile, favicon, ảnh trang trí 2 bên | File ảnh trong code | Tab Ảnh: `logoImage`, `logoMobileImage`, `favicon`, `decorLeft/Right` | ⚙️ |
| Màu, font | CSS riêng của HDBank | Tab Thương hiệu: màu chính, dải màu, tải file font | ⚙️ |
| Tiêu đề trang, mô tả, ảnh chia sẻ | "HDBank Creator - Sáng tạo video nhận thưởng mỗi ngày cùng HDBank." | Tab SEO | ⚙️ |
| Mã GTM | `GTM-N7MRRDSR` gán trong code | Tab SEO → ô Mã Google Tag Manager | ⚙️ |
| Firebase Analytics | **Đã gỡ** (01/10) để site chỉ bắn đo lường vào GTM của HDBank | creator-app **vẫn bật** Firebase Analytics | ⚠️ cần xác nhận HDBank có chấp nhận không, nếu không thì phải thêm cờ tắt theo đối tác |
| Hotline, email, website, địa chỉ (Số 02 Tôn Đức Thắng, P. Sài Gòn) | Gán trong code chân trang và trang Liên hệ | Tab Nội dung: `contact.*`, `website` | ⚙️ |
| Fanpage, YouTube, TikTok HDBank | Gán trong code | Tab Nội dung: `contact.facebook/youtube/tiktok/zalo` | ⚙️ |
| Bài Q&A, Điều khoản, Chính sách | ID bài gán cứng làm mặc định | Tab Nội dung: `articleIds`. Bài phải thuộc đối tác HDBank, nếu không thì hệ thống chặn xuất bản | ⚙️ |
| Chân trang | Kiểu đầy đủ: logo, địa chỉ, hotline, email, Điều khoản, mạng xã hội | Bố cục ④ → **Phương án 2 "kiểu đầy đủ"** (thiết kế lấy từ chân trang HDBank) | ⚙️ |
| Tiêu đề hộp đăng nhập | "Đăng nhập để tham gia HDBank Creator" | "Đăng nhập để tham gia {tên đối tác}" → ra "…tham gia HDBank" | ✅ chữ khác một chút |
| Menu đầu trang | **HDBank Challenge** · Q&A · Liên hệ | **Thử thách** · Q&A · Liên hệ · **Về HDBank** | ⚠️ tên mục menu gán cứng, không đổi được thành "HDBank Challenge" |

## 3. Trang chủ

| Khối | HDBank hiện tại | Trên creator-app | Trạng thái |
|---|---|---|---|
| Banner trượt | Có | Khối Đầu trang / Banner | ⚙️ |
| 3 thẻ số liệu | Nằm dưới banner | Khối Số liệu, chỉnh nền, màu chữ, icon | ⚙️ |
| Giới thiệu "GIỚI THIỆU VỀ HDBANK CREATOR" | Đoạn dài có emoji, chữ đậm từng cụm | Khối Giới thiệu: tiêu đề ≤ 120 ký tự, mô tả ≤ 1000 ký tự, **chữ thường, không in đậm được**. **Chỉ có ở Phương án 2** | ⚠️ mất chữ đậm, xem lưu ý dưới bảng |
| Danh sách chiến dịch "HDBANK CREATOR CHALLENGE" | Thẻ dọc trượt ngang, với mọi số chiến dịch | Đổi được tiêu đề khối. Phương án 1: thẻ dọc như HDBank. Phương án 2: tự đổi bố cục theo số chiến dịch (1 → thẻ lớn, 2 → thẻ ngang, từ 3 → thẻ dọc) | ⚙️ xem lưu ý |
| "TOP HDBANK CREATOR VIDEO" | Có | Khối Nội dung nổi bật / TOP, đổi được tiêu đề | ⚙️ |
| Khối khác | Không có | Bảng xếp hạng, Creator mới nhất, Các bước tham gia, Câu hỏi thường gặp | ➕ tuỳ chọn |

**Lưu ý chọn phương án trang chủ:** không phương án nào giống hệt HDBank hiện tại.
- **Phương án 1** giữ khối chiến dịch dạng thẻ dọc như cũ, nhưng **không có khối Giới thiệu**.
- **Phương án 2** có khối Giới thiệu, nhưng thứ tự là banner → giới thiệu → số liệu (HDBank đang là banner → số liệu → giới thiệu), và khối chiến dịch đổi bố cục theo số chiến dịch đang chạy.

## 4. Trang chi tiết chiến dịch

| Tính năng | HDBank hiện tại | Trên creator-app | Trạng thái |
|---|---|---|---|
| Thông tin chương trình, thể lệ, hướng dẫn, chia sẻ, đăng bài | Có | Có | ✅ |
| Bài của tôi, thống kê cá nhân theo nền tảng | Có | Có | ✅ |
| Bảng xếp hạng, cờ ẩn cột tiền | Có | Có | ✅ |
| Nút **"Tải App HDBank"** (link onelink của HDBank) | Có ở mọi chiến dịch | **Không có** | ⚠️ thêm ô "Link tải app" theo đối tác, hoặc bỏ nút |
| Banner **cảnh báo ngân sách** (dùng 75% / 95% / 100%) | Có | **Không có** | ⚠️ đề xuất port sang, tính năng dùng chung cho mọi đối tác |
| Ẩn "TOP video" ở 3 chiến dịch tietkiemtyphu, vaynhanhguitot, checkinhdbank | Gán cứng theo slug | **Không có** | ⚠️ thêm cờ ẩn theo chiến dịch, hoặc chấp nhận hiện |
| Xác nhận **mã nhân viên** (CBNV), chiến dịch chỉ dành cho nhân viên | **Không có** | Có | ➕ lý do chính để chuyển |
| **Mã tham gia** riêng từng chiến dịch | Không có | Có | ➕ |
| Phân CBNV theo **phòng ban** | Không có | Không có | Cả hai chưa có, tách làm tháng 1 |

## 5. Tài khoản, hợp đồng, thanh toán

| Màn | HDBank hiện tại | Trên creator-app | Trạng thái |
|---|---|---|---|
| Trang cá nhân, tài khoản | Có | Có | ✅ |
| Liên kết Google, Facebook, TikTok, Threads, ACCESSTRADE | Có | Có, thêm nút gỡ liên kết | ✅ |
| Thông tin thanh toán, mã số thuế, khai báo thuế, định danh | Có | Có | ✅ |
| Hợp đồng điện tử (eKYC, ký OTP) | Có | Phân hệ Hợp đồng (mặc định bật) | ⚙️ giữ bật |
| Thông báo | Có | Có | ✅ |
| Đăng nhập Google / Facebook / TikTok | Có | Có, cùng bộ khoá ứng dụng với HDBank | ✅ |

Thư mục `pages/contract` trong code HDBank là màn hợp đồng cũ, **không còn đường dẫn nào trỏ tới**. Không cần chuyển.

## 6. Tên miền, hạ tầng, dữ liệu

| Hạng mục | Việc cần làm | Ghi chú |
|---|---|---|
| Tên miền creator.hdbank.com.vn | Khai trong danh sách tên miền của đối tác HDBank trên Admin, trỏ tên miền sang máy chủ creator-app | Cần hỏi: có cần phía HDBank trỏ lại DNS không, nếu có thì tính thời gian chờ HDBank vào timeline |
| **WAF (yêu cầu NHNN)** | Áp lại bộ luật WAF đang nghiệm thu cho trang HDBank sang máy chủ creator-app, rồi **test lại payload** | Đợt nghiệm thu 10/12 còn hở cmd-injection và Log4Shell. Đổi máy chủ thì phải test lại từ đầu |
| Đăng nhập ACCESSTRADE (SSO) | Giữ link quay về `https://creator.hdbank.com.vn/lien-ket-tai-khoan` | Không đổi tên miền nên không phải đăng ký lại, chỉ cần kiểm lại |
| Dữ liệu người dùng | **Không phải chuyển** | Dùng chung backend: tài khoản, bài nộp, ví, hợp đồng, lịch sử thưởng giữ nguyên |
| Nhân sự quản trị, chiến dịch | Không đổi | Đã có sẵn trong Admin |
| Mã nhân viên | Bật phân hệ, import danh sách mã CBNV HDBank | Cần HDBank gửi file mã |

---

## Tổng hợp cho AT chốt

**Không cần code, chỉ cấu hình (⚙️):** logo, màu, font, SEO, GTM, hotline, email, địa chỉ, mạng xã hội, bài pháp lý, chân trang, banner, số liệu, tiêu đề khối, hợp đồng.

**Thiếu trên creator-app, cần AT chọn bỏ hay làm (⚠️):**

| # | Điểm lệch | Đề xuất |
|---|---|---|
| 1 | Nút "Tải App HDBank" | Thêm ô "Link tải app" cho đối tác, để trống thì ẩn nút |
| 2 | Banner cảnh báo ngân sách | Port sang creator-app, dùng chung |
| 3 | Ẩn TOP video theo chiến dịch | Thêm cờ trên chiến dịch, hoặc chấp nhận hiện |
| 4 | Firebase Analytics vẫn chạy | Hỏi HDBank. Nếu chỉ cho dùng GTM của HDBank thì thêm cờ tắt theo đối tác |
| 5 | Menu "HDBank Challenge" thành "Thử thách" | Chấp nhận, hoặc cho đổi tên mục menu |
| 6 | Khối Giới thiệu: mất chữ đậm, khác thứ tự, chỉ có ở Phương án 2 | Chấp nhận, chọn Phương án 2 |

**Cần xác nhận thêm:** DNS phía HDBank, WAF áp lại và test lại trên máy chủ mới.
