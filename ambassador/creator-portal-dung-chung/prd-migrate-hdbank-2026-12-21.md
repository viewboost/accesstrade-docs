# PRD: Chuyển HDBank Creator sang Creator Portal dùng chung (`creator-app`)

| Mục | Nội dung |
| --- | --- |
| Dự án | Ambassador – creator portal |
| ADV | HDBank (`creator.hdbank.com.vn`, slug `hdbank`) |
| Ngày | 21/12/2026 |
| Phiên bản | 1.5 |
| Trạng thái | Nháp, chờ review |
| Code đối chiếu | `origin/release` của AT-Core/ambassador, commit `b1306521b` (10/12/2026) |
| Tài liệu liên quan | [Phương án 2: giữ frontend riêng](prd-hdbank-giu-frontend-rieng-2026-12-21.md), [So sánh hai phương án](so-sanh-phuong-an-hdbank-2026-12-21.md), [PRD migrate 01 ADV mẫu](prd-migrate-01-adv-mau-2026-09-25.md), [PRD mã nhân viên](../employee-code/prd-employee-code-2026-08-06.md), [PRD creator-app](../partner-app-config/prd-creator-app-2026-09-09.md) |

## Tóm tắt

Trang HDBank Creator hiện chạy trên một bản frontend riêng (thư mục `hdbank/`), tách ra từ tháng 5/2025 và viết cứng cho HDBank. Các ADV mới đi theo hướng khác: một **portal dùng chung (`creator-app`)**, mỗi ADV chỉ khác nhau ở phần cấu hình nhập trên admin.

Đợt này đưa HDBank sang portal dùng chung.

Về giao diện: phần cấu hình được (logo, màu thương hiệu, nội dung, chân trang, trang Liên hệ, trang Q&A) giữ như bản hiện tại; phần không cấu hình được theo **chuẩn chung của portal**, không làm riêng cho HDBank (mục 5.5, 5.6, ảnh ở Phụ lục A). Phương án này áp dụng khi HDBank chấp nhận các điểm đó.

| Mục | Nội dung |
| --- | --- |
| Lý do chính | HDBank cần chức năng **mã nhân viên**. Chức năng này đã có trên portal dùng chung, bản riêng của HDBank chưa có. Làm thêm vào bản riêng là làm hai lần một việc |
| Lý do kèm theo | Bản riêng của HDBank còn 4 lỗi đã được sửa trên portal dùng chung, trong đó có một lỗi bảo mật (mục 1.2). Bản riêng còn chạy trên Node 14, phiên bản đã hết hỗ trợ |
| Muốn đạt | `creator.hdbank.com.vn` chạy trên portal dùng chung, giữ nguyên dữ liệu, link cũ, đăng nhập; có thêm mã nhân viên |
| Cần chuẩn bị | Nhập bộ thông tin cấu hình của HDBank (mục 4) |
| Phải làm thêm | 4 việc mà portal dùng chung chưa có (5.1–5.4), trong đó 2 việc lớn: banner cảnh báo ngân sách và nút "Tải App HDBank" |
| Giao diện | Đã dựng thử HDBank trên portal (môi trường dev) bằng đúng bộ cấu hình ở mục 4 và chụp so với trang thật. **Chỉ bằng cấu hình thì chưa ra được trang giống bản hiện tại**: cùng logo, màu, nội dung, nhưng khác bố cục banner, thứ tự các khối, màu tiêu đề, kiểu nút, khung chiến dịch… 18 điểm ở 5.5, ảnh ở Phụ lục A. Các điểm này giữ theo chuẩn chung, cần HDBank chấp nhận trước khi chuyển |
| Creator sẽ thấy khác | Giao diện theo chuẩn chung ở các điểm trong 5.5; trang cá nhân kiểu mới, hiện tiền tạm tính (5.6); bước khai mã nhân viên; đăng TikTok bắt buộc hashtag cá nhân (mục 6) |

## 1. Hiện trạng

### 1.1 Hai bản frontend

| | Bản riêng HDBank (`hdbank/`) | Portal dùng chung (`creator-app/`) |
| --- | --- | --- |
| Nguồn gốc | Tách riêng từ 05/2025, sửa lần cuối 26/11/2026 (đổi địa chỉ) | Tạo ngày 18/09/2026 từ bản FE Credit, dùng chung cho nhiều ADV |
| Nền tảng | umi 3, React 16, Node 14.17.3 | umi 4, React 18, Node 22 |
| Nhận biết đang là ADV nào | Viết cứng lúc build: `COMMON_PARTNER = 'hdbank'` | Theo domain người dùng truy cập (`GET /partners/by-domain`, `GET /partners/app-config`) |
| Dạng link | `/hdbank/<slug chiến dịch>/...` | `/<slug chiến dịch>/...`. Link cũ `/hdbank/...` được tự chuyển sang dạng mới (`legacy-url.js`) |
| Logo, màu, footer, liên hệ, SEO, GTM | Viết cứng trong code | Đọc từ cấu hình ADV, sửa trên admin không cần build lại |
| Kiểm thử tự động | Gần như không có | jest, playwright, kiểm tra không còn chữ của ADV nào viết cứng trong code (`gate:brand`) |

### 1.2 Bốn lỗi bản riêng HDBank đang có, portal dùng chung đã sửa

Cả bốn lỗi đều nằm ở **frontend** (phần trang web creator dùng). Backend không có các điều kiện này. Chuyển sang portal dùng chung thì HDBank có ngay bản sửa; nếu chưa chuyển, có thể vá riêng trên bản HDBank mà không cần đụng backend.

**Lỗi 1 — Link đăng nhập TikTok có thể bị lợi dụng để dẫn người dùng sang trang lạ (lỗi bảo mật)**

- *Chuyện gì xảy ra:* khi creator đăng nhập bằng TikTok, TikTok trả người dùng về một trang trung gian của hệ thống, rồi trang này chuyển tiếp người dùng về đúng trang của ADV. Địa chỉ đích được lấy từ chính đường link (tham số `state`), và bản HDBank chuyển tiếp **mà không kiểm tra** địa chỉ đó có phải của mình không (`hdbank/src/pages/login-tiktok/index.tsx`, dòng 14).
- *Hậu quả:* ai cũng tạo được một đường link bắt đầu bằng `https://creator.hdbank.com.vn/...` nhưng bấm vào lại bị đưa sang một trang giả mạo. Vì link mang tên miền HDBank nên người dùng và bộ lọc email dễ tin, dùng để lừa đảo lấy thông tin. Trong một số cách dựng, mã đăng nhập TikTok của người dùng cũng bị chuyển theo sang trang lạ.
- *Vì sao quan trọng:* đây là loại lỗi thường bị nêu khi rà soát bảo mật cho tên miền ngân hàng theo quy định của NHNN.
- *Portal dùng chung đã sửa:* chỉ chuyển tiếp về tên miền nằm trong danh sách ADV của hệ thống, tên miền lạ thì dừng (commit `a2358c8fc`).

**Lỗi 2 — Creator bị kẹt ở bước Mã số thuế khi làm hợp đồng điện tử**

- *Chuyện gì xảy ra:* ở bước Mã số thuế của luồng eKYC, bản HDBank bắt **mã số thuế phải trùng số CCCD** mới cho đi tiếp (`ekyc/model.ts:260`, `ekyc/index.tsx:271`, `step-tax-code-ekyc.tsx:32`).
- *Ai bị ảnh hưởng:* người có mã số thuế cá nhân 10 số được cấp **trước 01/07/2025**. Mã của họ hợp lệ và đã xác thực, nhưng không trùng CCCD nên không qua được bước này, không ký được hợp đồng, không rút được tiền.
- *Portal dùng chung đã sửa:* chỉ cần mã số thuế đã được xác thực, không bắt trùng CCCD (commit `324085a62`).

