# PRD: HDBank Creator giữ frontend riêng, bổ sung mã nhân viên, cấu hình qua API và nâng nền tảng

| Mục | Nội dung |
| --- | --- |
| Dự án | Ambassador – creator portal |
| ADV | HDBank (`creator.hdbank.com.vn`, slug `hdbank`) |
| Ngày | 21/12/2026 |
| Phiên bản | 1.0 |
| Trạng thái | Nháp, chờ review |
| Code đối chiếu | `origin/release` của AT-Core/ambassador, commit `b1306521b` (10/12/2026) |
| Tài liệu liên quan | [PRD chuyển HDBank sang portal dùng chung](prd-migrate-hdbank-2026-12-21.md) (phương án 1), [So sánh hai phương án](so-sanh-phuong-an-hdbank-2026-12-21.md), [PRD mã nhân viên](../employee-code/prd-employee-code-2026-08-06.md) |

## Tóm tắt

Trang HDBank Creator chạy trên một bản frontend riêng (thư mục `hdbank/`). Phương án này **giữ nguyên bản riêng và giao diện hiện tại**, chỉ mang từ portal dùng chung (`creator-app`) sang những phần HDBank cần, và nâng nền tảng cho bản riêng.

| Mục | Nội dung |
| --- | --- |
| Lý do | HDBank cần chức năng **mã nhân viên**. Chức năng này đã có trên portal dùng chung. Chuyển hẳn sang portal thì giao diện không giữ được như hiện tại nếu không làm thêm nhiều (xem [phương án 1](prd-migrate-hdbank-2026-12-21.md), mục 5.5, 5.6); giữ bản riêng thì giao diện không đổi |
| Làm gì | 4 việc: (1) mã nhân viên; (2) vá 4 lỗi đã sửa trên portal; (3) nâng nền tảng Node 14 → 22, umi 3 → 4, React 16 → 18; (4) đọc nội dung cấu hình (liên hệ, mạng xã hội, bài viết, SEO, GTM) qua API thay vì viết cứng |
| Giao diện | **Không đổi.** Mọi việc đều giữ nguyên giao diện; việc 3 nghiệm thu bằng ảnh chụp trước và sau |
| Backend | Không phải sửa. API mã nhân viên và API cấu hình đã có |
| Tên miền | Không đổi. Vẫn deploy bản `hdbank` như mọi lần, không có bước chuyển tên miền |
| Creator sẽ thấy khác | Chỉ có bước khai mã nhân viên khi chức năng được bật |

## 1. Hiện trạng

