# Tech spec: Theo dõi crawl view (Ambassador admin)

| Mục | Nội dung |
| --- | --- |
| PRD | [PRD Theo dõi crawl view, bản 2.3](prd-theo-doi-crawl-2026-12-10.md) (`81ef22b`) và review lượt cuối của anh Vĩnh trên PR #47 (18/12) |
| Phân tích gốc | [Crawl view: rà soát điểm yếu (anh Vĩnh, 27/11)](phan-tich-crawl-view-2026-11-27.md) |
| Phiên bản | 2.1 (18/12/2026) |
| Người viết | Định (DISO) |
| Người review | Anh Vĩnh |
| Code đối chiếu | `origin/release` của AT-Core/ambassador. Đường dẫn tính từ `backend/`, trừ khi bắt đầu bằng `admin/` hoặc `creator-app/` |

## 1. Tóm tắt

### 1.1 Vấn đề

- Crawl lỗi chỉ in ra stdout. Không có bản ghi đợt crawl, không có "lần crawl thành công cuối" của từng video, callback không biết thuộc video hay event nào.
- Mọi công cụ tay (crawl-info, add-statistic, Cộng trừ thủ công) đều ghi vào hôm nay. Ngày thiếu view thì view dồn sang ngày crawl lại; event đã kết thúc thì phải nhờ dev chạy `backfill-daily-view`.

### 1.2 Cách làm

1. Ghi dấu vết ở mọi bước crawl: bản ghi mỗi lần chạy job (`crawl-job-runs`), mỗi event × nguồn trong lần chạy (`crawl-batches`), trạng thái crawl của từng video (`contents.crawlState`), và gắn video, event, đợt vào request log và callback.
2. **Màn 1 Thống kê** đọc `crawl-batches` và `crawl-job-runs`. **Màn 2 Danh sách request** đọc `crawl-request-logs` và `contents-callback` (dùng lại hàm tra log có sẵn). **Màn 3 Video chưa có view trong ngày** đọc collection mới `crawl-missing-days`, mỗi dòng là một video × một ngày, có hạn SLA.
3. Một job quét mỗi 10 phút mở dòng màn 3 cho video × ngày D khi đã qua ít nhất một đợt crawl của ngày D mà D chưa có view. Dòng tự đóng khi D có view, hoặc khi tới thời điểm đóng của D.
4. Nhập view tay (event đang chạy hoặc đã hết hạn) ghi số theo **công thức và đường ghi của `backfill-daily-view`**: nội suy từ ngày có số cuối tới ngày đọc, chỉ ghi ngày trong event, lặp từng ngày. Ghi ngay, không có bước duyệt. Có hoàn tác.
5. Sửa `ProcessContentCallback`: bỏ kết quả của request gửi **trước** lượt nhập tay cho ngày đã nhập; bỏ kết quả cũ về sau kết quả mới; crawl trả số **thấp hơn** số nhập tay thì không ghi phần âm và không đè tổng view.
6. Crawl lại từng video qua hàng đợi. Thông báo web khi token TikTok hết hạn. Báo cáo email ngày, tuần, tháng.

### 1.3 Hỏi – đáp nhanh

**1. Nhập tay ghi số thế nào?** (PRD T2, AC19)
Tổng tới hết 01/12 là 10.000 (L = 01/12). Ngày 03/12 lúc 09:00 vận hành đọc 11.000 trên nền tảng.
- Ngày đọc R = 03/12, N = R − L = 2 ngày, tăng 1.000.
- 02/12: lũy kế 10.000 + 1.000 × 1/2 = 10.500 → ghi 500. 03/12 (ngày đọc) nhận phần còn lại → ghi 500.
- Mỗi ngày đi đúng các bước của `backfill-daily-view`: flow → daily → thưởng statistic → user_event → mốc view → analytics event của ngày đó, rồi mới sang ngày sau.

**2. Event đã kết thúc thì sao?** (PRD T4, AC20)
Event kết thúc 04/12, tổng tới hết 03/12 là 11.000. Ngày 07/12 đọc 12.500. N = 4, mỗi ngày 375. Chỉ ghi 04/12 = 375; phần của 05–07/12 nằm ngoài event nên bỏ. Không trả thưởng cho view phát sinh sau event.

**3. Lượt crawl về sau khi đã nhập tay?** (AC17, AC18, AC21)
- Request gửi **sau** giờ nhập, số cao hơn: ghi phần tăng tính từ số nhập tay (10.600 → crawl 10.900 → ghi 300).
- Request gửi sau giờ nhập, số **thấp hơn**: không ghi phần âm, giữ tổng 10.600, gắn cờ "Crawl thấp hơn số nhập tay" lên lượt nhập.
- Request gửi **trước** giờ nhập, về sau (kết quả trễ) cho ngày ≤ ngày nhập cuối: không ghi, chỉ lưu lịch sử.

**4. Khoá theo đối soát kiểm gì?**
Ngày D của event X bị khoá khi có bản đối soát của X ở trạng thái khác `rejected` với `conditions.toAt ≥ D` (code đối soát không có cận dưới). Thêm một chốt: ngày D đã có thưởng hoặc daily `status = completed`.

**5. Bấm Crawl lại đúng lúc job crawl theo lịch đang chạy?**
Yêu cầu nằm trong hàng đợi, gửi khi không có job crawl nào chạy. Màn hình báo "Đã xếp hàng crawl lại".

### 1.4 Cách làm mặc định

| Điểm | Cách làm | Lý do |
| --- | --- | --- |
| Cron | Cron chạy ở instance chính (IS MAIN) theo cấu hình deploy; code không tự kiểm (`pkg/public/server/initialize/initialize.go:19`). Cron mới vẫn lấy khoá Redis có thời hạn (`NewMutexWithExpiration`) và đổi trạng thái bằng update có điều kiện | Chạy đúng cả khi sau này có nhiều instance |
| Nhường nhịp Crawl lại với job crawl | Dựa trên cờ trong process, nên chỉ đúng khi chạy cùng instance với job crawl. Trigger tay `/schedules/*` chạy ở instance bất kỳ nên lách được, có thể vượt 120 request/phút; khoá chung là P1 | Ghi rõ giả định deploy |
| Ảnh bằng chứng | Endpoint upload có sẵn `/admin/photo` (`pkg/file/handler/file.go:73-91`) | Không thêm hạ tầng |
| Mẫu email báo cáo | Hằng `EmailTemplateCrawlReport{Daily,Weekly,Monthly}` trong `internal/constants/email_template.go` + HTML mẫu trong `internal/module/smtp/templates/`, gửi qua gateway AccessTrade. Mã trống thì lưu số liệu, không gửi | Theo quy ước repo |
| Người review và hoàn tác | Dùng quyền có sẵn `bonus.approve` | PRD: hoàn tác do "người có quyền duyệt thưởng"; PRD chưa định quyền riêng cho người review |

### 1.5 PRD 2.3 còn để mở: tech spec làm theo phương án "Đề xuất"