**Lỗi 3 — Hợp đồng điện tử gửi tới email không phải email creator đang dùng**

- *Chuyện gì xảy ra:* form hợp đồng của bản HDBank tự điền email lấy từ tài khoản **AccessTrade** liên kết (`user.accesstrade.email`), không phải email của tài khoản creator đang đăng nhập; ô email lại bị khoá, creator không sửa được.
- *Hậu quả:* với creator có hai email khác nhau, hợp đồng và hướng dẫn ký được gửi tới hộp thư họ không theo dõi; creator báo "không nhận được email ký hợp đồng".
- *Portal dùng chung đã sửa:* lấy email của tài khoản đang đăng nhập (`user.info.email`) và cho sửa (cùng bản sửa của VPBank, commit `34434013d`).

**Lỗi 4 — Nút "Bút ký hợp đồng" không mở được trên iPhone**

- *Chuyện gì xảy ra:* bấm nút ký, trang gọi hệ thống lấy link ký rồi mới mở tab mới (`window.open`). Safari trên iPhone coi đó là cửa sổ bật lên tự động và chặn; trên màn hình biểu tượng chờ cứ quay, không báo lỗi.
- *Ai bị ảnh hưởng:* creator ký hợp đồng bằng iPhone, iPad.
- *Portal dùng chung đã sửa:* trên Safari iOS mở link ký ngay trong tab hiện tại, luôn tắt biểu tượng chờ, báo rõ khi link chưa sẵn sàng (commit `c19abc6ae`). Bản sửa này lúc đầu có áp cho HDBank, sau đó bị bỏ ra (commit `4687791ad`, "chỉ sửa nút Bút cho frontend, fecredit, creator-app"), nên bản HDBank trên `release` vẫn còn lỗi.

Ngoài ra bản HDBank còn thiếu vài sửa nhỏ: lỗi gọi API lặp khi không tìm thấy đối tác (`3fa085445`), gỡ liên kết tài khoản Threads, ô chọn ngân hàng có tìm kiếm.

## 2. Mục tiêu và đo thành công

| Chỉ số | Mục tiêu |
| --- | --- |
| Số liệu của creator HDBank (view, tiền, đối soát, bảng xếp hạng) | Khớp 100% giữa bản cũ và bản mới trên cùng tài khoản |
| Link cũ (`/hdbank/...`, mã QR, link đã chia sẻ) | Vào đúng trang |
| Đăng nhập (Google, AccessTrade SSO, TikTok) | Chạy như cũ |
| Trang HDBank trên portal | Đủ mọi thông tin ở mục 4, không còn chữ hay hình của ADV khác |
| Giao diện | Phần cấu hình được hiển thị đúng như bản hiện tại; các điểm khác ở 5.5, 5.6 đã được HDBank chấp nhận |
| Mã nhân viên | Bật được cho HDBank; chiến dịch dành cho nhân viên chặn đúng người |
| Gián đoạn khi chuyển | ≤ 15 phút; quay lại bản cũ ≤ 30 phút |

## 3. Phạm vi

**Trong phạm vi**
- Nhập cấu hình HDBank trên portal (mục 4).
- Làm 4 việc còn thiếu trên portal (5.1–5.4).
- Gửi HDBank danh sách điểm giao diện khác (5.5, 5.6) và ảnh so sánh (Phụ lục A) để chấp nhận.
- Bật mã nhân viên cho HDBank (mục 7).
- Trỏ `creator.hdbank.com.vn` sang portal; đối chiếu bản cũ và bản mới; quay lại được khi lỗi (mục 9).

**Ngoài phạm vi**
- Chức năng affiliate cho HDBank: tắt.
- Code không còn dùng của bản HDBank, không mang sang: trang `pages/contract` (đường dẫn `/hop-dong-dien-tu` thực tế mở trang eKYC), màn quản lý thẻ ngân hàng `user-cards`/`manage-bank-card`, một số hook không ai gọi; các thư viện khai báo nhưng không dùng (`@adjustcom/adjust-web-sdk`, `zmp-sdk`, `@typeform/embed-react`, `socket.io-client`, `qrcode.react`, `helmet`).
- Gắn WAF: làm theo kế hoạch riêng với HDBank, ở đây chỉ phối hợp thời điểm.
- Làm riêng cho HDBank các điểm giao diện không cấu hình được (5.5) và trang cá nhân kiểu cũ (5.6).

## 4. Thông tin cần cấu hình để có trang HDBank đúng

Trên portal dùng chung, trang HDBank đúng hay sai phụ thuộc hoàn toàn vào bộ cấu hình dưới đây. Cột "Giá trị" lấy từ bản HDBank đang chạy, nhập lại y nguyên. Cột "Nhập ở đâu" ghi theo đường đi trên trang admin: **menu → tab hoặc nhóm → tên ô**.

Các màn admin dùng tới:

| Menu admin | Dùng để | Ai được sửa |
| --- | --- | --- |
| **Đối tác** | Tên, slug, tên miền, bảng xếp hạng, mã nhân viên của ADV | Chỉ tài khoản root |
| **Cấu hình ứng dụng** (chọn ADV HDBank) | Nội dung, hình ảnh, SEO, giao diện, bố cục trang chủ, bật/tắt tính năng. Có 6 tab: Nội dung, Hình ảnh, SEO, Giao diện, Bố cục, Tính năng; tab Lịch sử để quay lại bản cũ | Người có quyền cấu hình ADV |
| **Bài viết** | Tạo, sửa các bài Q&A, điều khoản, chính sách | Người có quyền bài viết |
| **Sự kiện** | Đánh dấu chiến dịch chỉ dành cho nhân viên | Người có quyền sự kiện |
| **Mã nhân viên** | Nhập danh sách mã nhân viên | Người có quyền mã nhân viên |

Mọi thay đổi ở **Cấu hình ứng dụng** áp ngay lên trang đang chạy, không phải build lại.

### 4.1 Định danh và tên miền

| Thông tin | Giá trị | Nhập ở đâu | Ghi chú |
| --- | --- | --- | --- |
| Tên ADV | HDBank Creator | Đối tác → sửa HDBank → ô **Tên** | Hiện ở tiêu đề tab, popup đăng nhập ("Đăng nhập để tham gia …"), mục "Về …" |
| Slug | `hdbank` | Đối tác → sửa HDBank → ô **Slug** | **Giữ nguyên.** Đổi slug là link cũ hỏng |
| Tên miền | `creator.hdbank.com.vn` | Đối tác → sửa HDBank → ô **Allow domains** | Chỉ tên miền: không `https://`, không `/` ở cuối. Thiếu ô này thì trang không nhận ra HDBank và đăng nhập TikTok bị chặn chuyển về |
| Website chính thức | `https://hdbank.com.vn` | Cấu hình ứng dụng → tab **Nội dung** → ô **Website chính thức** | Portal dùng cho mục menu "Về HDBank"; bản cũ không có mục này (5.5, điểm G7) |

### 4.2 Hình ảnh và giao diện

> **Lưu ý về file ảnh:** ô tải ảnh trên admin **không nhận `.webp`**, trong khi phần lớn ảnh của bản HDBank là `.webp`. Đổi sang PNG (ảnh có nền trong suốt) hoặc JPEG (ảnh chụp, banner) trước khi tải lên.
>
> **Bộ ảnh đã chuẩn bị sẵn** (đã đổi định dạng, đã cắt, đúng bộ đã tải lên dev): thư mục [`assets/hdbank-config/`](assets/hdbank-config/). Logo, favicon, ảnh chia sẻ link, banner máy tính và điện thoại, nền thẻ số liệu (đã cắt viền), 3 biểu tượng thẻ số liệu, nền chân trang. Mọi thông tin khác ở mục 4 cũng đã đủ; không phải xin thêm gì từ HDBank.

