# Thực trạng code crawl view (nhánh release)

Đọc ngày 25/12/2026 trên `AT-Core/ambassador`, nhánh `release` @`bff5c8aea`. Đường dẫn tính từ `backend/`. `S` = `pkg/public/service/schedule.go`.

## 1. Gửi request crawl

| Nguồn | Giờ chạy | Chọn video |
| --- | --- | --- |
| TikTok | 11:30, 23:30 | chưa bị từ chối, `totalNotFound < 3`, không gắn tài khoản liên kết (S:1606-1620) |
| TikTok đã liên kết | 10:00, 22:00 | như trên nhưng có tài khoản liên kết; bỏ qua user `isTokenExpired = true` hoặc không hoạt động (S:447-488) |
| Facebook Post | 08:30, 20:30 | `approved` / `waiting` (S:781-789) |
| YouTube, Shorts | 07:00, 19:00 | `approved` / `waiting` (S:1888-1900) |
| Threads | 05:30, 17:30 | `approved` / `waiting` (S:138-146) |
| Facebook, Reels | 04:00, 16:00 | `approved` / `waiting` (S:654-667); chỉ chạy khi bật `Facebook.IsEnable` (S:598, 726) |

- Lịch: `pkg/public/schedule/schedule.go:21-39`. Instagram, Shopee **không có job tự crawl**.
- Chỉ crawl event đang chạy và mission loại có crawl. Vòng gửi chạy **theo từng event, rồi từng mission** (S:121-129), mỗi lô tối đa 10 video (S:147-152), nghỉ 1 giây giữa hai request (S:530). Vì vậy **một request chỉ chứa video của một event hoặc một mission**.
- Mỗi lần gọi nhà cung cấp ghi một dòng `crawl-request-logs` (`internal/module/social/content_catcher/request_log.go:45-65`): nguồn, danh sách URL, request (đã che chữ ký, mã hoá token), mã HTTP, `status`/`message` của nhà cung cấp, `requestId`, response (cắt 4.000 ký tự), lỗi gọi HTTP, thời gian, các trường gửi lại.
  - **Không lưu event, mission, đối tác hay id video**, chỉ có URL.
  - Ghi cho **mọi** lần gọi, gồm cả lúc creator nộp bài và admin bấm crawl lại; chỉ phân biệt được qua `request.body.is_async`.
- Gửi thành công (HTTP 200 và `status = success`) thì tạo mỗi link một dòng `contents-callback` trạng thái `processing` (S:2529-2545).
- Crawl tay:
  - Admin `POST /contents/:id/crawl-info`: crawl ngay một video, không qua callback; cần quyền `content.moderate` và phạm vi đối tác (`pkg/admin/service/content.go:893-1061`).
  - `/api/public/schedules/*` chỉ chạy ở môi trường develop, staging (`internal/config/schedule_key.go:23`).

## 2. Kết quả trả về (callback)

- Nhà cung cấp gọi `POST /api/public/content-callback` (không cần đăng nhập); khớp theo `request_id` + `link` khi đang `processing`, chuyển `waiting`, lưu payload gốc (`pkg/public/service/content_callback.go:43-92`).
- Job phút 50 mỗi giờ (`ProcessContentCallback`, S:2102-2168) khớp callback với video **chỉ theo link** (S:2136-2171) rồi đặt kết quả:

| Kết quả | `status` | `description` |
| --- | --- | --- |
| Thành công | `completed` | "Success" (S:2382) |
| Hashtag không hợp lệ | `completed` | "Hashtag validation failed…", bài bị từ chối sau (S:2310-2315) |
| View 0 / rỗng | `failed` | "View count is 0", "View count is empty" (S:2318-2333) |
| Không tìm thấy (mã 90) | `failed` | thông báo của nhà cung cấp; `totalNotFound + 1` (S:2263-2269) |
| TikTok 401 | `failed_tiktok_unauthorized`, lặp trong 24 giờ thì `failed` và đặt `isTokenExpired = true` (S:2240-2261) |
| Không tìm thấy video, event, mission, user | `failed` | "Content not found"… (S:2175-2209) |
| Mã lỗi khác | `failed` | thông báo của nhà cung cấp (S:2238-2274) |

- Lỗi lưu bằng chữ tự do trong `description`, **không có mã lỗi chuẩn hoá**.
- Callback không bao giờ về thì **kẹt ở `processing` mãi**, không có trạng thái quá hạn.

## 3. Gửi lại

- `retryStatus`: `pending`, `success`, `failed`, `expired`; tối đa 3 lần, cách 5 phút; chỉ cho lỗi mạng, HTTP 429, 5xx của lần gửi tự động (`request_log.go:24-32, 173-189`, `pkg/public/service/schedule_crawl_retry.go`).
- Mỗi lần gửi lại ghi **một dòng log mới** có `retryOf` = log gốc; `retryCount` nằm ở log gốc.
- Event, mission hết hạn thì `expired`, ngừng gửi lại.