| PRD | Tech spec đang làm | Đổi khi PRD chốt khác |
| --- | --- | --- |
| Q1 Số nhập thấp hơn số đang có | Chặn (`below_base`), trừ số làm tròn của nền tảng (7.1 #3, chờ PO) | Một điều kiện ở 7.1 |
| Q2 Ngày giữa L và ngày đọc bị khoá đối soát hoặc quá 30 ngày | Bỏ phần nội suy của ngày đó (7.2). Event còn chạy thì phần bỏ sẽ quay lại ở lượt crawl kế tiếp, vì tổng trên nền tảng vẫn gồm nó | Tính lại ở 7.2 |
| Q3 Mốc thưởng cho view nhập tay | Có tính, như view crawl | Bỏ bước mốc ở 7.4 |
| Q4 Review, audit 20% | Có trạng thái review Đúng/Sai trên lượt nhập; audit là thao tác ngoài hệ thống | Thêm màn audit |
| Q5 Kênh báo vận hành | Vận hành tự vào màn hình; báo cáo email là P0c | — |
| Hoàn tác khi đã có lượt crawl ghi sau lượt nhập (review 15/12, ý 3) | **Chặn** (`crawl_after_entry`), theo anh Vĩnh 18/12. Sai đã chi sau thời điểm đó: vận hành chịu (PO 14/12) | — |
| Mốc thưởng đã hết hạn khi ghi cho ngày cũ (PRD "Chờ dev xác nhận") | Lọc schema mốc theo ngày D: ngày ngoài thời hạn mốc không sinh mốc (7.3) | Bỏ lọc ở 7.3 |
| Instagram, Shopee bù ngày cuối event (add-statistic bị chặn cho event đã hết hạn) | Cho nhập view tay, tra content theo link, không cần dòng màn 3 (7.1) | Bỏ ngoại lệ ở 7.1 |
| **Chặn 1.** Crawl lại sau 00:00 ngày D+1 ghi vào D+1 và làm D thành lỡ ngày | Chỉ Crawl lại dòng có `date` = hôm nay (6) | Bỏ điều kiện ở 6 |
| **Chặn 2.** Ngày kết thúc event không có hạn, không cảnh báo khi đối soát | `slaAt = E_end + dueDaysAfterEnd`; tạo đối soát mà event còn dòng mở trong kỳ thì hỏi xác nhận (5.3, 7.5) | — |
| **Chặn 3.** Nền tảng hiện số làm tròn (Facebook "1,2K") thấp hơn số đang có | Cho lưu khi nằm trong biên làm tròn, ghi bằng số đang có, phần tăng 0, đóng dòng (7.1) | Chặn hẳn như Q1 |

## 2. Phạm vi

### 2.1 Làm

| Đợt | Nội dung |
| --- | --- |
| P0a | Dấu vết crawl (`crawl-job-runs`, `crawl-batches`, `crawlState`, gắn video vào log và callback); màn 1, màn 2, màn 3 (chưa có nhập tay); job quét mở/đóng dòng và SLA; chọn loại lỗi, Bỏ qua, nhận xử lý; Crawl lại từng video; thông báo creator khi hết token; quyền; chống job chết lặng lẽ |
| P0b | Nhập view tay (đang chạy và đã hết hạn): xem trước, số bằng chữ, ảnh, nội suy, khoá đối soát, ghi theo đường backfill; sửa `ProcessContentCallback` (kết quả trễ, kết quả cũ, crawl thấp hơn số nhập tay); review Đúng/Sai; hoàn tác; lịch sử nhập; chặn add-statistic cho event đã hết hạn; lọc view nhập tay ở màn đối soát |
| P0c | Báo cáo email ngày, tuần, tháng |

P0a không đụng tiền, làm trước. P0b đụng thưởng, test trên bản sao dữ liệu prod ở staging.

### 2.2 Không làm

- Nhập tay hàng loạt, gom nhóm cho lỗi cả một nguồn: kỹ thuật bù bằng `backfill-daily-view`.
- Crawl lại cả event × nguồn.
- Tự từ chối video bị xoá. Job 04:30 vẫn chỉ gắn tag.
- Đổi lịch crawl, crawl thêm sau ngày kết thúc, tự crawl Instagram/Shopee.
- P1/P2 của PRD: dọn callback treo, gửi lại nhịp dài, OCR, "View giảm", công cụ điều chỉnh khi đối soát, giữ log 90 ngày.
- Lỗi có sẵn, ticket riêng: hai job hoa hồng dùng cron 5 trường chưa từng chạy (`pkg/public/schedule/schedule.go:47,50`); `ProcessTiktokUnauthorized` chỉ chạy khi không còn callback `waiting` (`schedule.go:2104-2107`); `InactiveUserTiktok` không kiểm chủ sở hữu (`pkg/public/service/user.go:3134-3164`).

## 3. Hiện trạng cần biết

### 3.1 Luồng crawl

- Mỗi job chỉ lấy event `active`, `startAt ≤ now < endAt`, cộng mission loại crawl (`pkg/public/service/schedule.go:98-116, 1560-1581`). Job lặp qua mọi event đang chạy, kể cả event không có video của nguồn đó.
- Lọc video:
  - TikTok: `status != rejected`, `totalNotFound < 3`, không có `userSocial` (`:1609-1620`).
  - TikTok đã liên kết: có `userSocial`, gom theo userSocial bằng `GetUserSocialAndContent`, aggregate này chỉ trả link (`:447-464`). userSocial `isTokenExpired` hoặc không `active` thì bỏ qua; lấy token lỗi thì `GetAccessToken` ghi `status = inactive` (`pkg/public/service/content.go:496-506`) hoặc `RenewAccessToken` ghi `expired` (`internal/service/user_social.go`). Không để dấu vết trên video (`schedule.go:479-492`).
  - YouTube, Facebook, Facebook Post, Threads: `status ∈ {approved, waiting_approved}` (`:138-146, 654-667, 781-789, 1888-1901`).
  - Facebook và Facebook Post thoát ngay khi `Facebook.IsEnable = false` (`:598, 726`).
- Gửi theo lô 10 link, mỗi lô một request async rồi nghỉ 1 giây (`:147-152, 185, 530`). `GetDataV2` chỉ trả error, không trả mã HTTP (`internal/module/social/content_catcher/client.go:107-123`).
- `InsertContentCallback(ctx, urls, requestId)` ghi mỗi link một dòng `contents-callback`: `link, request_id, status: processing, createdAt` (`schedule.go:2501-2518`).
- `crawl-request-logs` ghi mọi request: `source, urls[], traceNo, request{url, headers, body}, httpStatus, status, requestId, message, response` (cắt 4.000 ký tự), `error, durationMs, createdAt`, cùng `retryOf, retryStatus, retryCount, nextRetryAt` (`content_catcher/request_log.go:42-62`). TTL 30 ngày. Lỗi HTTP 0/429/5xx thì gửi lại tối đa 3 lần, cách 5 phút (`:24-25, 152-168`). Request đã gửi thành công thì không gửi lại.
- Đã có hàm tra log kèm callback theo `requestId` hoặc `link`: `crawlRequestLogImpl.Search` (`pkg/public/service/crawl_request_log.go:29-84`, route public `/crawl-request-logs`).
- Không có bản ghi đợt crawl; số request chỉ in stdout (`schedule.go:1603`).

### 3.2 Xử lý kết quả (`ProcessContentCallback`, phút 50)

- Webhook `/content-callback` chuyển callback sang `waiting`, ghi `information`, `receivedAt` (`pkg/public/service/content_callback.go:76-89`). Job lấy callback `waiting`, không sắp thứ tự (`schedule.go:2095`), mỗi lượt dừng sau 55 phút (`:2147`).
- Tra video theo `{link: {$in: links}}`; trùng link thì giữ video bất kỳ (`:2124-2140`).

| Trường hợp | Ghi | Vị trí |
| --- | --- | --- |
| Không tìm thấy content / event / mission / user | `failed` | `:2155-2191` |
| `statusCode = 401` lần đầu trong 24 giờ | `failed_tiktok_unauthorized` (sẽ làm mới token, gửi lại) | `:2214-2235` |
| `401` lần hai | `failed`, `userSocial.isTokenExpired = true` | `:2232` |
| `statusCode = 90` | `failed`, `totalNotFound + 1` | `:2237-2243` |
| `statusCode` khác 1 | `failed`, message nhà cung cấp | `:2212-2245` |
| Gỡ hashtag | `completed` + từ chối bài | `:2284-2290, 2415` |
| `view ≤ 0` / không có `view` | `failed` "View count is 0/empty" | `:2292-2307` |
| `ContentDAO().UpdateOne` lỗi | `continue`, callback nằm `waiting` | `:2343-2352` |
| Thành công | `$set` statistic (đè `statistic.view.total`), `totalNotFound = 0`, gỡ tag; callback `completed`; `CreateFlow(..., &callback.CreatedAt, ...)` | `:2295-2343, 2354, 2396` |

- Ngày ghi số là ngày **gửi** request. Hệ thống **không so** số mới với số đang có: số thấp hơn thì ghi phần chênh âm và đè tổng. Kết quả cũ về sau kết quả mới cũng không bị bỏ (PRD 2.3, đã kiểm code 15/12).

### 3.3 Ghi view và thưởng (`internal/service`)

- `CreateView(ctx, content, totalView, &t)` (`content_flow.go:215-248`): `Date = StartOfDayHCM(t)`, `Value = totalView − getContentTotalValue`. `getContentTotalValue` là hàm private (`:251-264`): Σ`view.value` − Σ`totalManualView` trên mọi daily. Delta chỉ đúng khi ngày ghi nằm sau mọi ngày đã có flow crawl.
- `ContentAnalyticDaily().Update(ctx, event, content, &t, mission)` (`content_analytic_daily.go:346-463`) tính lại daily ngày `t` rồi gọi thưởng statistic (không gọi với mission, `:460`). Daily `view.value` gồm cả `totalManualView` (`:433`).
- Thưởng statistic: `UpdateRewardTypeByStatisticContent` (`event_schema.go:833-919`). Ngân sách trong `processRewardForSchema` dưới `WithBudgetLock` (`:190-365`); hết ngân sách thì sinh thưởng vượt ngân sách, không chi.
- Thưởng mốc: `CheckPassSchemaTypeByViewMilestoneWithListSchema` (`event_schema.go:657-830`) đọc `user_event.statistic`, **không kiểm hạn schema**, đếm thưởng đã nhận **ngoài** khoá (`:706`), ghi ngày **hôm nay** (`:737`).
- Flow của daily `valid` quá 30 ngày chuyển sang `content-follow-backups` (`content_analytic_daily.go:196-262`).

### 3.4 Đối soát

- Thưởng và daily thành `status = completed` khi chạy đối soát (`pkg/admin/service/reconciliation_running.go:411-433`). Tính lại một ngày đã `completed` thì ghi đè số đã chi (`event_schema.go:68-100, 370-381, 516-537`).
- 3 loại: `event-reward`, `event-reward-statistic`, `event-reward-milestone` (`internal/constants/reconciliation.go:17-19`). Trạng thái: `pending`, `processing`, `processed`, `running`, `run_failed`, `completed`, `rejected`.
- Phạm vi thưởng của một bản: `date < toAt + 1 ngày`, **không có cận dưới** (`reconciliation.go:421-436`). `conditions.events` có thể rỗng (mọi event của ADV).
- Từ `processing`, bản đối soát chụp `TotalCash`; lúc `running` lệch thì cả mục bị từ chối "Số tiền thưởng không hợp lệ" (`reconciliation_running.go:352-373`).

### 3.5 `backfill-daily-view`

- Routes `POST /migration/backfill-daily-view/{plan,apply}`, apply cần `bonus.approve` và ADV trong phạm vi (`pkg/admin/router/backfill_daily_view.go:12-23`).
- Công thức (runbook §2): L = ngày daily cuối, B = Σview − Σmanual, V = view ngày chụp, N = số ngày L → ngày chụp; lũy kế ngày L+k = `B + floor((V − B) × k / N)`; ghi tới `min(ngày cuối event, ngày trước ngày chụp)`. Ngày cuối event = `StartOfDayHCM(endAt − 1s)` (`backfill_daily_view_calc.go:30-31`).
- `runApply` (`backfill_daily_view_apply.go:133-205`) lặp **theo ngày**, ngày cũ trước. Mỗi ngày D: `applyRow` (`:268-312`: `CreateView(cum, D+12h)` → `Update` → kiểm `daily.View.Value == addView` → nâng `statistic.view.total` → gắn `migrateHash`) → theo (event, user): `UpdateStatisticUserEvent` → `CheckPassSchemaByViewMilestone` → `redateMilestoneRewards` → `UpdateAnalyticEventDaily(D)`. Cuối cùng `User().UpdateStatistic`.
- Không có code hoàn tác.

### 3.6 Công cụ tay hiện có

| Công cụ | Route, quyền | Ghi vào |
| --- | --- | --- |
| crawl-info | `POST /contents/:id/crawl-info`, `content.moderate`; đồng bộ, không gửi token TikTok, chỉ khi event đang chạy (`pkg/admin/service/content.go:876-1027`) | Hôm nay |
| Cập nhật thông số | `POST /contents/:id/add-statistic`, `content.moderate`; FB, FB Reels, IG, IG Reels, Shopee, Threads; **không kiểm `endAt`** (`content.go:66-117`) | Hôm nay |
| Cộng trừ thủ công | `/content-manual-flows`, `content_manual_flow.view/edit` (`content_manual_flow.go:91-208`) | Hôm nay, `totalManualView` |

### 3.7 Nền tảng

- Khoá chạy job crawl là `sync.Mutex` + cờ bool trong process (`schedule.go:532-595`). Mọi nền tảng gọi chung path `/v1.0/partner/crawl/social` (`client.go:191`), giới hạn 120 request/phút/path.
- Mutex Redis: `NewMutex` mặc định 8 giây, `NewMutexWithExpiration` có thời hạn (`internal/module/redis/mutex.go:11-25`).
- Cron: `cron.New(cron.WithLocation(Asia/Ho_Chi_Minh), cron.WithSeconds())` (`pkg/public/schedule/schedule.go:12-13`, `pkg/admin/schedule/init.go:12-13`), không có `cron.Recover`, không kiểm lỗi `AddFunc`.
- Client Content Catcher `resty.New()` không timeout (`content_catcher/client.go:205`).
- `dbShare.UpdateOne` bỏ kết quả (`internal/module/database/mongodb/queries.go:163-166`); update có điều kiện phải gọi thẳng collection để đọc `MatchedCount`.

## 4. Dữ liệu

Tên collection theo `internal/module/database/mongodb/collection.go`: `content-follows` (bản lưu `content-follow-backups`), `content-analytic-daily`, `event-rewards`, `user-socials`, `reconciliation`, `contents-callback`, `crawl-request-logs`.

### 4.1 Nguồn crawl (`jobSource`)

| `source` của video (`internal/constants/content.go:3-14`) | `jobSource` |
| --- | --- |
| `tiktok`, không có `userSocial` | `tiktok` |
| `tiktok`, có `userSocial` | `tiktok_self` |
| `youtube`, `youtube_shorts` (chung request) | `youtube` |
| `facebook`, `facebook_reels` (chung request) | `facebook` |
| `facebook_post` | `facebook_post` |
| `threads` | `threads` |
| `instagram`, `instagram_reels`, `shopee` | không có (không tự crawl) |

`crawl-job-runs`, `crawl-batches`, màn 1, màn 2 dùng `jobSource`. Màn 3 và bộ lọc dùng `source` của video. Màn 1 có hai dòng TikTok: "TikTok" và "TikTok (đã liên kết)".

### 4.2 Trường thêm vào collection có sẵn

**`contents.crawlState`**:

| Trường | Ghi khi |
| --- | --- |
| `lastRequestedAt` | Gửi request (job, gửi lại, Crawl lại) |
| `lastSkippedAt`, `lastSkippedReason` | Job bỏ qua video không gửi (`token_expired`) |
| `lastSuccessRequestAt` | Giờ gửi của kết quả đã ghi số. `$max` |
| `lastSuccessAt` | Giờ xử lý kết quả thành công |
| `lastSuccessDate` | Đầu ngày HCM của `lastSuccessRequestAt`. `$max` |
| `lastViewDate` | Ngày gần nhất có view, từ crawl hoặc nhập tay (L của PRD). `$max` |
| `lastErrorReason`, `lastErrorMessage`, `lastErrorAt` | Lỗi gần nhất (mã ở 4.4) |
| `manualFloor`, `manualFloorEntry` | Số nhập tay gần nhất và bản ghi tương ứng. Crawl trả số thấp hơn `manualFloor` thì không ghi (7.4). Xoá khi crawl đạt hoặc vượt `manualFloor`, hoặc khi hoàn tác |
| `creatorDataError` | Vận hành chọn loại "Lỗi dữ liệu creator". Xoá khi crawl thành công lần sau |

**`contents-callback`** thêm `content`, `event`, `mission`, `jobSource`, `batch`, `monitorFlaggedAt`. Có `content` thì `ProcessContentCallback` dùng nó; dòng cũ thì tra theo `link`.

**`crawl-request-logs`** thêm `monitorBatch`, `monitorJobSource`, `monitorEvent`, `monitorMission`, `monitorKind` (`scheduled` / `recrawl`), `monitorContents[]` (`{link, content}`). Giữ nguyên `source` có sẵn (job gửi lại đọc nó để gửi lên gateway, `client.go:152`).

**`content-analytic-daily`** thêm `manualViewEntry`.

**`content-follows`** thêm `migrateHash`, `fromManualViewEntry`.

**`event-rewards`** thêm `fromManualViewEntry`, dùng chung `migrateHash` = `_id` bản ghi nhập tay (cả thưởng mốc bị dời ngày).

**`user-socials`** thêm `tokenExpiredNotifiedAt`. Xoá ở mọi nhánh creator kết nối lại (`pkg/public/service/user.go:511-533, 1617`).

### 4.3 Collection mới

**`crawl-job-runs`**: một dòng cho một lần chạy job. `jobSource, slotAt` (giờ dự kiến), `startedAt, finishedAt, eventsTotal, status ∈ running / finished / not_run / stuck`. Job quét (5.2) ghi `not_run` khi quá giờ dự kiến 30 phút mà job chưa chạy, `stuck` khi chạy quá 180 phút chưa xong.

**`crawl-batches`**: một dòng cho một event/mission × `jobSource` **có ít nhất một video** trong lần chạy.

| Trường | Ghi chú |
| --- | --- |
| `jobRun`, `jobSource`, `event` / `mission`, `partner`, `kind` (`scheduled` / `recrawl`) | |
| `startedAt`, `finishedAt` | |
| `totalContents`, `sentLinks`, `sendFailedLinks`, `skippedLinks` | Theo số link. `skippedLinks`: video không gửi vì token |
| `succeeded`, `failed`, `failedExcluded`, `retryExhaustedLinks`, `timedOutLinks` | `$inc` khi xử lý kết quả / hết lượt gửi lại / chờ quá 2 giờ. Video `creatorDataError` đếm vào `failedExcluded`. Gửi lại thành công thì `sentLinks + n` |
| `status`, `evaluatedAt` | `normal / warning / incident`, đánh giá ở 5.2 |

**`crawl-missing-days`** (màn 3): một dòng cho một video × một ngày thiếu.

| Trường | Ghi chú |
| --- | --- |
| `content`, `date` (đầu ngày HCM), `event` / `mission`, `eventEndAt`, `partner`, `source`, `jobSource`, `user`, `userSocial` | Unique `{content, date}` |
| `reason` | Mã ở 4.4, lấy lỗi gần nhất của ngày |
| `slaAt`, `slaKind` | `slaKind = next_crawl` (event còn chạy ngày D+1) hoặc `before_reconciliation` (D là ngày kết thúc) (5.3) |
| `overdue`, `overdueAt` | |
| `incident` | Cặp event × jobSource đang Sự cố lúc mở dòng (lọc ẩn mặc định) |
| `status` | `open`, `in_progress`, `waiting_creator`, `done`, `skipped`, `closed` |
| `errorKind`, `errorType` | `errorKind ∈ crawl / creator_data / rỗng`; `errorType ∈ deleted / private / not_exist / wrong_link / still_visible` |
| `closedReasonCode` | `has_view` (crawl thành công trong D), `manual_view`, `missed_crawl` (crawl thành công sau D), `missed_reconciled`, `missed_30d`, `rejected`, `resolved`, `skipped` |
| `missed` | `true` khi đóng bằng `missed_*` (chỉ số "số ngày bị lỡ") |
| `assignee`, `assignedAt`, `note`, `photos[]`, `manualViewEntry`, `openedAt`, `closedAt` | |

Lịch sử thay đổi loại lỗi, trạng thái, người xử lý ghi vào **`crawl-monitor-histories`**: `missingDay, content, staff, action, before, after, note, createdAt`.

**`crawl-recrawl-requests`**: tách theo (event|mission, jobSource) lúc ghi. `contents[], sentContents[], event, mission, jobSource, requestedBy, status ∈ pending / sending / sent / failed, batch, sendingAt, createdAt, sentAt, error`. `sending` quá 15 phút thì về `pending` và gửi tiếp phần chưa gửi.

**`manual-view-entries`**:

| Trường | Ghi chú |
| --- | --- |
| `content`, `event` / `mission`, `partner`, `user` | |
| `totalView`, `readAt`, `photos[]` | V, giờ đọc (theo giờ chụp ảnh), ảnh ≥ 1 |
| `baseView`, `lastViewDate` | B và L lúc lưu |
| `days[]` | `{date, addView, cumView}` các ngày được ghi |
| `droppedDays[]` | `{date, reason}` ngày nằm trong khoảng nhưng không ghi (ngoài event, khoá đối soát, quá 30 ngày) |
| `status` | `applying`, `applied`, `failed`, `reverted` |
| `lowerCrawl`, `lowerCrawlAt` | Lượt crawl sau thấp hơn số nhập (7.4) |
| `rounded` | Số nhập là số làm tròn của nền tảng, lưu bằng B (7.1 #3) |
| `reviewStatus`, `reviewedBy`, `reviewedAt`, `reviewNote` | `pending / correct / wrong` |
| `createdBy`, `appliedAt`, `revertedBy`, `revertedAt`, `error`, `heartbeatAt`, `lastWrittenDay` | |

**`crawl-report-logs`**: `kind, periodKey, status ∈ sending / sent / failed / skipped, attempts, error, metrics, sentAt`. Unique `{kind, periodKey}`.

**`crawl-monitor-config`**: một document, seed khi lên prod, sửa qua API migration.

| Khoá | Seed |
| --- | --- |
| `warnFailRate`, `incidentFailRate`, `minFailedLinks` | 0.05, 0.30, 10 (event ít video lỗi 1 link không thành Sự cố) |
| `dueDaysAfterEnd` | 2 (hạn SLA của dòng ngày kết thúc event, 5.3) |
| `targetUpdatedRate` | 0.98 |
| `callbackTimeoutMinutes`, `notRunAfterMinutes`, `stuckAfterMinutes` | 120, 30, 180 |
| `schedules` | Giờ dự kiến theo jobSource: facebook 04:00/16:00, threads 05:30/17:30, youtube 07:00/19:00, facebook_post 08:30/20:30, tiktok_self 10:00/22:00, tiktok 11:30/23:30 (khớp `pkg/public/schedule/schedule.go:23-38`) |
| `disabledJobSources` | Public service ghi lúc khởi động theo ENV (`Facebook.IsEnable = false` → facebook, facebook_post) |
| `overdueHighlightHours` | 48 (tô đỏ dòng chưa có view quá 48 giờ) |

### 4.4 Mã lý do (màn 3)

| Mã | Lý do PRD | Điều kiện |
| --- | --- | --- |
| `token_expired` | Token TikTok hết hạn | userSocial `isTokenExpired = true` hoặc `status ∈ {inactive, expired}`; video bị job bỏ qua |
| `not_found` | Không tìm thấy video | `statusCode = 90`. Gồm video TikTok `totalNotFound ≥ 3` đã ngừng crawl |
| `zero_view` | View = 0 hoặc trống | Callback `failed` "View count is 0/empty" |
| `provider_error` | Lỗi nhà cung cấp | `statusCode ∉ {1, 401, 90}`; hoặc chờ quá 2 giờ chưa có kết quả |
| `not_sent` | Không gửi được | Gửi thất bại hết lượt; hoặc không có request nào cho video trong đợt (job không chạy, dừng giữa chừng) |

Màn 3 gồm cả video TikTok `totalNotFound ≥ 3` (đã ngừng crawl) với lý do `not_found`, theo quy tắc Video bị xoá của PRD, dù chúng không thuộc "video đang theo dõi" của màn 1.

## 5. Phát hiện lỗi

### 5.1 Điểm ghi dấu vết

| Điểm | Thêm |
| --- | --- |
| Đầu mỗi job crawl | Tạo `crawl-job-runs` (`slotAt` = giờ dự kiến gần nhất) |
| Mỗi event/mission có ≥ 1 video của nguồn | Tạo / đóng `crawl-batches`. Không có video thì không tạo |
| Job TikTok self | Đổi `GetUserSocialAndContent` sang `$push {_id, link}` để có id video. userSocial bị bỏ qua vì token → `skippedLinks + n`, `crawlState.lastSkippedAt/Reason` |
| Gửi request | `GetDataV2` trả thêm mã HTTP. Ghi `monitor*` vào request log, không đụng `source`. `InsertContentCallback` ghi `content, event, mission, jobSource, batch`. `crawlState.lastRequestedAt` |
| Gửi lỗi không gửi lại được, hoặc gửi lại hết lượt | `sendFailedLinks` / `retryExhaustedLinks + n`; `crawlState` lỗi `not_sent` |
| `crawlTiktokForUserSocial` (gửi lại sau 401) | Nhận danh sách `{content, link}` từ `callback.content`, dùng lại `batch` của callback 401 gốc |
| `ProcessContentCallback` | Cập nhật `crawlState` và bộ đếm batch theo bảng 3.2 và các chốt ở 7.4 |
| Ba chỗ phát hiện token hết hạn (`schedule.go:2232`, `GetAccessToken`, `RenewAccessToken`) | `crawlState` lỗi `token_expired` cho video của userSocial; gửi thông báo (mục 8) |
| `crawl-info`, `add-statistic` ghi flow | `MarkSuccess` (ngày = hôm nay) |

Gom vào package mới `internal/service/crawl_monitor`: `MarkRequested`, `MarkSkipped`, `MarkSuccess`, `MarkFailure`, `OpenMissingDay`, `CloseMissingDays`. Job chỉ gọi hàm.

### 5.2 Màn 1 Thống kê

- Dòng: event/mission đang chạy × `jobSource` có ≥ 1 video đang theo dõi; bỏ `disabledJobSources`.
- Đợt gần nhất, gửi / thành công / lỗi / đang chờ, gửi lại hết lượt: batch `scheduled` mới nhất. Chờ callback lâu nhất: callback `processing` của batch.
- % cập nhật 24 giờ = video đang theo dõi có `lastSuccessAt ≥ now − 24h` / video đang theo dõi; bỏ `creatorDataError` và video tạo sau đợt theo lịch gần nhất.
- Tỉ lệ lỗi đợt = `(failed + sendFailedLinks + retryExhaustedLinks + timedOutLinks) / (totalContents − skippedLinks − failedExcluded)`.
- Video chưa có view hôm nay: đếm `crawl-missing-days` mở của cặp, `date = hôm nay`.
- Trạng thái (job quét 5.2 đánh giá batch khi đã gửi xong, hết log gửi lại đang chờ, và qua `finishedAt + 2h`; ca không gửi được gì thì đánh giá ngay khi hết log chờ):
  - Cần chú ý: tỉ lệ lỗi ≥ 5% hoặc % cập nhật < 98%.
  - Sự cố: tỉ lệ lỗi ≥ 30% và số link lỗi ≥ `minFailedLinks`; dòng `not_run` / `stuck`; hoặc có video phải gửi mà `sentLinks = 0`.
  - Batch mới nhất chưa đánh giá thì hiện trạng thái batch đã đánh giá gần nhất, kèm nhãn "Đang chạy".
- Bấm dòng → màn 2 lọc theo `monitorBatch`.
- Một hàm chung `pairStatus(event, jobSource, at)` cho màn 1, badge menu, job quét và báo cáo.

**Job quét**: cron admin mỗi 10 phút, khoá Redis. Làm lần lượt: ghi `not_run` / `stuck`; đánh dấu callback chờ quá 2 giờ (`monitorFlaggedAt`, `timedOutLinks + 1`); đánh giá batch; mở và đóng dòng màn 3 (5.3); cập nhật `overdue`.

### 5.3 Màn 3: mở, đóng, SLA

**Mở dòng video × ngày D** (D = hôm nay, và hôm qua để bắt đợt cuối ngày). Đủ cả hai điều kiện (PRD "Khi nào vào danh sách"):

1. Đã qua ít nhất một đợt của ngày D cho `jobSource` của video. Nghĩa là có một trong các trường hợp sau:
   - Batch `scheduled` của cặp bắt đầu trong ngày D, và video đó đã có kết quả lỗi được xử lý.
   - Video bị bỏ không gửi trong batch đó (`lastSkippedAt` trong batch).
   - Request của video chờ quá 2 giờ.
   - Có dòng `not_run` / `stuck` cho đợt của ngày D.
2. `crawlState.lastViewDate < D`: chưa có lượt crawl thành công cho D và chưa nhập tay cho D.

Video được tạo sau batch đó thì chưa xét. Request chờ chưa tới 2 giờ thì chưa mở. `reason` lấy từ `crawlState.lastErrorReason` / `lastSkippedReason` (4.4). Cặp đang Sự cố thì vẫn mở dòng, gắn `incident = true`; màn 3 mặc định ẩn các dòng này, vận hành báo kỹ thuật.

**Không mở**: Instagram, Shopee; video bị từ chối; `jobSource` trong `disabledJobSources`.

**Đóng dòng**:

| Sự kiện | `closedReasonCode` | `missed` |
| --- | --- | --- |
| Crawl thành công có ngày ghi số = D, kể cả lượt thấp hơn `manualFloor` (7.4 chốt 3) | `has_view` | không |
| Lượt nhập tay đã ghi phủ ngày D | `manual_view` (trạng thái Đã xử lý) | không |
| Vận hành Bỏ qua | `skipped` | không |
| Vận hành chọn Lỗi dữ liệu creator | giữ mở, `status = waiting_creator`, không tính chỉ số | — |
| Crawl thành công có ngày ghi số > D | `missed_crawl` | có (nếu chưa nhập tay) |
| Ngày D bị khoá đối soát (7.5) | `missed_reconciled` | có |
| D quá 30 ngày | `missed_30d` | có |
| Bài bị từ chối (gọi trong nhánh `StatusRejected` của `Content().ActionAfterWhenChangeStatus`, `internal/service/content.go`) | `rejected` | không |

**SLA** (PRD mục SLA):

- Event còn chạy ngày D+1: `slaAt` = giờ đợt crawl đầu tiên của ngày D+1 theo `schedules` của `jobSource` (facebook 04:00, threads 05:30, youtube 07:00, facebook_post 08:30, tiktok_self 10:00, tiktok 11:30). `slaKind = next_crawl`.
- D là ngày kết thúc (`D = StartOfDayHCM(endAt − 1s)`), hoặc đợt đầu của D+1 không còn chạy: `slaAt = D + (dueDaysAfterEnd + 1) ngày` (hết ngày D+2 khi cấu hình 2), `slaKind = before_reconciliation`, màn hình hiện hạn kèm "và trước khi lấy danh sách đối soát". Dòng vẫn xếp theo `slaAt`, có cờ Quá hạn; khoá đối soát trước hạn thì đóng `missed_reconciled`. Tạo đối soát khi còn dòng mở: 7.5.
- `now > slaAt` và dòng chưa đóng → `overdue = true`, ghi `overdueAt` lần đầu; **không** đóng (PRD, đã chốt 14/12).
- Danh sách mặc định xếp `slaAt` tăng dần, đổi được sang xếp theo `lastSuccessAt` cũ nhất. Dòng chưa có view quá `overdueHighlightHours` thì tô đỏ.

Ví dụ AC4: Facebook đợt 04:00 ngày 02/12 lỗi → 04:50 kết quả được xử lý → job quét mở dòng × 02/12, `slaAt = 03/12 04:00`. AC6: TikTok 11:30 lỗi, 23:30 thành công → 03/12 00:50 xử lý xong, ngày ghi số 02/12 → đóng `has_view`. AC11: dòng × 02/12 chưa xử lý, 03/12 04:00 crawl thành công → đóng `missed_crawl`, `missed = true`.

### 5.4 Màn 2 Danh sách request

- Cấp request: `crawl-request-logs` (30 ngày). Hiện giờ gửi, `monitorJobSource`, `monitorKind`, số link, `httpStatus` / `status`, `retryStatus`, `retryCount`, lỗi khi gửi. Lọc theo thời gian, nguồn, trạng thái, event (`monitorEvent`), video (`monitorContents.content`), đợt (`monitorBatch`).
- Cấp link: `contents-callback` theo `request_id` (3 tháng). Trạng thái hiển thị: `completed` → Thành công; `failed*` → Lỗi; `processing` / `waiting` → Đang chờ; `processing` có `createdAt < now − 2h` → Quá 2 giờ chưa có kết quả. Hiện view, mã lỗi (`information.statusCode`), `description`.
- Dùng lại `crawlRequestLogImpl.Search` (`pkg/public/service/crawl_request_log.go:29-84`), chuyển phần lõi vào `internal/service` để admin gọi.
- **Che bí mật** trước khi trả: trong `request.headers`, `request.body`, `response` thay giá trị các khoá `authorization`, `x-api-key`, `api_key`, `apikey`, `token`, `access_token`, `accessToken`, `secret` (không phân biệt hoa thường, cả trong JSON lồng) bằng `***`.
- "Hệ thống không gửi": video của batch có `lastSkippedAt` trong batch, hoặc có `not_run` / `stuck` cho đợt; hiện ở chi tiết batch.

## 6. Crawl lại

- Ở màn 3, chọn một hoặc nhiều dòng của event đang chạy → `POST /crawl-monitor/recrawl {missingDayIds[]}`. Event đã kết thúc thì bỏ từng dòng với mã `event_ended`. Không có Crawl lại cả event × nguồn.
- **Chỉ dòng có `date` = hôm nay (HCM).** Kết quả ghi vào ngày gửi request; Crawl lại dòng của ngày trước sẽ ghi vào hôm nay và lượt thành công đó đóng dòng cũ thành lỡ ngày (`missed_crawl`). Dòng ngày trước bị bỏ với mã `past_day`; FE khoá nút, tooltip "Crawl lại bây giờ sẽ ghi vào hôm nay, ngày DD/MM sẽ mất. Hãy nhập tay". (Đề xuất, chờ PO)
- Ghi `crawl-recrawl-requests` `pending`, tách theo (event, jobSource). Trả "Đã xếp hàng".
- Cron public mỗi phút `ProcessRecrawlRequests` (khoá Redis có thời hạn):
  - Chỉ chạy khi các cờ job crawl gốc và `isRunRetryCrawlRequest` đều tắt. Thêm `isRunRecrawl` vào `crawlerRunFlags`.
  - Lúc gửi lọc lại như job theo lịch (event còn hạn, trạng thái bài, `totalNotFound`, userSocial `active`). Event đã hết hạn → `failed` `event_ended`.
  - Mỗi lượt tối đa 50 request; gửi như job (lô 10, async, nghỉ 1 giây), batch `kind = recrawl`, cập nhật `sentContents`.
- Kết quả xử lý ở phút 50 như mọi callback; batch `recrawl` không dùng để đánh giá trạng thái màn 1.

## 7. Nhập view tay

### 7.1 Điều kiện

Kiểm khi xem trước, và kiểm lại khi lưu (trong khoá Redis theo event `manual-view:event:<id>`, mission `manual-view:mission:<id>`):

1. Video có ít nhất một dòng màn 3 đang mở (PRD "Video được nhập"). Event đang chạy hoặc đã hết hạn đều được (AC16, AC20). Ngoại lệ Instagram, Shopee: tra content theo link, không cần dòng màn 3 (đề xuất, review anh Vĩnh 18/12 ý 5).
2. Video không bị từ chối.
3. `totalView ≥ B` (Q1 đề xuất; AC23 `below_base`). Ngoại lệ số làm tròn (đề xuất, chờ PO): form có ô "Số trên nền tảng bị làm tròn" (vd 1,2K); khi bật và `B − totalView <` đơn vị làm tròn (100 với K một chữ số thập phân, 100.000 với M) thì lưu với `V = B`: mọi ngày ghi phần tăng 0, các dòng màn 3 đóng `manual_view`, bản ghi có `rounded = true`. Ngoài biên vẫn `below_base`.
4. Có ít nhất 1 ảnh (AC25); `readAt ≤ now`.
5. Không có request của video đang chờ (`processing` hoặc `waiting`, `createdAt > now − 2h`) cho ngày nằm trong khoảng ghi (AC22): trả mã `pending_callback` kèm giờ gửi; FE hiện "Đang chờ kết quả lượt crawl HH:MM".
6. Có ít nhất một ngày ghi được sau khi trừ ngày bị bỏ (7.2).
7. Quyền `crawl_monitor.manual_view`, ADV trong phạm vi (AC36); dòng không bị người khác nhận.

### 7.2 Nội suy

- L = `crawlState.lastViewDate` (chưa có thì ngày trước `max(ngày đăng, ngày gửi bài)`, B = 0, như backfill). B = `ContentFlow().GetTotalView(ctx, contentId)` (hàm mới, export `getContentTotalValue(..., ContentFlowTypeView)`).
- R = `StartOfDayHCM(readAt)`. N = R − L (ngày). Với k = 1..N: `cum_k = B + floor((V − B) × k / N)`; ngày R nhận `cum_N = V`.
- Ghi các ngày `L+1 … min(R, E_end)`; E_end = `StartOfDayHCM(endAt − 1s)`. Ngày sau E_end bỏ (`droppedDays`, `after_event`).
- Ngày bị khoá đối soát (7.5) hoặc quá 30 ngày: không ghi (`droppedDays`, `reconciled` / `older_than_30d`). Vì khoá đối soát không có cận dưới, các ngày bị khoá luôn là một đoạn liền ngay sau L. Ngày ghi được đầu tiên ghi `addView = cum_k − cum_(k−1)`, tức chỉ phần của chính nó; phần của các ngày bị bỏ không dồn vào (Q2 đề xuất). Hệ quả: tổng ghi nhận thấp hơn V đúng phần bị bỏ; event còn chạy thì phần này quay lại ở lượt crawl kế tiếp.
- Khi ghi, `CreateView` nhận `tổng đã ghi hiện tại + addView` (không phải `cum_k`), để ngày sau đoạn bị bỏ chỉ nhận phần của chính nó. Không có đoạn bị bỏ thì hai cách cho cùng kết quả.
- N = 0 (ngày đọc trùng L) hoặc không còn ngày ghi được → lỗi `no_writable_day`.
- Ngày đọc R (thường là hôm nay khi event đang chạy) cũng được ghi dù chưa có dòng màn 3 (PRD T2: 03/12 ghi 500).
- Xem trước trả `days[]` và `droppedDays[]` (AC20: "xem trước hiện rõ phần bị bỏ").

### 7.3 Ghi số

Tách từ `backfill-daily-view` hai hàm dùng chung, giữ vòng lặp theo ngày của `runApply`:
- `WriteViewDay(content, event|mission, day, cumView, addView, tag)`: phần `applyRow`.
- `AfterViewDay(event, users, day, tag, milestoneSchemas)`: `UpdateStatisticUserEvent` → kiểm mốc với `milestoneSchemas` → dời thưởng mốc vừa sinh về D → `UpdateAnalyticEventDaily(D)`. Backfill truyền mọi schema active như hiện nay; nhập tay truyền schema mốc có `[startAt, endAt]` chứa D.

Trình tự (goroutine, giữ khoá event, `heartbeatAt` mỗi ngày và mỗi lần chờ khoá; chờ khoá tối đa 10 phút):

1. Ghi bản ghi `applying`. Tính lại L, B; lệch `baseView` thì `failed`.
2. Từng ngày, cũ trước: `t = D + 12h` → `CreateView(tổng đã ghi + addView, &t)` → `Update` (mission: `Update(nil, content, &t, mission)`, không thưởng) → gắn `daily.manualViewEntry`, `migrateHash` cho flow và thưởng statistic của ngày → kiểm `daily.View.Value − daily.TotalManualView == addView` → event: `AfterViewDay`.
3. Kiểm tổng: `Σview − Σmanual == B + Σ addView`; lệch → `failed` "Lệch tổng".
4. `statistic.view.total = V` (nếu lớn hơn); `point.total` chỉ với event. `User().UpdateStatistic`.
5. `crawlState`: `lastViewDate = $max(ngày ghi cuối)`, `manualFloor = V`, `manualFloorEntry = entry`.
6. `applied`. Đóng các dòng màn 3 của những ngày đã ghi (`manual_view`), và của những ngày bị bỏ (`missed_reconciled` / `missed_30d`). Ghi lịch sử.

Đếm lại thưởng mốc đã nhận **bên trong** `WithBudgetLock` trước khi ghi (`event_schema.go:706-729`), tránh chi trùng khi đường khác (Cộng trừ thủ công, callback) kiểm mốc cùng lúc. Sửa này áp dụng cho mọi đường.

Ngân sách hết: thưởng vượt ngân sách sinh như hiện nay (AC35). Mốc thưởng đã hết hạn: lọc schema theo D ở trên, nên ngày D ngoài hạn schema không sinh mốc. Đây là hành vi cần dev xác nhận theo PRD; test ở 11.5.

### 7.4 Sửa `ProcessContentCallback` (P0b)

Thêm ba chốt, đặt sau khi lọc view ≤ 0 (`schedule.go:2292-2307`) và **trước** `ContentDAO().UpdateOne` (`:2343`). Với video của event/mission có bản ghi nhập tay đang `applying`, lấy cùng khoá `manual-view:event|mission:<id>` (chờ tối đa 30 giây, không được thì để lượt sau).

1. **Kết quả trễ cho ngày đã nhập tay** (AC21): có bản ghi `applying` / `applied` mà `callback.CreatedAt < entry.createdAt` và ngày của `callback.CreatedAt ≤` ngày ghi cuối của bản ghi → không ghi; callback `completed`, `description = skipped_manual_day`.
2. **Kết quả cũ về sau kết quả mới**: `callback.CreatedAt < crawlState.lastSuccessRequestAt` → không ghi; `description = skipped_stale_result`. Thay đổi hành vi cho mọi event (chặn delta âm), ghi vào release note.
3. **Crawl thấp hơn số nhập tay** (AC18): `crawlState.manualFloor` có giá trị và view mới `< manualFloor` → không ghi phần chênh, không đè `statistic.view.total`; callback `completed`, `description = below_manual_floor`; bản ghi nhập tay `lowerCrawl = true` (vào danh sách cần review). Lượt này vẫn là lượt crawl thành công (PRD "Có view trong ngày"): `MarkSuccess` (`lastSuccessRequestAt`, `lastSuccessDate`, `lastViewDate` = `$max` ngày gửi), đóng dòng × ngày đó `has_view`; không ghi flow, giữ `manualFloor`. Không có bước này thì job quét mở lại dòng mỗi ngày tới khi view thật vượt số nhập (review anh Vĩnh 18/12 ý 1). AC mới: như AC18, ngày 03/12 crawl 10.500 → 03/12 không vào màn 3. View mới `≥ manualFloor` → ghi bình thường (delta tính từ số nhập tay, AC17), xoá `manualFloor`.

Kết quả bị bỏ ở cả ba chốt vẫn giữ trong `contents-callback` (3 tháng) làm lịch sử và hiện ở màn 2.

### 7.5 Khoá đối soát

```
db.reconciliation.find({
  "partner": event.partner,
  "$or": [{"conditions.events": eventId}, {"conditions.events": {$exists: false}}, {"conditions.events": {$size: 0}}],
  "type": {$in: ["event-reward", "event-reward-statistic", "event-reward-milestone"]},
  "status": {$ne: "rejected"},
  "conditions.toAt": {$gte: startOfDayHCM(D)}
})
```

Có kết quả → ngày D bị khoá (AC30). Bản `rejected` không khoá (AC31). Thêm: ngày D có `event-rewards` hoặc daily `status = completed` → khoá. Mission: không có loại đối soát mission, chỉ áp điều kiện thưởng `completed` và 30 ngày.

**Cảnh báo khi tạo đối soát** (review anh Vĩnh 18/12 ý 2): API tạo bản đối soát loại `event-reward*` đếm `crawl-missing-days` đang mở của các event trong điều kiện, `date ≤ conditions.toAt`. Có dòng thì trả 409 `crawl_missing_open` kèm số dòng theo event; FE hỏi xác nhận rồi gửi lại với `confirmCrawlMissing = true`. Không chặn cứng. Ghi người xác nhận vào lịch sử bản đối soát.

### 7.6 Review và hoàn tác

- Review (`bonus.approve`): `POST /manual-view/:id/review {result: correct|wrong, note}`. Danh sách cần review: `reviewStatus = pending` hoặc `lowerCrawl = true`.
- Hoàn tác (`bonus.approve`, AC32): chỉ khi mọi ngày trong `days[]` chưa bị khoá (7.5) **và chưa có lượt crawl ghi số sau lượt nhập** (có flow view của content không mang `migrateHash` nhập tay, ghi sau `entry.appliedAt` → `crawl_after_entry`; lượt bị bỏ ở 7.4 không ghi flow nên không tính). Sau thời điểm đó số đã ăn vào các ngày sau và `manualFloor`, không trả về "như trước" được; sai đã chi thì vận hành chịu (PO 14/12). AC32 sửa theo. Goroutine trong khoá event:
  1. Xoá flow `migrateHash = entry._id`; với từng ngày, cũ trước: `Update` lại daily (thưởng statistic tự tính lại), xoá `daily.manualViewEntry`.
  2. Xoá thưởng mốc `migrateHash = entry._id` chưa `completed`; `UpdateStatisticUserEvent`, `UpdateAnalyticEventDaily(D)`, `User().UpdateStatistic`.
  3. `statistic.view.total = GetTotalView()`. `crawlState.lastViewDate` tính lại từ daily; xoá `manualFloor` nếu trỏ tới bản ghi này.
  4. `reverted`. Mở lại dòng màn 3 cho các ngày vừa mất view nếu còn trong hạn.

### 7.7 Việc khác của P0b

- Chặn `add-statistic` khi event/mission đã hết hạn (AC33): `AddStatisticForContent` (`pkg/admin/service/content.go:66`) trả mã `event_ended` (FE: "Event đã kết thúc, dùng Nhập view tay").
- Màn đối soát: lúc gom dòng (`ProcessingContent` / `ProcessingMilestone`) ghi `hasManualView`, `manualViewEntry` lên `reconciliation-items` từ thưởng có `fromManualViewEntry`; thêm bộ lọc và cột xuất.

## 8. Thông báo creator khi token hết hạn

- Gửi ở ba chỗ hệ thống phát hiện hết hạn (`schedule.go:2232`; `GetAccessToken` ghi `inactive`; `RenewAccessToken` ghi `expired`). Không gửi ở `InactiveUserTiktok`.
- Chống trùng: update có điều kiện `tokenExpiredNotifiedAt` không tồn tại, đọc `MatchedCount` = 1 mới `Notification().Push`.
- Type mới `crawl_tiktok_token_expired` (`internal/constants/notification.go`). Trong `internal/service/notification.go`: `notificationGetActionByType` thêm case `open_self_page`, `Value = "/lien-ket-tai-khoan"` (`creator-app/config/routes.ts:72-75`); `GetAppResponse` thêm type vào switch `ClickAction` (`:189-197`); `Options` khác nil (`:138, 164, 203`).
- Nội dung: `Title = "Tài khoản TikTok cần kết nối lại"`, `Message = "Tài khoản TikTok @<username> đã hết hạn kết nối nên view không được cập nhật. Kết nối lại để không mất view và thưởng."`, `Text = "Kết nối lại"`. `Partner` trống. Không email (AC13).

## 9. Phân quyền

| Mã | Cho phép |
| --- | --- |
| `crawl_monitor.view` | Xem 3 màn, lịch sử nhập tay, badge |
| `crawl_monitor.process` | Crawl lại, nhận xử lý, chọn loại lỗi, Bỏ qua |
| `crawl_monitor.manual_view` | Xem trước và lưu nhập tay. `Money = true` |
| `bonus.approve` (có sẵn) | Review Đúng/Sai, hoàn tác lượt nhập |

Việc phải làm:
- `internal/constants/permission.go`: hằng + `PermissionDef`. `permission_docs.go`: mục cho 3 mã; `manual_view` có Notes "Liên quan tiền" và `nhóm "Tạo khoản tiền"`, đưa vào `PermissionMakerCodes`.
- `pkg/admin/router/routeauth/registry_routes.go`: gắn route. API danh sách và đếm ép `partner ∈ StaffInfo.Partners` (`AssignPartnerFilter`, AC14); route `/:id` dùng guard phạm vi ADV.
- Role: `admin` có cả 3; `tech_support` có `crawl_monitor.view` (tự suy qua `viewPermissionsExcept`); role vận hành: `view` → ops_manager, ops_content, ops_performance; `process`, `manual_view` → ops_manager, ops_content.
- Migration RBAC (`pkg/admin/server/initialize/rbac_migrations.go`): lấy dấu kế tiếp sau mọi dấu đã có trên develop lúc merge (hiện `rbac-v8`, sau MCN `v6`, `v7`), Grant đúng như trên, đồng thời sửa SeedRoles. Cộng 3 vào số mã ghi cứng trong `permission_test.go`, `permission_roles_test.go`; cập nhật golden (`go test ./pkg/admin/router -run Golden -update`).
- FE: 3 mã vào `PERMISSION_CODES` (`admin/src/utils/permission.ts:12`). Khoá gộp `menu.crawlMonitor = can('crawl_monitor.view') || can('bonus.approve')`.

## 10. Không để job chết lặng lẽ

- `resty.New().SetTimeout(30 * time.Second)` (`content_catcher/client.go:205`).
- Giữ `cron.WithLocation(l)`, thêm `cron.WithChain(cron.Recover(cron.DefaultLogger))` ở public và admin.
- Kiểm lỗi `AddFunc`, log job không đăng ký được (không sửa hai job hoa hồng).

## 11. API, màn hình, cron, triển khai

### 11.1 API admin (`/api/admin`)

| Method, path | Quyền | Ghi chú |
| --- | --- | --- |
| `GET /crawl-monitor/stats` | `view` | Màn 1. Lọc thời gian, nguồn, event, ADV, trạng thái |
| `GET /crawl-monitor/summary` | `view` | Badge: số cặp Sự cố, số dòng màn 3 sắp tới hạn (trong 3 giờ) |
| `GET /crawl-monitor/requests` | `view` | Màn 2 cấp request. Lọc thời gian, nguồn, trạng thái, event, video, `batch` |
| `GET /crawl-monitor/requests/:requestId` | `view` | Cấp link: callback của request, đã che bí mật |
| `GET /crawl-monitor/missing-days` | `view` | Màn 3. Lọc nguồn, event, ADV, lý do, trạng thái, `incident`, chưa có view > 24h / 48h; xếp `sla` hoặc `lastView` |
| `GET /crawl-monitor/missing-days/:id` | `view` | Chi tiết, lịch sử, callback gần nhất |
| `POST /crawl-monitor/missing-days/:id/claim` | `process` | `assignee` trống hoặc là mình → `in_progress`; ngược lại 409 `claimed_by_other` kèm tên người nhận |
| `PATCH /crawl-monitor/missing-days/:id` | `process` | `errorType`, ghi chú, ảnh. `private`, `not_exist`, `wrong_link`, `deleted` → `creator_data`, `waiting_creator`, `crawlState.creatorDataError` (AC15) |
| `POST /crawl-monitor/missing-days/:id/skip` | `process` | Bỏ qua, ghi chú |
| `POST /crawl-monitor/recrawl` | `process` | `{missingDayIds[]}` → `{queued, skipped[{id, reason}]}` |
| `POST /crawl-monitor/manual-view/preview` | `manual_view` | `{content \| link, totalView, readAt, rounded}` → `{baseView, lastViewDate, readDate, days[], droppedDays[], amountInWords, errors[]}` |
| `POST /crawl-monitor/manual-view` | `manual_view` | `{content \| link, totalView, readAt, rounded, photos[]}` → `{entry: {_id, status: "applying"}}`; FE hỏi lại tới `applied` / `failed` |
| `GET /crawl-monitor/manual-view` | `view` hoặc `bonus.approve` | Lịch sử nhập tay (AC37), lọc `reviewStatus`, `lowerCrawl`, trạng thái |
| `GET /crawl-monitor/manual-view/:id` | `view` hoặc `bonus.approve` | Chi tiết |
| `POST /crawl-monitor/manual-view/:id/review` | `bonus.approve` | `{result, note}` |
| `POST /crawl-monitor/manual-view/:id/revert` | `bonus.approve` | 7.6 |

Mã lỗi xem trước / lưu: `no_open_missing_day`, `source_not_supported`, `content_rejected`, `below_base`, `photo_required`, `read_at_in_future`, `pending_callback`, `no_writable_day`, `claimed_by_other`. Hoàn tác: `day_reconciled`, `crawl_after_entry`. Crawl lại: `event_ended`, `past_day`, `closed`, `already_queued`.

**Ngôn ngữ** (quy định 17/12): mọi thông điệp lỗi, `description` của callback và log trong code là mã tiếng Anh; câu tiếng Việt chỉ nằm ở locale FE. `amountInWords` do backend sinh (AC24: "một triệu hai trăm ba mươi bốn nghìn năm trăm sáu mươi bảy").

### 11.2 Màn hình admin

- Route `/crawl-monitor`, 3 tab qua `?tab=stats|requests|missing`, cộng tab "Lịch sử nhập tay" trong màn 3. Theo khuôn `admin/src/pages/user-partner` (tab theo quyền, Filter + `RcTableNew`).
- Màn 1: bảng theo cặp; bấm dòng chuyển tab requests kèm `batch`.
- Màn 2: bảng request; mở drawer xem link, request, response (đã che).
- Màn 3: bảng video × ngày, cột theo PRD; nút theo quyền: Nhận xử lý, Crawl lại (event đang chạy), Nhập view tay (`manual_view`), chọn loại lỗi, Bỏ qua.
- Form nhập tay: tổng view, số bằng chữ (`amountInWords`), giờ đọc (mặc định giờ chụp ảnh nếu đọc được, cho sửa), ảnh, bảng xem trước `days[]` và `droppedDays[]`.

### 11.3 Cron mới

| Service | Lịch | Job |
| --- | --- | --- |
| admin | `0 */10 * * * *` | Job quét (5.2, 5.3) |
| public | `0 * * * * *` | `ProcessRecrawlRequests` (6) |
| admin | `0 30 13 * * *` | Báo cáo ngày (kỳ = hôm qua) |
| admin | `0 0 8 * * 1`, `0 0 8 1 * *` | Báo cáo tuần, tháng |
| admin | `0 15 * * * *` | Gửi lại báo cáo `failed` (`attempts < 3`) / `sending` quá 30 phút |

Mọi cron mới dùng `NewMutexWithExpiration`, bỏ lượt nếu Redis chưa sẵn sàng.

### 11.4 Báo cáo email (P0c)

- Gateway AccessTrade `POST /v1.0/partner/email/send`, theo mẫu `notifyMismatches` (`pkg/admin/service/reconciliation_mismatch_notify.go:118-140`). Người nhận ENV `CRAWL_REPORT_TO` (mặc định `operation@interspace.vn` chỉ khi `ENV = production`). Link `ADMIN_WEB_HOST + /crawl-monitor`.
- Chiếm kỳ bằng insert `crawl-report-logs {kind, periodKey, status: sending}`. Mã template trống hoặc thiếu người nhận → `skipped`, vẫn lưu `metrics`.
- Kỳ: ngày = hôm qua; tuần = thứ Hai–Chủ nhật trước; tháng = tháng trước.

| Chỉ số | Ngày | Tuần / tháng |
| --- | --- | --- |
| % cập nhật 24 giờ | Ảnh chụp lúc gửi | Trung bình các báo cáo ngày |
| Tỉ lệ lỗi theo `jobSource` | Batch `scheduled` trong ngày | Cộng dồn |
| Cặp Cần chú ý / Sự cố | Số batch `warning` / `incident` và dòng `not_run` / `stuck` trong ngày | Cộng dồn |
| Dòng màn 3 theo lý do, trạng thái | Dòng có `date` = ngày | Cộng dồn |
| Dòng quá hạn SLA | `overdueAt` trong ngày | Cộng dồn |
| Số ngày bị lỡ | Dòng đóng `missed = true` trong ngày | Cộng dồn |
| Lượt nhập tay | Bản ghi `applied` trong ngày | Cộng dồn |

### 11.5 Migration, lên prod, test

Lên prod:
1. Index:
   - `contents-callback`: `{request_id}`, `{content, status, createdAt}`, `{batch, status}`, `{status, createdAt}`.
   - `crawl-request-logs`: `{monitorBatch}`, `{monitorJobSource, createdAt}`, `{monitorContents.content, createdAt}`.
   - `crawl-batches`: `{event, jobSource, startedAt}`. `crawl-job-runs`: `{jobSource, slotAt}`.
   - `crawl-missing-days`: unique `{content, date}`; `{partner, status, slaAt}`; `{event, date}`.
   - `manual-view-entries`: `{content, status, createdAt}`; `{reviewStatus, createdAt}`.
   - `crawl-report-logs`: unique `{kind, periodKey}`.
2. Migration qua API job (dry-run, chạy, `GET /migration/jobs/:id`): khởi tạo `crawlState.lastSuccessRequestAt/At/Date` và `lastViewDate` cho video thuộc event/mission đang chạy hoặc kết thúc trong 30 ngày, lấy từ callback `completed` mới nhất của link; không có thì từ flow view cuối (`content-follows`, `content-follow-backups`).
3. Migration RBAC (mục 9). Seed `crawl-monitor-config`.
4. Template email: 3 file HTML mẫu, gửi AccessTrade cấp mã.
5. Lên P0a, chạy 2–3 ngày kiểm màn 1 và job quét, rồi lên P0b.

Test (bản sao dữ liệu prod trên staging cho P0b):

| Nhóm | Cách | AC |
| --- | --- | --- |
| Màn 1: Sự cố, Không chạy, % cập nhật, lỗi dữ liệu creator | Tích hợp | AC1, AC15 |
| Màn 1 → màn 2, che bí mật, hai cấp | API | AC2, AC3 |
| Mở / đóng dòng, SLA theo nguồn, chờ < 2 giờ, Quá hạn, lỡ ngày | Tích hợp, đồng hồ giả | AC4–AC11 |
| Ca thật Parkway (`6af2d9354109091a4e2300e2`) | Chạy lại kịch bản trên bản sao | AC12 |
| Thông báo token, phạm vi ADV | Tích hợp, golden matrix | AC13, AC14 |
| Nội suy đang chạy / đã kết thúc, ngày bị bỏ | Unit + tích hợp, so với backfill cùng input | AC16, AC19, AC20 |
| Crawl sau nhập tay: cao hơn, thấp hơn, kết quả trễ | Tích hợp trên `ProcessContentCallback` | AC17, AC18, AC21 |
| Chặn nhập: đang chờ, thấp hơn, thiếu ảnh, khoá đối soát, bản bị từ chối | Unit + tích hợp | AC22, AC23, AC25, AC30, AC31 |
| Số bằng chữ | Unit | AC24 |
| Hoàn tác | Tích hợp: thưởng, mốc, tổng view về như trước khi chưa có crawl sau | AC32 |
| add-statistic bị chặn, mission, vượt ngân sách | Tích hợp | AC33–AC35 |
| Quyền, lịch sử nhập | API + FE | AC36, AC37 |
| Báo cáo | Hộp thư test, kiểm không trùng | AC38, AC39 |

## 12. Quyết định và rủi ro

### 12.1 Quyết định

| Quyết định | Phương án bỏ | Lý do |
| --- | --- | --- |
| Màn 3 là collection `crawl-missing-days`, unique video × ngày | Item theo video (bản 1.x) | PRD 2.3: mỗi dòng là video × ngày thiếu, có SLA riêng |
| Một job quét mỗi 10 phút mở/đóng dòng | Job 13:00 | Dòng phải hiện trong buổi sáng ngày D (PRD), SLA tính tới đợt đầu D+1 |
| Nhập tay dùng công thức và đường ghi của backfill, lặp theo ngày | Đường ghi mới | Một đường ghi số; công thức trả đúng view trong event |
| Chặn kết quả trễ theo giờ gửi so với giờ nhập | Theo ngày (bản 1.x) | Nhập tay cho event đang chạy: lượt crawl gửi sau giờ nhập trong cùng ngày phải được ghi |
| `manualFloor` cho crawl thấp hơn số nhập tay | Ghi phần âm như hiện nay | PRD AC18 |
| Đếm thưởng mốc trong `WithBudgetLock`, lọc schema mốc theo ngày | Giữ hàm có sẵn | Tránh chi trùng; không sinh mốc ngoài hạn |

### 12.2 Rủi ro

| Rủi ro | Cách giảm |
| --- | --- |
| Ghi số ngày cũ sai làm lệch thưởng | Kiểm từng ngày và kiểm tổng; `migrateHash`; hoàn tác; test so với backfill |
| Vận hành nhập cao hơn thực tế | Ảnh, số bằng chữ, review, `lowerCrawl`, hoàn tác (PRD: sai đã chi thì vận hành chịu) |
| Ngày bị bỏ khi khoá đối soát quay lại ở lượt crawl kế tiếp (event đang chạy) | Chờ PRD chốt Q2 |
| Thưởng mốc do đường khác sinh cùng lúc bị dời nhầm ngày | Chỉ dời thưởng của schema đã lọc, `createdAt ≥` lúc bắt đầu, chưa có `migrateHash` |
| Dòng ngày kết thúc bị khoá đối soát trước khi xử lý | Hạn `dueDaysAfterEnd`, cờ Quá hạn, cảnh báo xác nhận khi tạo đối soát (7.5) |
| Vận hành Crawl lại dòng ngày cũ làm mất ngày đó | Chỉ Crawl lại dòng hôm nay (6) |
| Lỗi hàng loạt làm màn 3 rất dài | Gắn `incident`, ẩn mặc định; kỹ thuật bù bằng backfill, dòng tự đóng `has_view` |

## Lịch sử thay đổi

| Phiên bản | Ngày | Nội dung |
| --- | --- | --- |
| 2.1 | 18/12/2026 | Theo review lượt cuối của anh Vĩnh (18/12): crawl thấp hơn `manualFloor` vẫn là ngày có view (`MarkSuccess`, đóng `has_view`); hạn SLA ngày kết thúc = `E_end + dueDaysAfterEnd` và cảnh báo xác nhận khi tạo đối soát; chặn hoàn tác khi đã có crawl ghi số sau lượt nhập; Instagram, Shopee nhập tay theo link; `minFailedLinks` 10; mã lỗi và `description` tiếng Anh; sửa tham chiếu 5.5 → 7.4. Thêm 3 điểm chặn chờ PO: Crawl lại chỉ dòng hôm nay, hạn ngày kết thúc, số làm tròn của nền tảng |
| 2.0 | 15/12/2026 | Viết lại theo PRD 2.3: 3 màn (Thống kê, Danh sách request, Video chưa có view trong ngày); `crawl-missing-days` theo video × ngày với SLA theo đợt crawl đầu D+1; job quét 10 phút thay job 13:00; nhập tay cho cả event đang chạy, nội suy tới ngày đọc theo công thức backfill, bỏ duyệt 50%; chặn kết quả trễ theo giờ gửi; `manualFloor` cho crawl thấp hơn số nhập tay; review và hoàn tác bằng `bonus.approve`; chặn add-statistic cho event đã hết hạn; bỏ Crawl lại cả event × nguồn |
| 1.5 | 14/12/2026 | Theo PRD 1.6, kiểm chéo nhiều vòng với code |
| 1.0 | 14/12/2026 | Bản đầu |