| Thông tin | Giá trị (file trong bản HDBank) | Nhập ở đâu |
| --- | --- | --- |
| Logo | `hdbank/src/assets/images/new/logo.webp`, đổi sang PNG | Cấu hình ứng dụng → tab **Hình ảnh** → ô **Logo** |
| Logo trên điện thoại | Cùng file logo | tab **Hình ảnh** → ô **Logo (điện thoại)** |
| Logo ở chân trang | Cùng file logo | tab **Hình ảnh** → ô **Logo ở chân trang** |
| Favicon | `hdbank/public/favicon.ico` | tab **Hình ảnh** → ô **Favicon** (nên PNG vuông 256×256) |
| Ảnh khi chia sẻ link | `hdbank/src/assets/images/new/seo_image.webp`, đổi sang PNG | tab **SEO** → nhóm "Thẻ hiển thị khi chia sẻ link" → ô **Ảnh chia sẻ link (OG)** |
| Banner trang chủ | Banner đang chạy (ảnh máy tính và ảnh điện thoại) | Menu **Tin tức** → tạo tin loại "Home banner", chọn đối tác HDBank, đặt thời gian hiển thị |
| Màu chính | `#FAA61A` (cam) | tab **Giao diện** → **Màu chính** |
| Chữ trên màu chính | `#101828` (gần đen) | tab **Giao diện** → **Chữ trên màu chính** |
| Nền trang | `#F9FAFB` | tab **Giao diện** → **Tuỳ chỉnh nâng cao** → **Nền trang** |
| Dải màu nút | 135°, `#F7A600` → `#FFDD00` (nút vàng của HDBank) | tab **Giao diện** → **Tuỳ chỉnh nâng cao** → **Dải màu nút**. Xem lưu ý dưới bảng |
| Dải màu chính | **Để trống** | tab **Giao diện** → **Tuỳ chỉnh nâng cao** → **Dải màu chính**. Xem lưu ý dưới bảng |
| Font | Be Vietnam Pro | tab **Giao diện** → phần font → **Chọn font từ Google Fonts** → Be Vietnam Pro. Đây cũng là font mặc định của portal |
| Bố cục trang chủ | Phương án 2 (banner, đoạn giới thiệu, 3 thẻ số liệu, khối chiến dịch) | tab **Bố cục** → khối "① Đầu trang" → **Phương án 2 — Template mới** |
| Đoạn giới thiệu | Tiêu đề "GIỚI THIỆU VỀ HDBANK CREATOR" và đoạn văn đang hiện trên trang chủ | tab **Bố cục** → "Phương án 2 · Khối giới thiệu" → bật, nhập **Tiêu đề**, **Mô tả** |
| Nền thẻ số liệu | `hdbank/src/assets/images/new/statistic-bg.png`, **phải cắt bỏ phần viền trong suốt quanh ảnh** (nếu không thẻ trông nhỏ và lệch) | tab **Bố cục** → **Nền · Thẻ số liệu** → **Ảnh nền**; **Chữ trên thẻ số liệu** `#FFFFFF`; **Viền thẻ** `#FFFFFF` |
| Biểu tượng trên thẻ số liệu | Ba biểu tượng của bản HDBank (`ic_statistic_view/post/money.svg`) đặt trên vòng tròn trắng, xuất PNG nền trong suốt | tab **Bố cục** → **Icon Nội dung sáng tạo**, **Icon Lượt xem**, **Icon Tiền thưởng** |
| Khối chiến dịch | Tiêu đề "HDBANK CREATOR CHALLENGE"; nền dải đỏ sang vàng 180°: `#DA2128` tới 63%, `#F9A51A` 92%, `#FFC10E` 97% | tab **Bố cục** → khối "② Chiến dịch" → **Tiêu đề khối**, nền Section 2 |
| Ảnh nền chân trang | `hdbank/src/assets/images/new/footer_v2.png` (dải trang trí góc trái) | tab **Bố cục** → khối "④ Chân trang" → **Ảnh nền chân trang** |

> **Lưu ý về màu:** portal dùng **một màu chính** cho cả tiêu đề, menu đang chọn, nút và số nổi bật. Bản HDBank dùng hai màu: **đỏ `#DA2128`** cho tiêu đề khối ("Giới thiệu", "Mốc nhận thưởng") và **vàng/cam** cho nút. Đặt màu chính là đỏ thì nút cũng đỏ; khai "Dải màu chính" màu đỏ thì nút "Tham gia ngay" ở đầu trang cũng chuyển đỏ. Vì vậy cấu hình trên chọn cam cho tất cả, tiêu đề khối sẽ là cam thay vì đỏ. Đây là một trong các điểm theo chuẩn chung (5.5, điểm G4).

### 4.3 Nội dung

| Thông tin | Giá trị | Nhập ở đâu |
| --- | --- | --- |
| Tiêu đề trang (SEO) | HDBank Creator | Cấu hình ứng dụng → tab **SEO** → ô **Tiêu đề trang** |
| Mô tả (SEO, khi chia sẻ link) | "HDBank Creator - Sáng tạo video nhận thưởng mỗi ngày cùng HDBank." | tab **SEO** → ô **Mô tả** |
| Bài Câu hỏi thường gặp | `682549b7dc42a03562653188` | tab **Nội dung** → ô **Bài viết: Câu hỏi thường gặp** |
| Bài mở từ link "Điều khoản sử dụng" ở chân trang | `68254a8ddc42a0356265318a` | tab **Nội dung** → ô **Bài viết: Điều khoản** |
| Bài mở từ link "Chính sách bảo mật" ở chân trang | `68254accdc42a0356265318c` | tab **Nội dung** → ô **Bài viết: Điều kiện** |
| Tên pháp nhân | Ngân hàng Thương mại Cổ phần Phát triển Thành phố Hồ Chí Minh (đúng như trang Liên hệ trên prod) | tab **Nội dung** → ô **Tên pháp nhân** |
| Địa chỉ | Số 02 Tôn Đức Thắng, phường Sài Gòn, TP. Hồ Chí Minh | tab **Nội dung** → ô **Địa chỉ**. Portal tự tạo link Google Maps từ địa chỉ |
| Hotline | 1900 6060 | tab **Nội dung** → ô **Hotline**. **Lưu ý:** trang Liên hệ trên prod ghi "1900 6060 (24/7)", nhưng ô này chỉ nhận 8–15 chữ số cùng dấu cách, chấm, gạch, ngoặc và dấu + ở đầu, nên không lưu được chữ "(24/7)". Đã chấp nhận hiển thị "1900 6060" |
| Email | info@hdbank.com.vn | tab **Nội dung** → ô **Email liên hệ** |
| Mạng xã hội | Lấy đúng link đang có ở chân trang bản HDBank: Zalo `https://zalo.me/1148028551726591727`, Facebook `https://www.facebook.com/hdbankfanpage/`, TikTok `https://www.tiktok.com/@hdbankofficial`, YouTube `https://www.youtube.com/c/HDBankOfficial` | tab **Nội dung** → các ô **Zalo**, **Fanpage Facebook**, **Kênh TikTok**, **Kênh YouTube** |
| Giờ làm việc | Sáng 7h30–11h30, chiều 13h00–17h00, thứ 2 đến thứ 6 | **Chưa có ô nhập**, xem 5.3 |
| Kiểu chân trang | Đầy đủ: logo, địa chỉ, hotline, email, điều khoản, chính sách, bản quyền | tab **Bố cục** → khối "④ Chân trang" → ô **Phương án chân trang** → chọn bản đầy đủ |