| | Bản riêng HDBank (`hdbank/`) | Portal dùng chung (`creator-app/`) |
| --- | --- | --- |
| Nền tảng | Node 14.17.3, umi 3.5, React 16, Koa | Node 22, umi 4.7, React 18, Express |
| Thư viện giao diện | Bootstrap 5, react-bootstrap 2, antd 4 (qua preset), moment, `node-sass` | Tailwind, antd 5, dayjs |
| Mã nhân viên | Không có | Có |
| Nội dung liên hệ, mạng xã hội, bài viết, SEO, GTM | Viết cứng trong code | Đọc từ cấu hình ADV trên admin |
| 4 lỗi ở [phương án 1, mục 1.2](prd-migrate-hdbank-2026-12-21.md#12-bốn-lỗi-bản-riêng-hdbank-đang-có-portal-dùng-chung-đã-sửa) | Còn | Đã sửa |

Node 14 đã hết hỗ trợ. Mọi bản riêng khác (fecredit, vpbank, tpbank, mbbank…) cũng đang ở umi 3; portal dùng chung là bản duy nhất đã lên umi 4.

## 2. Mục tiêu và đo thành công

| Chỉ số | Mục tiêu |
| --- | --- |
| Giao diện | Chụp nguyên trang mọi màn trước và sau khi làm: không khác (trừ bước khai mã nhân viên) |
| Mã nhân viên | Bật được cho HDBank; creator được hỏi mã đúng một lần; chiến dịch dành cho nhân viên chặn đúng người |
| 4 lỗi | Không tái hiện được trên bản mới |
| Nền tảng | Build và chạy trên Node 22; không còn `node-sass`, Koa, umi 3 |
| Cấu hình | Sửa liên hệ, mạng xã hội, bài viết, SEO, GTM trên admin thì trang đổi theo, không phải build lại |
| Đo lường | GTM `GTM-N7MRRDSR` vẫn ghi nhận lượt truy cập sau khi nâng nền tảng |
| Số liệu creator | Không đổi (cùng backend, cùng cách hiển thị) |

## 3. Phạm vi

**Trong phạm vi:** 4 việc ở mục 4 đến 7.

**Ngoài phạm vi**
- Đổi giao diện, đổi bố cục: giữ nguyên.
- Lên antd 5, bỏ Bootstrap, đổi moment sang dayjs: không làm, vì đều làm đổi giao diện.
- Chức năng affiliate, "mã tham gia riêng của chiến dịch" của portal: không mang sang.
- Gắn WAF: làm theo kế hoạch riêng.
- Nâng cấp các bản riêng khác: không thuộc đợt này; cách làm ở mục 6 dùng lại được.

**Phụ thuộc giữa các việc:** việc 1 và 2 làm được ngay trên nền hiện tại. Việc 4 làm sau việc 3, vì cách đọc cấu hình lấy từ portal cần Express và `fetch` có sẵn của Node 22 (mục 7).

## 4. Việc 1 — Mã nhân viên

Chức năng chi tiết: [PRD mã nhân viên](../employee-code/prd-employee-code-2026-08-06.md). Creator khai mình là nhân viên HDBank và nhập mã; chiến dịch đánh dấu "chỉ dành cho nhân viên" thì chỉ người đã khai là nhân viên mới nộp bài được.

### 4.1 Backend: đã có, không phải sửa

| API | Dùng để |
| --- | --- |
| `GET /partners/:id/status-employee` | Có phải hiện hộp thoại nhập mã không. Đối tác chưa bật chức năng thì luôn trả "không" |
| `POST /users/confirm-is-staff` | Lưu khai báo nhân viên và mã |
| `staffGateReason` trong thông tin chiến dịch | Vì sao người dùng không được tham gia chiến dịch dành cho nhân viên |

Backend **tự chặn lúc nộp bài**: mỗi lần nộp, `checkStaffGate` (`backend/pkg/public/service/content.go`) kiểm lại trạng thái nhân viên. Phần frontend chỉ lo hỏi mã và báo cho người dùng.

### 4.2 Frontend: mang từ portal sang

| Phần | Lấy từ `creator-app/src/` | Số dòng | Gắn vào `hdbank/src/` |
| --- | --- | --- | --- |
| Hộp thoại nhập mã sau khi đăng nhập | `components/layout/main/header/components/modal-staff-code.tsx` + `.scss` | 242 + 170 | Header |
| Mục "Thông tin nhân viên" trong trang Tài khoản | `pages/account/components/form-staff` | 78 | `pages/account` |
| Hộp thoại "chiến dịch chỉ dành cho nhân viên" khi bấm nộp bài | `components/common/modal-not-employee` | 71 | Nút nộp bài ở header và trang chiến dịch |
| Hàm dùng chung, kèm test | `utils/staff.ts`, `utils/staff.test.ts` | 100 + 21 | `utils/` |
| Gọi API, trạng thái | 2 effect trong `models/main.ts` (`checkPartnerEmployeeStatus`, `confirmIsStaff`), `services/user.ts`, `services/partner.ts`, `configs/api.ts` | vài chục | Cùng tên file |

hdbank/ đã có sẵn các khối cần dùng: hộp thoại (`AppModal`), nút (`AppButton`), thông báo (toast), `models/main.ts`, `partnerDetail`. Chỗ phải viết lại: hộp thoại của portal dùng `Input`, `Row`, `Col` của antd 5, đổi sang thành phần tương ứng của react-bootstrap. Màu, chữ theo giao diện hdbank hiện tại.

### 4.3 Bật cho HDBank

| # | Việc | Làm ở đâu | Ai làm |
| --- | --- | --- | --- |
| 1 | Chuẩn hoá trạng thái nhân viên của creator HDBank đang có. **Phải làm trước bước 2** | Gọi API `POST /migration/backfill-staff-status` (không có nút trên admin) | Kỹ thuật |
| 2 | Bật hỏi mã nhân viên | Admin → Đối tác → sửa HDBank → nhóm "Cấu hình nhân viên" → bật **Xác nhận nhân viên khi đăng nhập** | Tài khoản root |
| 3 | Nếu có danh sách mã: nhập danh sách | Menu **Mã nhân viên** → nhập file `.xlsx` hoặc `.csv`, **một cột là mã, dòng đầu là tiêu đề** | Vận hành |
| 4 | Nếu có danh sách mã: chỉ nhận mã có trong danh sách | Đối tác → sửa HDBank → nhóm "Cấu hình nhân viên" → bật **Chỉ chấp nhận mã đã cấp** | Tài khoản root |
| 5 | Đánh dấu chiến dịch chỉ dành cho nhân viên | Sự kiện → sửa chiến dịch → nhóm "Cấu hình nhân viên" → bật **Chỉ dành cho nhân viên** | Vận hành |

Hành vi có sẵn: mỗi creator khai một lần; đã khai là nhân viên thì không tự gỡ được, muốn gỡ phải nhờ admin.

**Tiêu chí chấp nhận:** creator HDBank được hỏi mã đúng một lần sau khi bật; khai được, sửa được ở trang Tài khoản; người không phải nhân viên bấm nộp bài ở chiến dịch dành cho nhân viên thì thấy hộp thoại báo, và backend cũng từ chối; khi bật kiểm tra, mã không có trong danh sách bị từ chối; đối tác chưa bật thì không thấy gì.

## 5. Việc 2 — Vá 4 lỗi

Chi tiết từng lỗi: [phương án 1, mục 1.2](prd-migrate-hdbank-2026-12-21.md#12-bốn-lỗi-bản-riêng-hdbank-đang-có-portal-dùng-chung-đã-sửa). Cả bốn đều ở frontend, có sẵn commit sửa trên portal để làm theo.

| # | Lỗi | Commit sửa trên portal |
| --- | --- | --- |
| 1 | Link đăng nhập TikTok có thể bị lợi dụng để dẫn người dùng sang trang lạ (lỗi bảo mật) | Nằm trong `a2358c8fc`, commit này gộp chung với việc gỡ Bootstrap. Chỉ lấy `utils/redirect-allowlist` và phần sửa ở `pages/login-tiktok/index.tsx` |
| 2 | Creator kẹt ở bước Mã số thuế vì bị bắt trùng số CCCD | `324085a62` |
| 3 | Hợp đồng điện tử gửi tới email tài khoản AccessTrade thay vì email đang dùng | `34434013d` |
| 4 | Nút "Bút ký hợp đồng" không mở được trên iPhone | `c19abc6ae` |

**Tiêu chí chấp nhận:** không tái hiện được 4 lỗi theo các bước mô tả ở phương án 1.

## 6. Việc 3 — Nâng nền tảng

### 6.1 Nâng gì, giữ gì

Nguyên tắc: **nâng phần nền, giữ nguyên thư viện giao diện**, để giao diện không đổi.

| Phần | Hiện tại | Sau khi nâng | Ghi chú |
| --- | --- | --- | --- |
| Node | 14.17.3 | 22 | Đổi trong `Dockerfile.release`, `Dockerfile.develop` |
| umi | 3.5 | 4.7 | Bỏ `@umijs/preset-react`, `@umijs/plugin-sass`, `@umijs/plugin-esbuild`; khai rõ plugin dva, request, antd, locale |
| React | 16 | 18 | |
| Máy chủ SSR | Koa | Express | umi 4 sinh request handler kiểu Express |
| Sass | `node-sass` 4 | `sass` | `node-sass` không build được trên Node 22 |
| Bootstrap 5, react-bootstrap 2 | | **Giữ** | Chạy được với React 18. Lỗi kiểu TS2786 xử lý bằng cách cho `@types/react` khớp |
| antd | 4 | **Giữ antd 4** | Dùng ở 28 file (Table, Tooltip, Upload, Tag, Steps, Statistic, Segmented, Drawer, DatePicker…). antd 5 vẽ khác, portal lên antd 5 xong phải sửa cỡ chữ và font |
| moment | | **Giữ** | |

### 6.2 Chỗ phải sửa

Portal dùng chung đã nâng đúng các bước này (commit `219249f80`, 11/09/2026) và ghi lại các bẫy gặp phải. Đối chiếu với hdbank/:

| Thay đổi của umi 4 | Trong hdbank/ |
| --- | --- |
| react-router v6: `useHistory` → `useNavigate`, `Redirect` → `Navigate` | `useHistory` 3 chỗ, `Redirect` 2 chỗ |
| Layout và wrapper hiển thị `<Outlet />` thay cho `children` | Các tệp trong `layouts/`, `wrappers/` |
| Tuyến bắt hết `'**'` → `'*'`; đường dẫn không được kết thúc bằng `/` (`'/:partner/'`) | Có cả hai trong `config/routes.ts` |
| `isBrowser` không còn được umi xuất | 34 chỗ trong 11 tệp |
| Cấm nhập từ thư mục `.umi` | 1 chỗ |
| `app.tsx`: `render` phải `return oldRender()`, nếu không SSR trả 404 cho mọi tuyến; `rootContainer` chạy ngoài Provider của dva | Có `render` và `rootContainer` |
| Cấu hình: `favicon` → `favicons` (mảng); `nodeModulesTransform` chuyển vào nhóm legacy; bỏ `ssr.mode`, `ssr.forceInitial` | `config/config.ts`, `config.dev.ts`, `config.prod.ts` |
| **umi 4 không đọc `src/pages/document.ejs`** | hdbank/ đang để **mã GTM** và các thẻ SEO trong tệp này. Phải chuyển sang chèn ở máy chủ (mục 7), nếu không GTM mất mà không báo lỗi |
| Phần tử gốc `#app` → `#root` | Rà CSS nhắm vào `#app` |
| Sau khi nâng, portal gặp trang trắng ở trang chi tiết chiến dịch và trang đối tác, lệch hydrate ở trang cần đăng nhập (commit `89fc58bbf`, `7bc215f7f`, `39477163f`) | Kiểm từng trang, nhất là trang cần đăng nhập |

hdbank/ có 266 tệp nguồn; chỗ sửa tập trung ở cấu hình, tuyến, `app.tsx`, `server.js` và các tệp dùng `isBrowser`.

### 6.3 Tiêu chí chấp nhận

- Build và chạy trên Node 22, SSR trả HTML đầy đủ cho mọi tuyến.
- **Chụp nguyên trang trước và sau** ở cả máy tính và điện thoại: trang chủ, chi tiết chiến dịch, bài đăng, thể lệ, hướng dẫn, Liên hệ, Q&A, điều khoản, đăng nhập, Tài khoản, trang cá nhân, eKYC, mã số thuế, tài khoản ngân hàng, thông báo. Đặt cạnh nhau: không khác.
- Không có lỗi hydrate trong console ở các trang trên.
- GTM vẫn ghi nhận lượt truy cập; thẻ SEO, `og:image`, favicon có trong HTML trả về.
- Đăng nhập Google, AccessTrade SSO, TikTok; nộp bài; eKYC; rút tiền chạy như cũ.

## 7. Việc 4 — Đọc nội dung cấu hình qua API

### 7.1 Cách làm

Dùng lại cách của portal (`creator-app/theme-server.js`): máy chủ SSR hỏi cấu hình của ADV theo tên miền, chèn vào trang trước khi gửi cho trình duyệt.

```
// hdbank/server.js (Express, sau việc 3)
config = cache.get(host) ?? fetch(`${API}/partners/app-config?domain=${host}`, timeout 3s)  // đệm 30 giây
html   = render(request)
html   = injectConfig(html, config)   // <script id="adv-config" type="application/json">
html   = injectSeo(html, config)      // title, description, og:image, favicon, GTM
// trình duyệt: đọc #adv-config; khoá nào thiếu thì dùng giá trị đang viết cứng hiện nay
```

- Một lời gọi cho mỗi tên miền, đệm 30 giây.
- **Giá trị đang viết cứng giữ lại làm dự phòng.** API lỗi hoặc thiếu khoá thì trang hiện đúng như bây giờ.
- Chỉ chuyển **nội dung**. Màu, bố cục, ảnh giao diện vẫn nằm trong code hdbank/, để giao diện không đổi.

### 7.2 Chỗ đang viết cứng và khoá cấu hình tương ứng

| Đang viết cứng ở `hdbank/src/` | Nội dung | Khoá cấu hình | Nhập trên admin |
| --- | --- | --- | --- |
| `components/layout/main/footer/index.tsx` | Địa chỉ, hotline, email, 2 link điều khoản | `content.contact.*`, `content.articleIds` | Cấu hình ứng dụng → tab **Nội dung** |
| `pages/contact/index.tsx` | Tên pháp nhân, địa chỉ, hotline, email | `content.contact.*` | tab **Nội dung** |
| `components/app/image/constants.ts` | Zalo, Facebook, TikTok, YouTube | `content.contact.zalo/facebook/tiktok/youtube` | tab **Nội dung** |
| `configs/app.ts` | Mã bài Q&A, Điều khoản, Chính sách (`qaArticleId`, `conditionId`, `termId`) | `content.articleIds` | tab **Nội dung** → các ô Bài viết |
| `pages/document.ejs`, `wrappers/home.tsx` | Tiêu đề, mô tả, ảnh chia sẻ link, favicon, GTM | `seo.*`, `assets.ogImage`, `assets.favicon`, `content.tracking` | tab **SEO**, tab **Hình ảnh** |
| `pages/partner-home/desktop.tsx`, `mobile.tsx` | Đoạn giới thiệu trang chủ | `content.home.intro` | tab **Bố cục** → Khối giới thiệu |

Giá trị nhập lấy y nguyên từ bản đang chạy; danh sách giá trị và đường đi trên admin: [phương án 1, mục 4.3 và 4.4](prd-migrate-hdbank-2026-12-21.md#43-nội-dung). Lưu ý khi nhập hai bài điều khoản: tên biến trong code hdbank/ ngược với nội dung (`conditionId` là "Điều khoản sử dụng", `termId` là "Chính sách bảo mật").

Ba nội dung **chưa có khoá cấu hình**, giữ viết cứng trong đợt này: link "Tải App HDBank" (`configs/app.ts`), giờ làm việc trên trang Liên hệ, dòng bản quyền ở chân trang.

### 7.3 Tiêu chí chấp nhận

- Sửa một giá trị ở mỗi dòng của bảng 7.2 trên admin, xuất bản: trang đổi theo trong vòng 30 giây, không build lại.
- Tắt API cấu hình (hoặc trỏ sai địa chỉ): trang vẫn hiện đúng như bây giờ.
- GTM chỉ nhập ở môi trường chính thức.

## 8. Rủi ro

| Rủi ro | Ảnh hưởng | Cách giảm |
| --- | --- | --- |
| Nâng nền tảng làm lệch giao diện ở trang ít người kiểm | Creator thấy trang khác | Chụp so mọi trang ở mục 6.3, cả máy tính và điện thoại |
| SSR trả trang trắng hoặc 404 sau khi nâng | Mất truy cập | Làm theo danh sách bẫy ở 6.2; kiểm mọi tuyến trước khi phát hành |
| Mất GTM vì `document.ejs` không còn được đọc | Mất số liệu đo lường mà không ai biết | Chuyển GTM sang chèn ở máy chủ; kiểm GTM nhận lượt truy cập ngay sau phát hành |
| Cập nhật `@types/react` kéo theo lỗi kiểu với react-bootstrap | Build CI báo lỗi | Khoá phiên bản `@types/react` khớp React 18 |
| Mã nhân viên trên hdbank/ lệch hành vi với portal | Hai bản xử lý khác nhau | Mang nguyên `utils/staff.ts` kèm test; không viết lại logic |
| Bản riêng vẫn tách khỏi portal | Tính năng mới của portal phải mang sang thủ công | Ghi nhận; việc 4 giảm phần nội dung phải sửa code |

## 9. Việc cần chốt

| # | Việc | Mặc định nếu chưa có câu trả lời |
| --- | --- | --- |
| N1 | Danh sách mã nhân viên HDBank để nhập và bật kiểm tra | Creator tự khai, không bật "Chỉ chấp nhận mã đã cấp" |
| N2 | Chiến dịch nào chỉ dành cho nhân viên | Chưa đánh dấu chiến dịch nào |
| N3 | Phát hành việc 1 và 2 trước, hay gộp cùng việc 3, 4 | Phát hành việc 1, 2 trước |

## 10. Lịch sử thay đổi

| Phiên bản | Ngày | Nội dung |
| --- | --- | --- |
| 1.0 | 21/12/2026 | Bản đầu: phương án giữ frontend riêng, bổ sung mã nhân viên, vá 4 lỗi, nâng nền tảng, đọc nội dung cấu hình qua API |