## 4. Thời gian lưu

| Dữ liệu | Lưu |
| --- | --- |
| `crawl-request-logs` | 30 ngày (TTL, `internal/module/database/mongodb/index.go:134-145`) |
| `contents-callback` | 3 tháng theo `updatedAt` (S:2498-2526); dòng kẹt `processing` có `updatedAt` rỗng nên không bị xoá |
| `content-crawl-histories` | 3 ngày (`pkg/admin/service/shedule.go:453-463`) |
| `content-follows`, `content-manual-follows` | không xoá |

`contents-callback` chỉ có index `createdAt`, chưa có index theo `request_id`, `link`, `status`.

## 5. Video

- View tự động: `statistic.view.total`; view cộng trừ tay: `statistic.view.manual` (`internal/model/mg/content.go:17-67`, `internal/model/mg/user_event.go:422`).
- **Không có trường "lần crawl gần nhất"**. `updatedAt` có lấy giờ gửi khi crawl thành công (S:2358) nhưng bị ghi đè bởi ghim, gắn tag, đổi trạng thái. `nextCrawlAt` chỉ ghi lúc nộp, không chỗ nào đọc.
- `totalNotFound`: tới 3 thì ngừng crawl TikTok, kiểm lại 3 giờ một lần; tới 6 thì job 04:30 gắn tag "khong quet duoc video" (`pkg/admin/service/shedule.go:190-266`).
- Tag cảnh báo `warningTags`: admin gắn tay (`PATCH /contents/tag`, có audit), job gắn tự động (gian lận, OpsHub, không quét được); lịch sử chỉ có qua audit.

## 6. Cập nhật view thủ công

| Cách | Nguồn | Ghi vào | Phân biệt được với tự động? |
| --- | --- | --- | --- |
| Cập nhật thông số (`POST /contents/:id/add-statistic`) | Facebook, Reels, Instagram, Shopee, Threads; chỉ event | Cùng đường `CreateFlow` như crawl | **Không**, chỉ có audit (`pkg/admin/service/content.go:66-117`) |
| Crawl lại (`crawl-info`) | Mọi nguồn | Như trên | **Không**, không có audit |
| Cộng trừ thủ công (`content-manual-flows`) | Mọi nguồn | `content-manual-follows` (giá trị ±, người tạo, giờ) | **Có** (`pkg/admin/service/content_manual_flow.go:91-203`) |
| Bù view theo ngày (`backfill-daily-view`) | Theo chương trình | `content-follows` như crawl | Chỉ qua `view-backfills` (`pkg/admin/service/backfill_daily_view_apply.go:268-311`) |

## 7. Công cụ xem log hiện có

- `GET /api/public/crawl-request-logs`: khoá dùng chung trong header, **không có đăng nhập admin, không có phạm vi đối tác**; lọc theo link, requestId, traceNo, nguồn; trả log (đã che bí mật) và callback (khi lọc theo link hoặc requestId) (`pkg/public/router/crawl_request_log.go:16`, `pkg/public/service/crawl_request_log.go:29-83`).
- Admin **chưa có màn** xem log crawl, chưa có mã quyền.

## 8. Quy ước phân quyền admin

- Mã quyền khai ở `internal/constants/permission.go`, `permission_docs.go`; gắn route ở `pkg/admin/router/routeauth/registry_routes.go` (route không có trong danh sách thì 403).
- Lọc theo đối tác: `StaffInfo.IsAllowPartner`, `AssignPartnerFilter` (`internal/model/mg/staff_scope.go:78-171`). Video, event, mission đều có `partner`.

## 9. Khoảng trống so với yêu cầu

| # | Thiếu | Ảnh hưởng tới màn |
| --- | --- | --- |
| G1 | Log request không có event, mission, đối tác, id video | Lọc màn 1, 2 theo đối tác, chương trình |
| G2 | Không đánh dấu request đến từ lịch, nộp bài hay crawl lại | Cột "nguồn gửi" màn 2; đếm đúng màn 1 |
| G3 | Không có trạng thái gộp của request | Trạng thái màn 2, tỉ lệ request lỗi màn 1 |
| G4 | Không có trạng thái quá hạn chờ | Trạng thái "Quá hạn chờ" |
| G5 | Lỗi là chữ tự do, không có mã chuẩn | Mã lỗi màn 2, 3; tag tự động |
| G6 | Không có lần cập nhật tự động / thủ công gần nhất của từng video | Cột và thứ tự màn 3 |
| G7 | Cập nhật thông số, crawl lại ghi giống hệt crawl tự động | Tách cột thủ công màn 3 |
| G8 | Log request chỉ giữ 30 ngày | Lọc thời gian quá 30 ngày |
| G9 | `contents-callback` thiếu index | Tốc độ màn 2 |
| G10 | Chưa có màn, API admin và mã quyền | Cả 3 màn |
| G11 | Tag chưa có lịch sử riêng, chưa có loại tag cho xử lý crawl | Tag màn 3 |