> **Lưu ý về hai bài điều khoản:** trong code bản HDBank, link "Điều khoản sử dụng" đang mở bài có mã lưu ở biến `conditionId`, còn "Chính sách bảo mật" mở bài ở biến `termId`, tức tên biến ngược với nội dung. Portal thì gắn ô "Bài viết: Điều khoản" với link "Điều khoản sử dụng" và ô "Bài viết: Điều kiện" với link "Chính sách bảo mật". Nhập theo bảng trên (đã đảo lại) thì hai link mở đúng bài như trang HDBank hiện nay. Mở hai bài trong menu **Bài viết** kiểm lại nội dung trước khi nhập.
>
> **Mã bài theo môi trường:** ba mã bài ở bảng trên là bài trên môi trường chính thức. Môi trường nghiệm thu và dev có cơ sở dữ liệu riêng, phải tạo lại ba bài (menu **Bài viết**, chọn đối tác HDBank, chép nguyên nội dung) và nhập mã bài mới. Bài Q&A phải là bài được gắn vào ô "Câu hỏi thường gặp" thì portal mới hiện dạng hỏi–đáp bấm mở từng câu như bản cũ.

### 4.4 Đo lường

| Thông tin | Giá trị | Nhập ở đâu |
| --- | --- | --- |
| Google Tag Manager | `GTM-N7MRRDSR` (đang gắn trong `hdbank/src/pages/document.ejs`) | Cấu hình ứng dụng → tab **SEO** → nhóm "Đo lường" → ô **Mã Google Tag Manager**. Portal tự chèn đoạn script đầu trang và phần dự phòng `<noscript>`. **Chỉ nhập ở môi trường chính thức**; nhập ở dev hoặc nghiệm thu sẽ đổ lượt truy cập thử vào số liệu thật của HDBank |

### 4.5 Bật/tắt chức năng

| Chức năng | Cài đặt cho HDBank | Nhập ở đâu |
| --- | --- | --- |
| Hiện bảng xếp hạng | Giữ như hiện tại | Đối tác → sửa HDBank → nhóm "Cấu hình bảng xếp hạng" → **Hiển thị bảng xếp hạng** |
| Hiện số tiền trên bảng xếp hạng | Giữ như hiện tại | cùng nhóm → **Hiển thị số tiền trên bảng xếp hạng** |
| Hợp đồng điện tử (eKYC) | Bật | Cấu hình ứng dụng → tab **Tính năng** → **Hợp đồng điện tử** |
| Trang Liên hệ | Bật | tab **Tính năng** → **Trang Liên hệ** |
| Affiliate | Tắt | tab **Tính năng** → **Affiliate** |
| Hỏi mã nhân viên khi đăng nhập | Bật | Đối tác → sửa HDBank → nhóm "Cấu hình nhân viên" → **Xác nhận nhân viên khi đăng nhập**. Chi tiết mục 7 |
| Chỉ chấp nhận mã nhân viên đã cấp | Theo N2 (mục 11) | cùng nhóm → **Chỉ chấp nhận mã đã cấp** |
| Chiến dịch chỉ dành cho nhân viên | Theo N3 (mục 11) | Sự kiện → sửa chiến dịch → nhóm "Cấu hình nhân viên" → **Chỉ dành cho nhân viên** |
| Banner cảnh báo ngân sách | Bật | **Chưa có công tắc**, làm ở 5.1 |
| Nút "Tải App HDBank" | Bật, link `https://hdbank.onelink.me/wxE4/mbpwqslo` | **Chưa có ô nhập**, làm ở 5.2 |

Các mục bảng xếp hạng và mã nhân viên ở trên cũng hiện trong Cấu hình ứng dụng → tab **Tính năng**, nhưng được **lưu riêng** bằng nút lưu của từng nhóm, không đi theo nút "Lưu nháp / Xuất bản" của các tab còn lại.

### 4.6 Đăng nhập (kỹ thuật kiểm, không phải nhập trên admin)

| Thông tin | Cần làm |
| --- | --- |
| TikTok | Cả hai bản cùng gửi TikTok về trang trung gian `ambassador.koc.com.vn/dang-nhap-tiktok`, rồi chuyển về tên miền ADV. Portal chỉ chuyển về tên miền có trong ô Allow domains (4.1). Kiểm thêm `https://creator.hdbank.com.vn/lien-ket-tai-khoan` đã được đăng ký cho chức năng liên kết TikTok |
| Google, Firebase | Portal bản chính thức dùng cùng mã ứng dụng Google và dự án Firebase (`acreator-135b9`) với bản HDBank. Kiểm tên miền HDBank có trong danh sách được phép |
| AccessTrade SSO | Kiểm link quay về `https://creator.hdbank.com.vn/lien-ket-tai-khoan` |

### 4.7 Chiến dịch (kiểm, không phải nhập lại)

Portal và bản HDBank dùng **chung một backend và cơ sở dữ liệu**, nên khi chuyển trên môi trường chính thức, 6 chiến dịch HDBank đang chạy, nhiệm vụ, mốc thưởng, bài đăng, bảng xếp hạng giữ nguyên, không phải tạo lại. Phần dưới là những gì cần **kiểm** vì portal hiển thị khác bản cũ:

| Thông tin của chiến dịch | Bản HDBank | Portal | Cần làm |
| --- | --- | --- | --- |
| Mô tả chiến dịch (Sự kiện → sửa → ô **Mô tả**) | Không hiện ra trang | **Hiện** ngay dưới "Chi tiết chương trình" | Rà mô tả của 6 chiến dịch trước khi chuyển; mô tả chưa hoàn chỉnh sẽ hiện ra cho creator |
| Thể lệ, Hướng dẫn (Sự kiện → sửa → ô **Chính sách**, **Hướng dẫn**) | Hai link "Thể lệ, chính sách", "Hướng dẫn, quy định" | Hai link "Thể lệ chương trình", "Hướng dẫn tham gia" (cùng bài, khác chữ) | Không phải làm, chỉ khác chữ |
| Ảnh chiến dịch | Ảnh **vuông** (ô **Icon**) ở khung bên phải trang chi tiết | Ảnh **dọc** (ô **Cover → Tiêu chuẩn**), có 3 ô số liệu của chiến dịch đè lên phần dưới ảnh | Kiểm 6 chiến dịch đều có ảnh Cover dọc, phần dưới ảnh không có chữ quan trọng bị che |
| Mốc nhận thưởng (Sự kiện → chi tiết → tab **Nhiệm vụ**, loại "Theo mốc lượt xem") | Hiện | Hiện, khác cách trình bày (5.5, điểm G13) | Không phải làm |
| Thưởng theo lượt xem (tab **Nhiệm vụ**, loại "Theo thông số") | | | Bắt buộc phải có trước khi bật chiến dịch; chiến dịch đang chạy đã có |

> Khi dựng thử ở môi trường dev hoặc nghiệm thu (không có dữ liệu thật), tạo chiến dịch theo thứ tự: tạo sự kiện → tab **Nhiệm vụ** tạo nhiệm vụ "Theo thông số" (tiền mỗi lượt xem) và bật → các mốc "Theo mốc lượt xem" → mới bật được sự kiện. Thiếu nhiệm vụ "Theo thông số" thì hệ thống từ chối bật sự kiện với thông báo "Chưa cấu hình nhiệm vụ thưởng theo thông số…", nhưng nút trên admin không hiện thông báo này, chỉ đứng yên.

**Tiêu chí chấp nhận cho mục 4:** mở trang HDBank trên môi trường nghiệm thu, mọi thông tin ở các bảng trên hiển thị đúng; hai link điều khoản ở chân trang mở đúng bài; không còn chữ, logo hay màu của ADV khác; không giá trị nào của HDBank phải viết cứng vào code portal.

## 5. Phần còn thiếu: phải làm thêm trên portal dùng chung

Bốn việc 5.1–5.4 dưới đây bản HDBank đang có mà portal chưa có, phải làm trước khi chuyển. Tất cả làm dưới dạng **tuỳ chọn theo ADV**: HDBank bật, ADV khác mặc định tắt, không viết cứng gì của HDBank vào code. Mục 5.5, 5.6 liệt kê phần giao diện giữ theo chuẩn chung, không làm.

| # | Việc | Mức độ | Backend |
| --- | --- | --- | --- |
| 5.1 | Banner cảnh báo ngân sách | Lớn | Đã có dữ liệu, không phải sửa |
| 5.2 | Nút "Tải App HDBank" | Lớn | Thêm trường cấu hình |
| 5.3 | Giờ làm việc trên trang Liên hệ | Nhỏ | Thêm trường cấu hình |
| 5.4 | Sửa chữ "Phát Đạt creator" viết cứng | Nhỏ | Không |
| 5.5 | Giao diện không cấu hình được (18 điểm) | Không làm, theo chuẩn chung | |
| 5.6 | Trang cá nhân và hình mốc thưởng | Không làm, theo chuẩn chung | |

### 5.1 Banner cảnh báo ngân sách

**Bản HDBank đang có:** trên trang chiến dịch, ngay dưới phần giới thiệu, hiện một dải cảnh báo khi ngân sách thưởng của chiến dịch sắp hết hoặc đã hết. Mục đích là để creator biết lượt xem từ lúc này có còn được tính thưởng hay không, tránh khiếu nại sau đối soát.

| % ngân sách đã dùng | Màu | Nội dung hiển thị |
| --- | --- | --- |
| Dưới 75% | Không hiện | |
| 75% đến dưới 95% | Cam | "X% ngân sách thưởng chiến dịch **[tên chiến dịch]** đã được sử dụng. Lượt xem phát sinh lúc này vẫn được tính thưởng. Khi ngân sách chạm 100%, lượt xem mới sẽ không còn sinh thưởng." |
| 95% đến dưới 100% | Đỏ | "… Ngân sách sắp cạn. Lượt xem phát sinh thêm có thể không được tính thưởng. Phần thưởng đã ghi nhận trước đó vẫn được chi trả ở kỳ đối soát gần nhất." |
| Từ 100% | Đỏ | "… Chiến dịch đã dùng hết ngân sách thưởng. Lượt xem phát sinh từ giờ sẽ không được tính thưởng. Phần thưởng đã ghi nhận trước đó vẫn được chi trả ở kỳ đối soát gần nhất." |

Trang chỉ nhận **phần trăm** ngân sách đã dùng, không nhận số tiền, nên creator không biết ngân sách tuyệt đối của chiến dịch.

**Portal dùng chung:** chưa có. Banner này có trong bản `frontend/` và 13 bản riêng, nhưng bản FE Credit (gốc của portal) không có, nên portal không mang theo.

**Cần làm:**
- Đưa banner vào trang chiến dịch của portal, giữ nguyên ngưỡng 75 / 95 / 100% và câu chữ ở bảng trên (code có sẵn ở `hdbank/src/pages/home/components/budget-alert/`, kèm bộ test ngưỡng).
- Thêm công tắc **Cảnh báo ngân sách** vào Cấu hình ứng dụng → tab **Tính năng**, cạnh các công tắc Hợp đồng điện tử, Affiliate, Trang Liên hệ. Mặc định tắt.
- Backend đã trả số phần trăm (`budgetUsedPercent` trong thông tin chiến dịch, `backend/pkg/public/model/response/event.go`), không phải sửa backend.

**Tiêu chí chấp nhận:** chiến dịch HDBank dùng 80%, 96%, 100% ngân sách hiện đúng 3 mức như bản cũ; dưới 75% không hiện; ADV chưa bật công tắc không thấy banner.

### 5.2 Nút "Tải App HDBank"

**Bản HDBank đang có:** trên trang chiến dịch, cạnh nút "Đăng bài ngay" và nút chia sẻ, có nút **"Tải App HDBank"** kèm biểu tượng tải xuống. Nút hiện cho cả người chưa đăng nhập và đã đăng nhập, trên cả máy tính và điện thoại. Bấm vào mở tab mới tới link tải app `https://hdbank.onelink.me/wxE4/mbpwqslo` (link này tự đưa người dùng tới App Store hoặc Google Play theo thiết bị). Từ 20/10/2026 mọi chiến dịch HDBank dùng chung một link này.

Đây là kênh HDBank dùng để kéo người xem chiến dịch về cài app ngân hàng, nên mất nút là mất một kênh chuyển đổi của HDBank.

**Portal dùng chung:** không có nút nào tương tự.

**Cần làm:**
- Thêm một nút hành động tuỳ chọn trên trang chiến dịch. Admin cấu hình ở Cấu hình ứng dụng → tab **Tính năng** → nhóm mới **Nút trên trang chiến dịch**, gồm: bật/tắt, nhãn nút ("Tải App HDBank"), link, biểu tượng.
- Vị trí và cách hiện giống bản HDBank: cạnh "Đăng bài ngay", hiện cho mọi người dùng, mở tab mới.
- Không viết cứng link HDBank trong code.

**Tiêu chí chấp nhận:** trang chiến dịch HDBank có nút đúng nhãn, đúng vị trí, bấm mở đúng link trên máy tính, iPhone, Android; ADV không cấu hình thì không có nút.

### 5.3 Giờ làm việc trên trang Liên hệ

**Bản HDBank đang có:** trang Liên hệ ghi giờ làm việc "Buổi sáng 7h30 – 11h30, buổi chiều 13h00 – 17h00, từ thứ 2 đến thứ 6 hàng tuần".

**Portal dùng chung:** trang Liên hệ có tên công ty, địa chỉ (kèm bản đồ), hotline, email, mạng xã hội; **không có** giờ làm việc.

**Cần làm:** thêm ô **Giờ làm việc** (văn bản tự do, nhiều dòng) vào Cấu hình ứng dụng → tab **Nội dung**, cạnh các ô Hotline, Email liên hệ; trang Liên hệ hiện ô này, để trống thì không hiện.

### 5.4 Sửa chữ "Phát Đạt creator" viết cứng

Hộp thoại liên kết Threads của portal (`account/management/components/threads-modal`) đang viết cứng chữ "Phát Đạt creator". Chuyển sang thì creator HDBank sẽ thấy tên ADV khác. Sửa thành tên ADV lấy từ cấu hình. Lỗi này ảnh hưởng mọi ADV trên portal, không riêng HDBank.

### 5.5 Giao diện không cấu hình được: theo chuẩn chung

**Đã làm gì:** ngày 21/12/2026 dựng HDBank trên portal ở môi trường dev (`ncb-bank.demo.accesstrade.click`), nhập toàn bộ cấu hình ở mục 4 bằng chính logo, ảnh, chữ, màu của bản HDBank, tạo một chiến dịch giống chiến dịch "Tiết kiệm tỷ phú" đang chạy. Sau đó chụp nguyên trang và đo kiểu chữ, màu, kích thước của từng vùng, so với trang thật `creator.hdbank.com.vn` ở cùng khổ màn hình (máy tính 1440 px, điện thoại 390 px). Ảnh ở **Phụ lục A**.

**Kết luận:** nội dung, logo, màu thương hiệu, chân trang, trang Liên hệ, trang Q&A đã đúng. Nhưng **nhìn tổng thể vẫn là giao diện của portal**, không phải giao diện HDBank creator đang dùng: khác bố cục banner, thứ tự các khối, màu tiêu đề, kiểu nút, khung chiến dịch. Admin không có ô nào để chỉnh những điểm này; chúng giữ theo chuẩn chung của portal. Danh sách dưới đây là những gì HDBank và creator sẽ thấy khác.

Cột "Mức ảnh hưởng": **Cao** là nhìn qua là thấy khác; **Thấp** là phải để ý mới thấy.

Các điểm khác, xếp theo trang. Cột "Ảnh" trỏ tới cặp ảnh ở Phụ lục A.

**Trang chủ**

| # | Điểm khác | Bản HDBank hiện nay | Portal | Ảnh | Mức ảnh hưởng |
| --- | --- | --- | --- | --- | --- |
| G1 | Banner | Nằm trong khung, chừa lề hai bên, bo góc, cách đầu trang một khoảng | Tràn hết bề ngang, sát đầu trang, không bo góc. **Trên điện thoại, thanh đầu trang đè lên mép trên banner**, che mất logo HDBank in trên banner | A1, A5 | Cao |
| G2 | Thứ tự các khối | Banner → 3 thẻ số liệu → giới thiệu → chiến dịch | Banner → giới thiệu → 3 thẻ số liệu → chiến dịch | A1 | Cao |
| G3 | Đoạn giới thiệu | Căn trái, dòng đầu in đậm, có dòng trống giữa các ý | Căn giữa, chữ thường, các ý dính liền (ô nhập chỉ nhận chữ thường) | A1, A5 | Cao |
| G4 | Màu tiêu đề khối | **Đỏ** ("GIỚI THIỆU VỀ HDBANK CREATOR", "Mốc nhận thưởng") | **Cam**, cùng màu nút (lý do ở lưu ý màu, mục 4.2) | A1, A2 | Cao |
| G5 | 3 thẻ số liệu | Thứ tự Views, Video, Thưởng đã trao; số cỡ vừa | Thứ tự Nội dung sáng tạo, Lượt xem, Tiền thưởng; số to hơn; nhãn chữ khác | A1 | Thấp |
| G6 | Khối chiến dịch | Khung đỏ bo góc nằm trong lề; băng chuyền 3 thẻ, ảnh cắt vừa thẻ; bấm "Chi Tiết" mở thông tin ngay tại chỗ | Nền đỏ tràn hết bề ngang. Dev chỉ có 1 chiến dịch nên hiện 1 thẻ cỡ lớn, ảnh dọc để nguyên khổ (cao khoảng 1.400 px). Portal tự đổi cách xếp theo số chiến dịch; **chưa kiểm với 6 chiến dịch như trên prod** | A1, A5 | Cao |
| G7 | Thanh đầu trang | Menu "HDBank Challenge", Q&A, Liên hệ; mục đang mở không tô màu; nút "Đăng nhập" dải vàng, cao 48 px | Menu "Thử thách", Q&A, Liên hệ, thêm "Về HDBank"; mục đang mở tô cam đậm; nút "Tham gia ngay" vàng phẳng, cao 40 px (ô "Dải màu nút" không áp vào nút này) | A1–A4 | Cao |

**Trang chi tiết chiến dịch**

| # | Điểm khác | Bản HDBank hiện nay | Portal | Ảnh | Mức ảnh hưởng |
| --- | --- | --- | --- | --- | --- |
| G8 | Ảnh chiến dịch | Ảnh vuông bên phải | Ảnh dọc, có 3 ô số liệu chiến dịch đè lên (xem 4.7) | A2, A6 | Thấp |
| G9 | Nút | "Tham gia ngay", "Tải App HDBank", "Gửi bạn bè" | "Đăng bài ngay", "Gửi bạn bè"; **thiếu "Tải App HDBank"** (việc 5.2) | A2, A6 | Cao |
| G10 | Hashtag | Chữ cam đậm, có nút sao chép nhỏ | Chữ đen, nút "Sao chép" | A2 | Thấp |
| G11 | Mô tả chiến dịch | Không hiện | Hiện (xem 4.7) | A2 | Thấp |
| G12 | Tiêu đề và nền trang | Tiêu đề cam; nền trang hồng nhạt | Tiêu đề cam; nền xám nhạt | A2 | Thấp |
| G13 | Mốc nhận thưởng | Căn giữa; mỗi mốc có hình đồng xu riêng theo mức | Căn trái; cùng một biểu tượng cho mọi mốc | A2, A6 | Thấp |
| G14 | Bảng xếp hạng, video nổi bật | "Bảng xếp hạng"; khối "TOP HDBANK CREATOR VIDEO" | "Bảng xếp hạng TOP HDBank" kèm dòng "Xếp theo lượt xem"; khối video nổi bật có, tên "TOP HDBank Creator". Dev chưa có bài nên hai khối trống, **chưa so được nội dung** | A2, A6 | Thấp |

**Trang Liên hệ, Q&A, chân trang**

| # | Điểm khác | Bản HDBank hiện nay | Portal | Ảnh | Mức ảnh hưởng |
| --- | --- | --- | --- | --- | --- |
| G15 | Nền trang con | Liên hệ, Q&A nền dải vàng nhạt | Nền xám nhạt như trang chủ. Portal có ô "Dải màu nền trang" nhưng áp cho **mọi trang**, kể cả trang chủ | A3, A4 | Thấp |
| G16 | Trang Liên hệ | Khung hẹp giữa trang; có giờ làm việc; hotline "1900 6060 (24/7)" | Khung rộng; không có giờ làm việc (việc 5.3); hotline "1900 6060" (mục 4.3); thêm dòng biểu tượng "Cộng đồng" | A3 | Thấp |
| G17 | Trang Q&A | Hình minh hoạ "BẠN HỎI? HDBANK TRẢ LỜI" bên trái, câu hỏi bên phải | Chỉ có danh sách câu hỏi, trải hết bề ngang | A4 | Thấp |
| G18 | Chân trang | "Bản quyền © 2025"; hotline viết liền "19006060" | "Bản quyền © 2026" (portal tự lấy năm hiện tại); "1900 6060" | A1 | Thấp |

**Không làm riêng cho HDBank.** Trong danh sách, G9 (nút "Tải App HDBank") và một phần G16 (giờ làm việc) được xử lý ở 5.2, 5.3. Điểm nào HDBank không chấp nhận thì ghi nhận, ước lượng riêng và làm dạng tuỳ chọn theo ADV.

**Chưa so được, phải chụp thêm:** các trang cần đăng nhập (popup đăng nhập, trang cá nhân, đăng bài, eKYC, mã số thuế, tài khoản ngân hàng, thông báo) và khối chiến dịch khi có đủ 6 chiến dịch. Dùng một tài khoản creator thử trên cả hai bản. Điểm khác tìm thêm được ghi tiếp vào bảng trên.

**Tiêu chí chấp nhận:** HDBank chấp nhận danh sách điểm khác, sau khi đã bổ sung các trang cần đăng nhập.

### 5.6 Trang cá nhân và hình mốc thưởng: theo chuẩn chung

**Bản HDBank đang có:**
- Trang cá nhân có hai tab "Tiến trình" và "Danh sách bài đăng".
- Khối thống kê chỉ hiện **lượt xem**: "Tổng view", "Tạm tính" (view của bài đang chờ duyệt), "Được duyệt" (view của bài đã duyệt), và view được tính thưởng. Số liệu lấy từ `pointTotal`; tên gọi là "point" nhưng thực chất là tổng view theo trạng thái bài (`UserContentStatistic.GetPoint()` trả về `View`, `backend/internal/model/mg/user_event.go`).
- Mốc thưởng dùng ảnh riêng theo mức 100k / 200k / 500k / 1M.

**Portal dùng chung:** trang cá nhân kiểu mới (cột trái chọn ADV/chiến dịch, bảng theo nguồn, mốc thưởng); khối thống kê hiện **tiền tạm tính** (đã đối soát, chờ đối soát, từ `cashTotal`); mốc thưởng dùng một biểu tượng chung.

**Không làm riêng cho HDBank.** Creator HDBank dùng trang cá nhân kiểu mới của portal. Số liệu không đổi, chỉ khác cách trình bày: thấy thêm tiền tạm tính thay vì chỉ thấy lượt xem.

**Tiêu chí chấp nhận:** HDBank chấp nhận trang cá nhân kiểu mới.

## 6. Creator HDBank sẽ thấy khác

Ngoài các thay đổi dưới đây, creator không thấy gì khác so với bản hiện tại.

| Thay đổi | Bản HDBank hiện nay | Sau khi chuyển | Ghi chú |
| --- | --- | --- | --- |
| Giao diện | Bản HDBank riêng | Theo chuẩn chung ở 18 điểm trong 5.5 | Cần HDBank chấp nhận |
| Trang cá nhân | Hai tab, chỉ hiện lượt xem | Kiểu mới, hiện tiền tạm tính (5.6) | Cần HDBank chấp nhận |
| Mã nhân viên | Không có | Lần đầu đăng nhập sau khi bật, creator được hỏi có phải nhân viên HDBank không và nhập mã | HDBank yêu cầu tính năng này, mục 7 |
| Đăng bài TikTok | Không bắt hashtag cá nhân | **Bắt buộc** hashtag cá nhân, trừ video lấy từ kênh TikTok đã liên kết | Thông báo creator trước ngày áp dụng |
| Hotline trang Liên hệ | "1900 6060 (24/7)" | "1900 6060" | Đã chấp nhận (mục 4.3) |
| Các lỗi ở mục 1.2 | Có lỗi | Đã sửa | Creator chỉ thấy luồng chạy đúng hơn |

## 7. Mã nhân viên cho HDBank

Chức năng đã có sẵn trên portal (chi tiết: [PRD mã nhân viên](../employee-code/prd-employee-code-2026-08-06.md)). Creator khai mình là nhân viên HDBank và nhập mã; chiến dịch đánh dấu "chỉ dành cho nhân viên" thì chỉ người đã khai là nhân viên mới nộp bài được.

Các bước bật cho HDBank:

| # | Việc | Làm ở đâu | Ai làm |
| --- | --- | --- | --- |
| 1 | Chuẩn hoá trạng thái nhân viên của creator HDBank đang có. **Phải làm trước bước 2** | Gọi API `POST /migration/backfill-staff-status` (không có nút trên admin) | Kỹ thuật |
| 2 | Bật hỏi mã nhân viên | Đối tác → sửa HDBank → nhóm "Cấu hình nhân viên" → bật **Xác nhận nhân viên khi đăng nhập** | Tài khoản root |
| 3 | Nếu HDBank có danh sách mã: nhập danh sách | Menu **Mã nhân viên** → nút nhập file → chọn file `.xlsx` hoặc `.csv` **chỉ một cột là mã, dòng đầu là tiêu đề**. Thêm lẻ từng mã: nút **Tạo mã nhân viên** | Vận hành |
| 4 | Nếu HDBank có danh sách mã: bắt mã phải có trong danh sách | Đối tác → sửa HDBank → nhóm "Cấu hình nhân viên" → bật **Chỉ chấp nhận mã đã cấp**. Khi đó mỗi mã chỉ một tài khoản dùng được. Không bật thì creator tự khai, hệ thống chỉ chặn hai tài khoản dùng trùng một mã | Tài khoản root |
| 5 | Đánh dấu chiến dịch chỉ dành cho nhân viên | Sự kiện → sửa chiến dịch → nhóm "Cấu hình nhân viên" → bật **Chỉ dành cho nhân viên** | Vận hành |

Hành vi có sẵn của chức năng: mỗi creator khai một lần; đã khai là nhân viên thì không tự gỡ được, muốn gỡ phải nhờ admin (để tránh bật tắt quanh thời điểm xét thưởng).

**Tiêu chí chấp nhận:** creator HDBank được hỏi mã đúng một lần; người không phải nhân viên không nộp được bài ở chiến dịch `applyForStaff`; khi bật kiểm tra, mã không có trong danh sách bị từ chối.

## 8. Đối chiếu bản cũ và bản mới

Trước khi chuyển, chạy song song hai bản trên cùng một tài khoản creator thử của HDBank và so từng điểm:

| Nhóm | Điểm đối chiếu |
| --- | --- |
| Hiển thị | Trang chủ, logo, favicon, màu, font, ảnh khi chia sẻ link, footer, trang Liên hệ (mục 4); chụp lại bộ ảnh Phụ lục A và so với danh sách 5.5 |
| Chiến dịch | Danh sách, chi tiết, thể lệ, hướng dẫn, banner ngân sách, nút Tải App (mục 5) |
| Creator | Đăng nhập, liên kết mạng xã hội, nộp bài, eKYC, mã số thuế, tài khoản ngân hàng, rút tiền |
| Số liệu | View, view được tính thưởng, tiền tạm tính, lịch sử đối soát, bảng xếp hạng |
| Link cũ | `/hdbank`, `/hdbank/<slug>`, và các trang con `chi-tiet`, `bai-dang`, `the-le`, `huong-dan`, `trang-ca-nhan` |
| Đo lường | GTM ghi nhận lượt truy cập trên bản mới |

**Tiêu chí chấp nhận:** không sai khác về số liệu; không sai khác về hiển thị ngoài các điểm đã liệt kê ở mục 6.

## 9. Chuyển và quay lại

"Chuyển" là ngày `creator.hdbank.com.vn` bắt đầu mở ra portal thay cho bản riêng. Creator vẫn gõ cùng địa chỉ, không phải đăng nhập lại; dữ liệu nằm ở backend chung nên không di chuyển gì. "Quay lại" là trỏ địa chỉ về bản riêng cũ nếu có sự cố.

- Đổi đích của `creator.hdbank.com.vn` **ở phía mình** (máy chủ, nginx), không cần HDBank làm gì. Nếu bản ghi DNS do HDBank quản lý thì không đổi DNS, chỉ đổi phía máy chủ đang nhận DNS đó (xem mục 11).
- Chuyển ngoài giờ cao điểm, không vào thứ Sáu, có người trực.
- Giữ nguyên bản riêng đang chạy, sẵn sàng trỏ lại; diễn tập quay lại trên môi trường nghiệm thu trước. Quay lại ≤ 30 phút.
- Không trùng thời điểm với thay đổi phía HDBank (ví dụ gắn WAF), để nếu lỗi thì biết do bên nào.
- Theo dõi 48 giờ sau khi chuyển: lỗi trang, đăng nhập, nộp bài, ticket của creator.

## 10. Rủi ro

| Rủi ro | Ảnh hưởng | Cách giảm |
| --- | --- | --- |
| HDBank không chấp nhận một số điểm giao diện khác | Phải làm thêm, trễ ngày chuyển | Gửi danh sách 5.5, 5.6 và Phụ lục A sớm; bổ sung các trang cần đăng nhập trước khi gửi |
| Có thông tin của HDBank mà cấu hình portal chưa có chỗ nhập | Phải viết cứng hoặc trễ | Đã rà ở mục 4, phần thiếu nằm ở mục 5; phát hiện thêm thì ghi nhận và ước lượng, không viết cứng |
| Creator bất ngờ vì giao diện, trang cá nhân hiện tiền, bị bắt hashtag cá nhân, bị hỏi mã nhân viên | Khiếu nại, ticket hỗ trợ | Thông báo trước ngày bật, kèm câu hỏi thường gặp |
| Có dạng link cũ ngoài danh sách ở mục 8 | Link báo không tìm thấy trang | Lấy danh sách link thực tế từ GTM, log 30 ngày trước khi chuyển và kiểm hết |
| Portal thay đổi trong lúc đối chiếu | Phải đối chiếu lại | Chốt một phiên bản để nghiệm thu |
| Mô tả nháp của chiến dịch hiện ra trang (4.7) | Creator thấy nội dung chưa hoàn chỉnh | Rà mô tả 6 chiến dịch trước ngày chuyển |

## 11. Việc cần chốt

| # | Việc | Mặc định nếu chưa có câu trả lời |
| --- | --- | --- |
| N1 | Ai quản lý bản ghi DNS và máy chủ của `creator.hdbank.com.vn`? Đổi đích được hoàn toàn ở phía mình không? | Phải có câu trả lời trước ngày chuyển |
| N2 | HDBank có danh sách mã nhân viên để nhập và bắt kiểm tra không? | Creator tự khai, không bật "Chỉ chấp nhận mã đã cấp" |
| N3 | Chiến dịch nào chỉ dành cho nhân viên? | Chưa đánh dấu chiến dịch nào |
| N4 | Thời điểm chuyển so với lịch gắn WAF của HDBank | Tách hai mốc, chuyển nền tảng sau khi WAF ổn định |
| N5 | HDBank chấp nhận các điểm giao diện khác (5.5) và trang cá nhân kiểu mới (5.6) | Chưa chuyển khi chưa có chấp nhận |

## 12. Lịch sử thay đổi

| Phiên bản | Ngày | Nội dung |
| --- | --- | --- |
| 1.0 | 21/12/2026 | Bản đầu, đối chiếu `hdbank/` và `creator-app` trên `release` `b1306521b` |
| 1.1 | 21/12/2026 | Viết lại 4 lỗi bản HDBank cho người đọc nghiệp vụ, ghi rõ đều là frontend; thay phần "được gì, mất gì" bằng danh mục thông tin cần cấu hình (mục 4); gom phần còn thiếu thành mục riêng (mục 5), thêm giờ làm việc trang Liên hệ |
| 1.2 | 21/12/2026 | Mục 4, 5, 7 ghi chỗ nhập theo đường đi trên admin (menu → tab → tên ô) thay cho tên trường kỹ thuật; thêm bảng các màn admin dùng tới; thêm công tắc Hợp đồng điện tử; ghi chú hai bài điều khoản phải đảo mã khi nhập |
| 1.3 | 21/12/2026 | Dựng thử HDBank trên portal ở dev, chụp so với bản thật. Thêm 5.5 (18 điểm giao diện cấu hình chưa làm được) và Phụ lục A (6 cặp ảnh); bổ sung 4.2 theo cách nhập đã thử (ảnh không nhận `.webp`, lưu ý màu, nền thẻ số liệu, biểu tượng, nền chân trang); điền link mạng xã hội; thêm 4.7 Chiến dịch; GTM chỉ nhập ở môi trường chính thức |
| 1.4 | 21/12/2026 | Yêu cầu giao diện giữ như bản hiện tại: 5.5 thành việc bắt buộc; thêm 5.6 trang cá nhân và hình mốc thưởng như cũ; mục 6 chỉ còn thay đổi cố ý; viết lại mục 9; bỏ mục Kế hoạch; thay mục câu hỏi bằng "Việc cần chốt"; thêm bộ ảnh cấu hình `assets/hdbank-config/` |
| 1.5 | 21/12/2026 | Phương án này áp dụng khi HDBank chấp nhận giao diện theo chuẩn chung: 5.5, 5.6 chuyển thành danh sách điểm khác cần HDBank chấp nhận, không làm riêng; phạm vi còn 5.1–5.4; mục 6, 10, 11 cập nhật theo; thêm link sang phương án 2 và file so sánh |

## Phụ lục A. Ảnh so sánh bản HDBank hiện nay và portal

Chụp ngày 21/12/2026, nguyên trang, khi chưa đăng nhập. Mỗi ảnh ghép hai bản cạnh nhau, cùng tỉ lệ, thẳng hàng từ đầu trang: bên trái `creator.hdbank.com.vn` (bản đang chạy), bên phải portal ở môi trường dev, cấu hình theo mục 4.

Số liệu trên ảnh dev là dữ liệu thử, không so. Ở dev chỉ có 1 chiến dịch, chưa có bài đăng, nên khối chiến dịch, bảng xếp hạng và video nổi bật khác prod một phần do dữ liệu (ghi rõ ở từng điểm trong 5.5). Bản dev có cài công cụ gỡ lỗi (biểu tượng bánh răng ở mép phải); bản chính thức không có, nên đã ẩn khi chụp.

### A1. Trang chủ, máy tính

![Bên trái: bản HDBank hiện nay. Bên phải: portal](screenshots/hdbank-compare/01-home-desktop.jpg)

Điểm khác: G1, G2, G3, G4, G5, G6, G7, G18.

### A2. Trang chi tiết chiến dịch, máy tính

![Bên trái: bản HDBank hiện nay. Bên phải: portal](screenshots/hdbank-compare/02-event-detail-desktop.jpg)

Điểm khác: G4, G7, G8–G14.

### A3. Trang Liên hệ, máy tính

![Bên trái: bản HDBank hiện nay. Bên phải: portal](screenshots/hdbank-compare/03-contact-desktop.jpg)

Điểm khác: G7, G15, G16.

### A4. Trang Q&A, máy tính

![Bên trái: bản HDBank hiện nay. Bên phải: portal](screenshots/hdbank-compare/04-qa-desktop.jpg)

Điểm khác: G7, G15, G17.

### A5. Trang chủ, điện thoại

![Bên trái: bản HDBank hiện nay. Bên phải: portal](screenshots/hdbank-compare/05-home-mobile.jpg)

Điểm khác: G1 (đầu trang đè banner), G2, G3, G4, G6.

### A6. Trang chi tiết chiến dịch, điện thoại

![Bên trái: bản HDBank hiện nay. Bên phải: portal](screenshots/hdbank-compare/06-event-detail-mobile.jpg)

Điểm khác: G8, G9, G13, G14.

## Phụ lục B. Bản dựng thử trên dev

Để dev và QC mở lại, chỉnh tiếp và chụp lại khi cần.

| Mục | Giá trị |
| --- | --- |
| Trang | `https://ncb-bank.demo.accesstrade.click` (gắn vào đối tác HDBank qua ô Allow domains) |
| Admin | `https://admin-ambassador.diso.vn` → Cấu hình ứng dụng → HDBank, đang chạy bản #5 |
| Đối tác HDBank trên dev | `6964fbd138951b9a31999221` |
| Bài viết | Q&A `6b291ee10ace65312e6381e8`, Điều khoản sử dụng `6b291f1b0ace65312e6381ed`, Chính sách bảo mật `6b291f620ace65312e6381f2`, nội dung chép từ bài trên prod |
| Chiến dịch | "HDBANK CREATOR - TIẾT KIỆM TỶ PHÚ - GỬI TIỀN TRIỆU, TRÚNG TIỀN TỶ", mã `guitientrieutrungtienty`, `6b2927820ace65312e638219`: 13đ/view, 3 mốc lượt xem như prod |
| Banner | Tin tức loại Home banner "HDBank Creator – Gửi tiền triệu, trúng tiền tỷ (thử creator-app)". Banner HDBank cũ tên "test" trên dev đã được tắt, bật lại được |
| Chưa nhập | GTM (cố ý, xem 4.4); Hướng dẫn, Chính sách của chiến dịch |
