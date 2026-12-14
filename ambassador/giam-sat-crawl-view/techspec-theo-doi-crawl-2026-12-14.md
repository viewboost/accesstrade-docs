# Tech spec: Theo dõi crawl view (Ambassador admin)

| Mục | Nội dung |
| --- | --- |
| PRD | [PRD Theo dõi crawl view, bản 1.6](prd-theo-doi-crawl-2026-12-10.md) |
| Phân tích gốc | [Crawl view: rà soát điểm yếu (anh Vĩnh, 27/11)](phan-tich-crawl-view-2026-11-27.md) |
| Phiên bản | 1.3 (14/12/2026) |
| Người viết | DISO |
| Người review | Tech lead |
| Code đối chiếu | `origin/release` của AT-Core/ambassador. Đường dẫn tính từ `backend/`, trừ khi bắt đầu bằng `admin/` hoặc `creator-app/` |

## 1. Tóm tắt

### 1.1 Vấn đề

- Crawl lỗi chỉ in ra stdout. Không có bản ghi đợt crawl, không có "lần crawl thành công cuối" cho từng content, callback không biết thuộc content hay event nào.
- Mọi công cụ tay (crawl-info, add-statistic, Cộng trừ thủ công) đều ghi vào hôm nay. Event đã kết thúc mà thiếu số thì phải nhờ dev chạy `backfill-daily-view`.

### 1.2 Cách làm

1. Ghi trạng thái crawl của từng content (`contents.crawlState`) ở mọi điểm của luồng: gửi request, gửi lại, nhận kết quả, xử lý kết quả.
2. Ghi bản ghi cho mỗi lần chạy job (`crawl-job-runs`) và cho mỗi event × nguồn có content (`crawl-batches`). Màn Tổng quan đọc từ đây.
3. Collection danh sách cần xử lý (`crawl-monitor-items`), mỗi content tối đa một dòng đang mở. Lỗi 1–5 ghi ngay khi xử lý kết quả. Lý do 6 do job 13:00 ghi.
4. Crawl lại không gọi thẳng job crawl. Admin ghi yêu cầu vào hàng đợi (`crawl-recrawl-requests`), public service gửi đi khi không có job crawl nào đang chạy, theo nhịp 1 request/giây.
5. Nhập view tay (chỉ event/mission đã hết hạn) ghi số qua **đúng các bước của `backfill-daily-view`**, làm từng ngày một. Ngày đã nhập tay được đánh dấu; kết quả crawl về trễ cho ngày đó trở về trước bị bỏ qua.
6. Thông báo web cho creator khi hệ thống phát hiện token TikTok hết hạn, một lần mỗi lần hết hạn.
7. Báo cáo email ngày/tuần/tháng qua gateway email AccessTrade (đường đang dùng cho email mời staff và cảnh báo đối soát).

### 1.3 Hỏi – đáp nhanh

**1. Nhập tay ghi số thế nào?**
Ví dụ: tổng đã ghi tới hết 02/12 là 10.000, thiếu 03–05/12, vận hành nhập 13.001.
- Phần tăng = 3.001, chia đều 3 ngày: 1.000 / 1.000 / 1.001 (dư dồn ngày cuối).
- Lần lượt từng ngày 03, 04, 05/12: ghi flow, tính lại daily và thưởng statistic của ngày, rồi tính lại user_event, mốc view, analytics event của ngày đó. Xong ngày này mới sang ngày sau. Đây đúng là vòng lặp của `backfill-daily-view` (`pkg/admin/service/backfill_daily_view_apply.go:133-205`).

**2. Kết quả crawl về trễ có sửa ngày đã nhập tay không?**
Hiện nay **có**. Request gửi 23:30 ngày 05/12, xử lý 00:50 ngày 06/12 vẫn ghi vào 05/12 (`pkg/public/service/schedule.go:2396`). Tech spec chặn: kết quả của ngày ≤ ngày nhập tay cuối thì không ghi số, chỉ giữ callback làm lịch sử (AC10).

**3. Khoá theo đối soát kiểm gì?**
- Có bản đối soát của event, trạng thái khác `rejected`, `toAt` ≥ ngày nhập → không cho nhập. Bản `completed` ("Đã hoàn thành") là đúng chữ PRD. Các bản đang `pending` / `processing` / `processed` / `running` cũng phải chặn, vì từ `processing` bản đối soát đã chụp số tiền; nhập thêm lúc đó làm dòng bị từ chối "Số tiền thưởng không hợp lệ" (xem 3.4).
- Thêm một chốt: ngày nhập chưa có thưởng hay daily nào `status = completed`.

**4. Bấm Crawl lại đúng lúc đợt crawl theo lịch đang chạy?**
Không báo lỗi. Yêu cầu nằm trong hàng đợi, gửi khi không có job crawl nào chạy. Màn hình báo "Đã xếp hàng crawl lại, kết quả có sau lượt xử lý phút 50".

**5. Có phải sửa luồng crawl hiện tại không?**
Có: thêm ghi trạng thái, truyền content/event/batch theo request, và một chốt chặn ở `ProcessContentCallback`. Không đổi lịch crawl, không đổi cách tính delta.

### 1.4 Cách làm mặc định

| Điểm | Cách làm | Lý do |
| --- | --- | --- |
| Cron chạy trên nhiều máy | Mọi cron mới lấy khoá Redis có thời hạn (`NewMutexWithExpiration`) và đổi trạng thái bằng update có điều kiện | Code hiện không có điều kiện "instance chính" (`pkg/public/server/initialize/initialize.go:19`); làm vậy thì chạy đúng dù một hay nhiều máy |
| Ảnh bằng chứng | Dùng endpoint upload có sẵn `/admin/photo` như các màn admin khác (`pkg/file/handler/file.go:73-91`) | Không thêm hạ tầng mới |
| Mẫu email báo cáo | Gửi qua gateway AccessTrade như email cảnh báo đối soát; mã template đặt trong ENV `CRAWL_REPORT_TEMPLATE_DAILY/WEEKLY/MONTHLY` | Mã template do AccessTrade cấp (`internal/constants/email_template.go:9-11`); code không phụ thuộc giá trị cụ thể |
| Gán quyền cho role | Theo bảng ở mục 9 | Sửa được bằng migration RBAC sau này |
| Ngưỡng duyệt 50% | Tính trên **tổng phần tăng** của lần nhập (mục 7.3) | Tính theo từng ngày thì chia đều nhiều ngày sẽ né được ngưỡng |
| Khoá đối soát | Chặn nhập tay cả khi bản đối soát đang chạy, không chỉ "Đã hoàn thành" (mục 7.6) | Từ `processing` bản đối soát đã chụp số tiền; nhập thêm làm dòng bị từ chối |

## 2. Phạm vi

### 2.1 Làm

| Đợt | Nội dung |
| --- | --- |
| P0a | `crawlState`, `crawl-job-runs`, `crawl-batches`, danh sách cần xử lý (lý do 1–6), Tổng quan, Crawl lại, nhận xử lý / Đã xử lý / Bỏ qua, loại lỗi "Lỗi dữ liệu creator", cờ Quá hạn, tự đóng, thông báo web khi token hết hạn, quyền, chống job chết lặng lẽ (mục 10) |
| P0b | Nhập view tay cho event/mission đã hết hạn: xem trước, chia đều, duyệt, ảnh, khoá đối soát, chốt chặn kết quả trễ; lọc "có view nhập tay" ở màn đối soát |
| P0c | Báo cáo email ngày/tuần/tháng |

P0a không đụng tới thưởng, làm trước được. P0b rủi ro nhất, test trên DB thật.

### 2.2 Không làm

- Nhập view tay cho event đang chạy (PRD đã chốt).
- Tự từ chối video bị xoá. Job 04:30 vẫn chỉ gắn tag.
- Đổi lịch crawl, crawl thêm sau ngày kết thúc, tự crawl Instagram/Shopee.
- P1/P2 của PRD: dọn callback treo, retry nhịp dài, khoá chung giữa các máy cho các job crawl cũ, giao diện bù view hàng loạt, chặn view giảm, giữ log 90 ngày.
- Sửa hai job hoa hồng dùng cron 5 trường (`pkg/public/schedule/schedule.go:47,50`). Hai job này **chưa từng chạy** vì cron cần 6 trường. Bật lên là đổi hành vi tiền, cần ticket riêng.
- `ProcessTiktokUnauthorized` chỉ chạy khi không còn callback `waiting` nào (`schedule.go:2104-2107`). Lỗi sẵn có, để P1.
- `InactiveUserTiktok` (`pkg/public/service/user.go:3134-3164`) không kiểm chủ sở hữu userSocial. Lỗi sẵn có, ticket riêng; spec không gắn thêm hành vi vào hàm này.

## 3. Hiện trạng cần biết

### 3.1 Luồng crawl

- Mỗi job chỉ lấy event `active`, `startAt ≤ now < endAt`, cộng mission loại crawl (`pkg/public/service/schedule.go:98-116, 1560-1581`). Job lặp qua **mọi** event đang chạy, kể cả event không có content của nguồn đó (khi đó vòng lặp thoát ngay).
- Lọc content:
  - TikTok: `status != rejected`, `totalNotFound < 3`, không có `userSocial` (`:1609-1620`).
  - TikTok của creator đã liên kết: có `userSocial`, gom theo userSocial bằng aggregate `GetUserSocialAndContent`, aggregate này chỉ trả link, không trả `_id` content (`:447-464`). userSocial có `isTokenExpired` hoặc không `active` thì bỏ qua. Lấy token lỗi thì `GetAccessToken` ghi `userSocial.status = inactive` (`pkg/public/service/content.go:496-506`) hoặc `RenewAccessToken` ghi `expired` (`internal/service/user_social.go`), rồi bỏ qua. Không có dấu vết gì trên content (`schedule.go:479-492`).
  - YouTube, Facebook, Facebook Post, Threads: `status ∈ {approved, waiting_approved}`, không lọc `totalNotFound`.
  - Facebook và Facebook Post thoát ngay khi `Facebook.IsEnable = false` (`:598, 726`).
- Gửi theo lô 10 link, mỗi lô một request async rồi nghỉ 1 giây (`:147-152, 185, 530`). `GetDataV2` chỉ trả error, không trả mã HTTP (`internal/module/social/content_catcher/client.go:107-123`).
- `InsertContentCallback(ctx, urls, requestId)` ghi mỗi link một dòng `contents-callback`: `link, request_id, status: processing, createdAt`. Không có content, event, nguồn, `updatedAt = null` (`schedule.go:2501-2518`).
- `crawl-request-logs` ghi mọi request (`content_catcher/request_log.go:42-62`), TTL 30 ngày. Lỗi HTTP 0/429/5xx thì `retryStatus = pending`, gửi lại tối đa 3 lần, cách 5 phút (`:24-25, 152-168`). Log không có event hay content. Callback từ lần gửi lại cũng chỉ có `urls`, `requestId` (`pkg/public/service/schedule_crawl_retry.go:154-162`).
- Không có bản ghi đợt crawl. Số request chỉ in ra stdout (`schedule.go:1603`).

### 3.2 Xử lý kết quả (`ProcessContentCallback`, phút 50)

- Webhook `/content-callback` chuyển callback sang `waiting`, ghi `information`, `receivedAt`, `updatedAt` (`pkg/public/service/content_callback.go:76-89`). Job lấy callback `waiting`, không sắp thứ tự (`schedule.go:2095`), mỗi lượt dừng sau 55 phút (`:2147`).
- Tra content bằng `{link: {$in: links}}`, không lọc trạng thái. Trùng link thì map giữ content **bất kỳ** (cái cuối mà Find trả về), có thể là bài cũ hoặc đã bị từ chối (`:2124-2140`).

| Trường hợp | Ghi | Vị trí |
| --- | --- | --- |
| Không tìm thấy content / event / mission / user | `failed`, "Content/Event/Mission/User not found" | `:2155-2191` |
| `statusCode = 401` lần đầu trong 24 giờ | `failed_tiktok_unauthorized` (sẽ được `ProcessTiktokUnauthorized` làm mới token và gửi lại) | `:2214-2235` |
| `401` lần hai trong 24 giờ | `failed`, "Refresh token tiktok reach limit", `userSocial.isTokenExpired = true` | `:2232` |
| `statusCode = 90` | `failed`, `totalNotFound + 1` | `:2237-2243` |
| `statusCode` khác 1 | `failed`, message nhà cung cấp | `:2212-2245` |
| Gỡ hashtag | `completed` + từ chối bài | `:2284-2290, 2415` |
| `ContentDAO().UpdateOne` lỗi | `continue`, callback nằm `waiting` mãi | `:2343-2352` |
| `view ≤ 0` / không có `view` | `failed`, "View count is 0" / "View count is empty" | `:2292-2307` |
| Thành công | `$set` statistic, title, desc, `totalNotFound = 0`, gỡ tag cảnh báo (`:2295-2343`); callback `completed` "Success" (`:2354`); rồi `CreateFlow(..., &callback.CreatedAt, ...)` (`:2396`) | |

- Ngày ghi số là ngày **gửi** request (`callback.CreatedAt`).

### 3.3 Ghi view và thưởng (`internal/service`)

- `CreateView(ctx, content, totalView, &t)` (`content_flow.go:215-248`): `Date = StartOfDayHCM(t)`, `Value = totalView − getContentTotalValue`. `getContentTotalValue(ctx, contentId, type)` là hàm **private** (`:251-264`): Σ`view.value` − Σ`totalManualView` trên mọi daily của content. Delta chỉ đúng khi ngày ghi nằm sau mọi ngày đã có flow crawl.
- `ContentAnalyticDaily().Update(ctx, event, content, &t, mission)` (`content_analytic_daily.go:346-463`) tính lại daily ngày `t` từ Σflow ngày đó, rồi gọi thưởng statistic (không gọi với mission, `:460`). Daily `view.value` gồm cả `totalManualView` (`:128, 433`).
- Thưởng statistic: `UpdateRewardTypeByStatisticContent` (`event_schema.go:833-919`) kiểm khung schema theo ngày daily. Ngân sách tính trong `processRewardForSchema` dưới `WithBudgetLock` (`:190-365`).
- Thưởng mốc: `CheckPassSchemaTypeByViewMilestoneWithListSchema` (`event_schema.go:657-830`) đọc `user_event.statistic` (phải `UpdateStatisticUserEvent` trước), **không kiểm `startAt/endAt` của schema hay event** (`:665-716`), đếm thưởng đã nhận **ngoài** khoá rồi mới ghi trong `WithBudgetLock`, ghi ngày **hôm nay** (`:706-713, 737`). Thưởng mốc là của user, không có `options.contentId` (`:752`).
- `RunCheckPassSchemaStatisticAfterDay` (00:30) chỉ xử lý **hôm qua** (`pkg/public/service/schedule.go:1772`).
- Flow của daily `valid` quá 30 ngày bị chuyển sang `content-follow-backups` (`content_analytic_daily.go:196-262`).

### 3.4 Thưởng `completed` và đối soát

- Thưởng và daily thành `status = completed` khi chạy đối soát (`pkg/admin/service/reconciliation_running.go:411-433`), hoặc qua migration `backfill-event-reward` (cash 0, `pkg/admin/service/backfill_event_reward.go:212-232`). Không nhầm với `auditStatus = completed` của daily.
- `findRewardPair` không lọc trạng thái, `upsertPrimaryReward` / `syncRewardStatusOnly` ghi đè trạng thái và tiền của thưởng tìm được (`event_schema.go:68-100, 370-381, 516-537`). Tính lại một ngày đã đối soát là **làm hỏng số đã chi**.
- Bản đối soát có 3 loại: `event-reward`, `event-reward-statistic`, `event-reward-milestone` (`internal/constants/reconciliation.go:17-19`). Trạng thái: `pending`, `processing`, `processed`, `running`, `run_failed` (được chạy lại, `reconciliation.go:478-482`), `completed` ("Đã hoàn thành"), `rejected`.
- Phạm vi thưởng của một bản: `date < toAt + 1 ngày`, **không có cận dưới** (`getConditionByReconciliation`, `reconciliation.go:421-436`). `conditions.fromAt` không bao giờ được ghi (`:635-643`). `GetFromAtReconciliationEvent` (`:673-695`) không có nơi gọi.
- Từ `processing`, bản đối soát chụp `TotalCash` của từng content (`reconciliation_processing.go:218`). Lúc `running` tính lại và so; lệch thì dòng bị `rejected` "Số tiền thưởng không hợp lệ" (`reconciliation_running.go:352-373`).
- Tạo bản mới bị chặn khi đã có bản của event với `status ∉ {rejected, completed}` (`reconciliation.go:646-660`).

### 3.5 `backfill-daily-view`

- Routes `POST /migration/backfill-daily-view/{plan,apply}`. Apply cần `bonus.approve` và ADV trong phạm vi (`pkg/admin/router/backfill_daily_view.go:12-23`, `routeauth/registry_routes.go:135`).
- `runApply` (`backfill_daily_view_apply.go:133-205`) lặp **theo ngày**, ngày cũ trước, để ngân sách cấp theo thứ tự ngày (`:89-98`). Với mỗi ngày D:
  1. `applyRow` cho từng content (`:268-312`): `CreateView(cum, D+12h)` → `ContentAnalyticDaily().Update` → kiểm `daily.View.Value == addView` → đặt `statistic.view.total = cum` (và `point.total` nếu không phải mission) → gắn `migrateHash`, `fromMigration` cho thưởng statistic của ngày.
  2. Theo (event, user): `UpdateStatisticUserEvent` → `CheckPassSchemaByViewMilestone` → `redateMilestoneRewards` (dời thưởng mốc vừa sinh về D, `:324-361`) (`:185-192`).
  3. Theo event: `UpdateAnalyticEventDaily(D)` (`:195-200`).
  - Sau mọi ngày: `User().UpdateStatistic` (`:208-216`).
- Loại bài bị từ chối, mission, content không có event (`backfill_daily_view.go:197-210`). Ngày cuối của event = `StartOfDayHCM(endAt − 1s)` (`backfill_daily_view_calc.go:30-31`). Không có code hoàn tác; runbook hoàn tác theo `migrateHash`.

### 3.6 Công cụ tay hiện có

| Công cụ | Route, quyền | Ghi vào |
| --- | --- | --- |
| Crawl lại một content | `POST /contents/:id/crawl-info`, `content.moderate`. Đồng bộ, không gửi access token TikTok, không reset `totalNotFound`, chỉ ghi view khi event đang chạy, không xử lý mission (`pkg/admin/service/content.go:876-1027`) | Hôm nay |
| Cập nhật thông số | `POST /contents/:id/add-statistic`, `content.moderate`. Chỉ FB, FB Reels, IG, IG Reels, Shopee, Threads (`content.go:66-117`) | Hôm nay |
| Cộng trừ thủ công | `/content-manual-flows`, `content_manual_flow.view/edit` (`content_manual_flow.go:91-208`) | Hôm nay, vào `totalManualView` |
| Trigger cron tay | `GET /schedules/crawl-content-*` ở public, khoá cứng, crawl cả nền tảng (`pkg/public/router/schedule.go:17-40`) | — |

### 3.7 Nền tảng

- Khoá chạy job crawl là `sync.Mutex` + cờ bool trong process (`schedule.go:532-595`). Mọi nền tảng gọi chung path `/v1.0/partner/crawl/social` (`client.go:191`), gateway giới hạn 120 request/phút/path.
- Mutex Redis có sẵn: `redis.NewMutex` không đặt thời hạn (mặc định redsync 8 giây), `NewMutexWithExpiration` có thời hạn (`internal/module/redis/mutex.go:11-25`).
- Cron tạo bằng `cron.New(cron.WithLocation(Asia/Ho_Chi_Minh), cron.WithSeconds())` ở public và admin (`pkg/public/schedule/schedule.go:12-13`, `pkg/admin/schedule/init.go:12-13`). Không có `cron.Recover`, không kiểm lỗi `AddFunc`.
- Client Content Catcher dùng `resty.New()` không timeout (`content_catcher/client.go:205`).
- `dbShare.UpdateOne` bỏ kết quả, chỉ trả error (`internal/module/database/mongodb/queries.go:163-166`). Update có điều kiện cần gọi thẳng collection để đọc `MatchedCount`.

## 4. Dữ liệu

### 4.1 Trường thêm vào collection có sẵn

Tên collection theo `internal/module/database/mongodb/collection.go`: flow là `content-follows` (bản lưu trữ `content-follow-backups`), `content-analytic-daily`, `event-rewards`, `user-socials`, `reconciliation`, `contents-callback`, `crawl-request-logs`.

**`contents.crawlState`** (object mới):

| Trường | Ghi khi |
| --- | --- |
| `lastRequestedAt` | Gửi request (job, gửi lại, crawl lại) |
| `lastSuccessRequestAt` | `callback.CreatedAt` (giờ gửi) của kết quả đã ghi số. Ghi bằng `$max`. Dùng để bỏ kết quả cũ về sau (5.1) |
| `lastSuccessAt` | Giờ xử lý kết quả thành công |
| `lastSuccessDate` | Đầu ngày HCM của `lastSuccessRequestAt`. Ghi bằng `$max` |
| `lastErrorReason`, `lastErrorMessage`, `lastErrorAt` | Lỗi gần nhất (mã ở 4.3) |
| `consecutiveFailures` | +1 khi lỗi, về 0 khi thành công |
| `excludeFromSla` | Vận hành chọn loại "Lỗi dữ liệu creator". Xoá khi crawl thành công lần sau |

**`contents-callback`** thêm `content`, `event`, `mission`, `source`, `batch`, `monitorFlaggedAt`. Có `content` thì `ProcessContentCallback` dùng nó; dòng cũ không có thì tra theo `link` như hiện nay.

**`crawl-request-logs`** thêm `batch`, `event`, `mission`, `source`, `contents[]`. Job gửi lại truyền các trường này sang callback mới.

**`content-analytic-daily`** thêm `manualViewEntry` (ObjectID).

**`event-rewards`** thêm `fromManualViewEntry` (bool), dùng chung `migrateHash` = `_id` của bản ghi nhập tay. Thưởng mốc bị dời ngày cũng gắn hai trường này.

**`user-socials`** thêm `tokenExpiredNotifiedAt`. Chỉ xoá ở các chỗ creator kết nối lại và đặt `isTokenExpired = false` (`pkg/public/service/user.go:533, 1617`). Không xoá khi `RenewAccessToken` tự đưa `status` về `active`, để tránh gửi lại thông báo mỗi lần thử.

### 4.2 Collection mới

**`crawl-job-runs`**: một dòng cho một lần chạy job. `source, startedAt, finishedAt, eventsTotal, batchesCreated`. Màn Tổng quan dùng để xét "Không chạy".

**`crawl-batches`**: một dòng cho một event/mission × nguồn **có ít nhất một content** trong lần chạy.

| Trường | Ghi chú |
| --- | --- |
| `jobRun`, `source`, `event` / `mission`, `partner`, `kind` (`scheduled` / `recrawl`) | |
| `startedAt`, `finishedAt` | |
| `totalContents`, `sentLinks`, `sendFailedLinks`, `skippedToken` | Đếm theo **số link**. `skippedToken`: content của userSocial bị bỏ qua vì token |
| `succeeded`, `failed`, `failedExcluded` | `$inc` khi xử lý kết quả theo `callback.batch`. Content `excludeFromSla` thì đếm vào `failedExcluded`. `401` lần đầu không tính `failed` |
| `retryExhaustedLinks`, `timedOutLinks` | `$inc` khi log gửi lại hết lượt; khi job 5.3 thấy link chờ quá 2 giờ |
| `evaluatedAt`, `status` | Đánh giá Bình thường / Cần chú ý / Sự cố (5.2) |

Gửi lại thành công thì `$inc sentLinks` của batch (batch lấy từ request log).

**`crawl-monitor-items`**: danh sách cần xử lý.

| Trường | Ghi chú |
| --- | --- |
| `content`, `event` / `mission`, `eventEndAt`, `partner`, `source`, `user`, `userSocial` | `eventEndAt` để lọc "đang chạy / đã hết hạn" |
| `reason`, `reasons[]` | `reasons[]` = lỗi 1–5 **gần nhất** (lỗi mới thay lỗi cũ) + `no_data_day` / `token_expired` còn hiệu lực. `reason` = ưu tiên cao nhất trong tập |
| `missingDates[]` | Các ngày thiếu số |
| `errorKind` (`crawl` / `creator_data`), `errorType` (`deleted`, `private`, `not_exist`, `wrong_link`, `still_visible`) | |
| `status` | `open`, `in_progress`, `done`, `skipped`, `auto_closed` |
| `overdue`, `dueAt` | |
| `assignee`, `assignedAt`, `note`, `photos[]`, `closedReason`, `closedAt` | |

Index unique một phần `{content: 1}` với `status ∈ {open, in_progress}`. Mở item bằng upsert theo `{content, status ∈ open/in_progress}`.

**`crawl-monitor-histories`**: `item, content, staff, action, viewBefore, viewAfter, note, photos, createdAt`. Ghi cho mọi thao tác (AC27).

**`crawl-recrawl-requests`**: `contents[], event, source, requestedBy, status (pending, sending, sent, failed), batch, createdAt, sentAt`.

**`manual-view-entries`**:

| Trường | Ghi chú |
| --- | --- |
| `content`, `event` / `mission`, `partner`, `user` | |
| `totalView`, `readAt`, `baseView`, `manualAdjustTotal` | `baseView` = B lúc lưu; `manualAdjustTotal` = Σ`totalManualView` để hiện cho người duyệt |
| `days[]` | `{date, addView, cumView}` |
| `photos[]` | ≥ 1 |
| `needApproval`, `status` | `pending_approval`, `applying`, `applied`, `rejected`, `failed` |
| `noNewReward`, `createdBy`, `approvedBy`, `appliedAt`, `error` | |

**`crawl-report-logs`**: `kind, periodKey, metrics, sentAt`. Unique `{kind, periodKey}`.

**`crawl-monitor-config`**: một document chứa ngưỡng (5%, 30%, 98%, 2 giờ, 30 phút, hạn 24 giờ và 2 ngày, giờ kiểm 13:00). P0 không có màn sửa; sửa qua API migration khi cần.

### 4.3 Mã lý do

| Mã | Lý do PRD | Điều kiện |
| --- | --- | --- |
| `token_expired` | 1. Token TikTok hết hạn | userSocial có `isTokenExpired = true` hoặc `status ∈ {inactive, expired}` |
| `not_found` | 2. Không tìm thấy video | `statusCode = 90`. TikTok khi `totalNotFound ≥ 3`; nguồn khác ngay lần đầu |
| `zero_view` | 3. View = 0 hoặc trống | Callback `failed` "View count is 0/empty" |
| `provider_error` | 4. Lỗi nhà cung cấp | `statusCode ∉ {1, 401, 90}`; callback chờ quá 2 giờ (5.3); request lỗi không gửi lại được; lần gửi lại nhận lỗi không gửi lại được |
| `rate_limited` | 5. Giới hạn tần suất | Log gửi lại `retryCount ≥ 3` và mã HTTP cuối vẫn là 0/429/5xx |
| `no_data_day` | 6. Không có số trong ngày | Job 13:00 (5.4) |

`401` lần đầu và "Content/Event/Mission/User not found" không mở item (lần đầu sẽ được gửi lại; các trường hợp còn lại không gắn được vào content đang theo dõi).

## 5. Phát hiện lỗi

### 5.1 Điểm ghi trạng thái

| Điểm | Thêm |
| --- | --- |
| Đầu mỗi job crawl | Tạo `crawl-job-runs` |
| Mỗi event/mission có ≥ 1 content của nguồn | Tạo / đóng `crawl-batches`. Không có content thì không tạo |
| Job TikTok self | Đổi aggregate `GetUserSocialAndContent` sang `$push {_id, link}` để có content id. userSocial bị bỏ qua vì token → `skippedToken += n`, mở item `token_expired` cho content của nó |
| Gửi request | `GetDataV2` trả thêm mã HTTP. Ghi `batch, event, source, contents` vào request log. Gọi `InsertContentCallback` với `content, event, mission, source, batch`. `crawlState.lastRequestedAt` |
| Gửi lỗi | Mã 0/429/5xx: đã xếp hàng gửi lại, chưa mở item. Lỗi khác: `sendFailedLinks += n`, `provider_error` |
| `RetryFailedCrawlRequests` thành `failed` | Theo 4.3: `rate_limited` hoặc `provider_error`; `retryExhaustedLinks += n` |
| `ProcessContentCallback` | Theo bảng 3.2: `crawlState`, `$inc` batch (callback không có `batch` thì bỏ qua bộ đếm), mở hoặc đóng item |
| Hai chỗ hệ thống đặt `isTokenExpired = true` / `status = inactive, expired` | Mở item `token_expired` cho mọi content đang theo dõi của userSocial; gửi thông báo (mục 8) |
| `crawlTiktokForUserSocial` (gửi lại sau `401`, `schedule.go:2600-2644`) | Truyền `content, event, source, batch` như job |
| `crawl-info`, `add-statistic` ghi flow hôm nay (`pkg/admin/service/content.go:105, 1009-1013`) | `MarkSuccess` với `lastSuccessRequestAt = now` |

Gom việc ghi vào package mới `internal/service/crawl_monitor`: `MarkRequested`, `MarkSuccess`, `MarkFailure(reason, message)`, `OpenItem`, `CloseItem`. Các job chỉ gọi hàm.

**Lỗi hàng loạt không đổ vào danh sách** (PRD, AC25): lỗi 1–5 vẫn mở item ngay ở phút 50 như PRD. Khi batch được đánh giá là "Sự cố" (5.2), các item mở từ batch đó được đóng `auto_closed` "Sự cố hàng loạt, xử lý ở Tổng quan"; job 13:00 bỏ cặp event × nguồn đang Sự cố (5.4). Event đã kết thúc thì không đóng, để còn nhập tay.

**Kết quả cũ về sau**: callback có `createdAt < crawlState.lastSuccessRequestAt` thì callback `completed` "Bỏ qua: đã có kết quả mới hơn", không ghi số. Tránh tụt view khi Crawl lại và đợt theo lịch cùng có kết quả.

**Thành công**: `crawlState` thành công, `excludeFromSla = false`.
- Event đang chạy: đóng item (`auto_closed`, "Crawl thành công").
- Event đã hết hạn (kết quả về trễ): bỏ khỏi `missingDates` mọi ngày ≤ ngày ghi số. `missingDates` rỗng thì `auto_closed`.

### 5.2 Tổng quan event × nguồn

- **Dòng**: cặp event/mission đang chạy × nguồn có ≥ 1 content đang theo dõi. Nguồn tắt bằng config (Facebook `IsEnable = false`) không có dòng, không tính %.
- **Đợt gần nhất, đã gửi / thành công / lỗi, gửi lại hết lượt**: batch `scheduled` mới nhất của cặp, tách riêng job `tiktok` và `tiktok_self`. Batch `recrawl` chỉ hiện số, không dùng để đánh giá trạng thái.
- **Đang chờ kết quả**: callback `processing` hoặc `waiting` của batch, kèm `now − min(createdAt)`.
- **% cập nhật 24 giờ** = content đang theo dõi có `lastSuccessAt ≥ now − 24h` / content đang theo dõi. Bỏ khỏi cả tử và mẫu: content `excludeFromSla` (AC29), content tạo sau đợt theo lịch gần nhất của nguồn (chưa tới lượt crawl).
- **Tỉ lệ lỗi của đợt** = `(failed + sendFailedLinks + retryExhaustedLinks + timedOutLinks) / (totalContents − skippedToken − failedExcluded)`.
- **Thời điểm đánh giá**: job 5.3 (mỗi 10 phút) đánh giá batch khi đã gửi xong (`finishedAt`), không còn log `retryStatus = pending`, và qua `finishedAt + 2h`. Batch còn kết quả về sau đó thì đánh giá lại.
- **Không chạy**: quá giờ dự kiến của nguồn 30 phút mà không có `crawl-job-runs` của nguồn đó bắt đầu sau giờ dự kiến.
- **Trạng thái** (ngưỡng trong config):
  - Cần chú ý: tỉ lệ lỗi ≥ 5% hoặc % cập nhật < 98%.
  - Sự cố: tỉ lệ lỗi ≥ 30% **và** số link lỗi ≥ 10 (mức tối thiểu trong config, để event ít video không thành Sự cố vì một video); "Không chạy"; hoặc `totalContents − skippedToken > 0` mà `sentLinks = 0` sau khi hết lượt gửi lại (AC25).
- **Badge menu**: `GET /crawl-monitor/summary`.

"Video đang theo dõi": chưa bị từ chối, thuộc event/mission đang chạy, nguồn có tự crawl; TikTok thêm `totalNotFound < 3`.

### 5.3 Callback chờ quá 2 giờ

Cron admin mỗi 10 phút. Xét callback:
- `status = processing`, `createdAt` trong `[now − 26h, now − 2h]`, chưa có `monitorFlaggedAt`;
- có `content`, content đang theo dõi, `createdAt > crawlState.lastSuccessAt`.

→ Mở item `provider_error` "Chờ kết quả quá 2 giờ", đặt `monitorFlaggedAt`, `$inc timedOutLinks` của batch. Không đổi trạng thái callback (dọn callback treo là P1). Cửa sổ 26 giờ và điều kiện có `content` loại bỏ hàng tồn callback treo trước ngày lên prod.

Cùng job này đánh giá trạng thái batch (5.2). Batch thành Sự cố thì đóng các item mở từ nó (5.1).

### 5.4 Job 13:00: ngày không có số

Cron admin `0 0 13 * * *`, khoá Redis có thời hạn. D = hôm qua.

1. Lấy content đang theo dõi trong ngày D: event/mission có D trong `[startAt, StartOfDayHCM(endAt − 1s)]`, nên event kết thúc đúng ngày D vẫn được kiểm. Bỏ nguồn đang tắt bằng config.
2. Content được tạo trước batch `scheduled` cuối cùng của cặp event × nguồn trong ngày D, và `crawlState.lastSuccessDate < D` (hoặc chưa có) → thiếu số.
3. Bỏ content đang có callback `waiting` với `receivedAt > now − 26h` (số đã về, chỉ chờ xử lý) hoặc `processing` với `createdAt > now − 2h` (AC6).
4. Bỏ content của cặp event × nguồn đang "Sự cố", trừ khi event đã kết thúc.
5. Upsert item `no_data_day`. `missingDates` thêm các ngày từ `max(lastSuccessDate + 1, ngày tạo content, ngày bắt đầu event)` tới D.

Ngày kết thúc đã có ít nhất một lần crawl thành công thì `lastSuccessDate = D`, không vào danh sách (AC8). Cả ngày lỗi thì vào (AC8b).

### 5.5 Hạn xử lý, Quá hạn, tự đóng

Cron admin mỗi giờ, khoá Redis có thời hạn.
- `dueAt`: event đang chạy = lúc vào danh sách + 24 giờ. Khi event hết hạn, tính lại `dueAt = max(dueAt, ngày kết thúc + 2 ngày)` và gỡ `overdue` nếu chưa tới hạn mới.
- `now > dueAt` → `overdue = true`, **không** đóng (AC13c).
- Đồng bộ `eventEndAt` của item đang mở từ events/missions (admin sửa được `endAt`, `pkg/admin/service/event.go:316`).
- Bỏ khỏi `missingDates` những ngày đã quá 30 ngày, hoặc đã bị khoá bởi bản đối soát `completed`. Ngày bị khoá tạm bởi bản đối soát chưa xong thì **giữ lại**, gắn nhãn "Kỳ đang đối soát" (bản đó có thể bị huỷ).
- Tự đóng (`auto_closed`, ghi lý do):
  - bài bị từ chối (thao tác từ chối có sẵn cũng gọi `CloseItem` ngay, AC23);
  - item có ngày thiếu mà sau bước trên `missingDates` rỗng (AC13d);
  - mission: không có loại đối soát mission (3.4), chỉ xét điều kiện 30 ngày.

## 6. Crawl lại

### 6.1 Luồng

1. Admin `POST /crawl-monitor/recrawl` với `contentIds[]` hoặc `{event, source}`.
2. Kiểm: event/mission đang chạy (AC18), ADV trong phạm vi, quyền `crawl_monitor.process`, item (nếu có) chưa bị người khác nhận. Bỏ content đã có yêu cầu `pending`.
3. Ghi `crawl-recrawl-requests` `pending`. Trả "Đã xếp hàng".
4. Cron public mỗi phút `ProcessRecrawlRequests`:
   - Khoá Redis `crawl-monitor:recrawl` bằng `NewMutexWithExpiration` (thời hạn ≥ thời gian chạy tối đa), chuyển `pending → sending` bằng update có điều kiện.
   - Chỉ chạy khi không có job crawl nào và job gửi lại không chạy (`isAnyCrawlerRunning()`, `isRunRetryCrawlRequest`). Thêm cờ `isRunRecrawl` vào `crawlerRunFlags` để job gửi lại nhường.
   - Mỗi lượt tối đa 50 request (~50 giây). Job crawl theo lịch khởi động khi `isRunRecrawl` đang bật thì chờ tối đa 60 giây rồi mới chạy (không bỏ lượt). Như vậy tổng không vượt 1 request/giây quá lâu.
   - Lúc gửi, lọc lại content theo đúng bộ lọc của job theo lịch (event/mission còn hạn như `loadActiveCrawlTargets` của job gửi lại, `schedule_crawl_retry.go:133-145`; trạng thái bài; `totalNotFound`; userSocial `active` và chưa `isTokenExpired`). Event đã hết hạn thì yêu cầu `failed` "Event đã kết thúc".
   - Gửi như job: lô 10 link, async, nghỉ 1 giây, batch `kind = recrawl`. TikTok self lấy token bằng `GetAccessToken` theo userSocial.
5. Kết quả xử lý ở phút 50 như mọi callback. Ngày ghi số là ngày gửi.

### 6.2 Vì sao không dùng `crawl-info` hay `/schedules/*`

- `crawl-info` đồng bộ, không gửi access token TikTok self, không reset `totalNotFound`, không xử lý mission.
- `/schedules/*` crawl cả nền tảng, không lọc content.
- Cờ "đang chạy" nằm trong process public, admin không đọc được.

## 7. Nhập view tay (event/mission đã hết hạn)

### 7.1 Điều kiện

Kiểm khi xem trước, khi lưu, và lại một lần khi bắt đầu ghi số. Ngày cuối của event/mission `E_end = StartOfDayHCM(endAt − 1s)`.

1. Event/mission đã hết hạn (`endAt ≤ now`). Đang chạy thì API trả lỗi, FE không hiện nút (AC7).
2. Mỗi ngày D trong `[ngày bắt đầu, E_end]`.
3. Không có flow crawl (`content-follows` loại view) nào ngày ≥ D. Đây là "sau ngày đó chưa có lần crawl thành công" (AC11). Daily chỉ do Cộng trừ thủ công sau ngày kết thúc không tính, vì nó góp 0 vào B.
4. Khoảng ngày do hệ thống tính, vận hành không bỏ bớt được: từ ngày đầu tới **E_end**. Ngày đầu = ngày sớm nhất còn nhập được sau ngày có flow crawl cuối; chưa có flow crawl nào thì = `max(ngày tạo content, ngày bắt đầu event, hôm nay − 30)`. Ngày trước ngày đầu mà không nhập được (quá 30 ngày, đã khoá đối soát) thì phần view của chúng dồn vào ngày đầu. Kết thúc ở E_end để kết quả crawl về trễ của mọi ngày trong event đều bị chặn (7.5).
5. D ≥ hôm nay − 30 ngày.
6. Event: không có bản đối soát nào của event với `status ≠ rejected` và `conditions.toAt ≥ D` (truy vấn 7.6, AC12). Mission: bỏ điều kiện này.
7. Không có `event_reward` hay daily `status = completed` của content trong các ngày D.
8. `totalView ≥ B` (AC14).
9. Có ít nhất 1 ảnh (AC17).
10. Quyền `crawl_monitor.manual_view`, ADV trong phạm vi, item chưa bị người khác nhận (AC16, AC26).

### 7.2 Chia đều

- `B` = tổng đã ghi theo cách crawl tính delta: Σ`view.value` − Σ`totalManualView`. Export hàm mới `ContentFlow().GetTotalView(ctx, contentId)` gọi `getContentTotalValue(..., ContentFlowTypeView)`.
- `inc = V − B`, `n` = số ngày, `q = floor(inc / n)`. Ngày 1..n−1: `addView = q`. Ngày n: `addView = inc − q × (n − 1)`. `cumView_k = B + Σ addView`, `cumView_n = V`.
- Ví dụ AC13b: B = 10.000, V = 13.001, n = 3 → 1.000 / 1.000 / 1.001.
- Content có Cộng trừ thủ công: số này cộng chồng lên crawl như hiện nay. Màn xem trước và người duyệt thấy `manualAdjustTotal` để biết.

### 7.3 Duyệt

- `needApproval = true` khi `inc > 0,5 × B` (tổng phần tăng, xem 1.4). B = 0 thì luôn cần duyệt.
- Bản ghi `pending_approval`: chưa ghi số, chưa có thưởng (AC15).
- Người có `bonus.approve` duyệt, không được tự duyệt bản ghi của mình. Chuyển `pending_approval → applying` bằng update có điều kiện; chỉ người chuyển được mới chạy ghi số. Từ chối: `rejected` + ghi chú.
- Không cần duyệt thì chuyển `applying` ngay khi lưu.

### 7.4 Ghi số

Tách từ `backfill-daily-view` hai hàm dùng chung (giữ nguyên vòng lặp theo ngày của `runApply`):
- `WriteViewDay(content, event|mission, day, cumView, addView, tag)`: phần `applyRow`.
- `AfterViewDay(event, users, day, tag)`: `UpdateStatisticUserEvent` → kiểm mốc → dời thưởng mốc về D → `UpdateAnalyticEventDaily(D)`. Chuyển `redateMilestoneRewards` vào `internal/service`.

Nhập tay chạy trong goroutine, **giữ khoá Redis theo event** `manual-view:event:<eventId>` (có thời hạn, gia hạn khi chạy) suốt quá trình, vì mốc tính theo user × event. Mission dùng `manual-view:mission:<missionId>`.

1. Tính lại B và ngày có flow crawl cuối. Lệch `baseView` → `failed` trước khi ghi gì (callback trễ hoặc thao tác khác đã đổi số).
2. Lần lượt từng ngày, ngày cũ trước:
   1. `t = D + 12h`. `CreateView(ctx, content, cumView, &t)`.
   2. Event: `ContentAnalyticDaily().Update(ctx, event, content, &t, nil)`. Mission: `Update(ctx, nil, content, &t, mission)`.
   3. Gắn ngay `daily.manualViewEntry = entry._id`; event: gắn `migrateHash`, `fromManualViewEntry` cho flow và thưởng statistic của ngày. Làm trước bước kiểm để ngày lỗi vẫn hoàn tác được.
   4. Kiểm `daily.View.Value − daily.TotalManualView == addView` (daily gồm cả Cộng trừ thủ công, `content_analytic_daily.go:433`). Sai thì dừng, `failed`, `error` ghi ngày lỗi.
   5. `statistic.view.total = cumView` (chỉ tăng); `point.total` chỉ với event.
   6. Event: `AfterViewDay`. Kiểm mốc chỉ với các schema mốc có `[startAt, endAt]` chứa D (gọi `CheckPassSchemaTypeByViewMilestoneWithListSchema` với danh sách đã lọc, **không** gọi `CheckPassSchemaByViewMilestone` vì hàm này nạp mọi schema active). Thưởng mốc vừa sinh = thưởng của event + user, `schema` trong danh sách đã lọc, `createdAt ≥` lúc bắt đầu bước này, chưa có `migrateHash` (chạy trong khoá event nên không lẫn). Chỉ dời những thưởng này.
3. Cuối cùng `User().UpdateStatistic`.
4. Event: so tổng thưởng của content cộng thưởng mốc có `migrateHash = entry._id`, trước và sau. Không tăng → `noNewReward = true` (AC19). Mission: không áp dụng.
5. `status = applied`. Ghi `crawl-monitor-histories`. Bỏ các ngày đã nhập khỏi `missingDates`, rỗng thì đóng item.

Lỗi giữa chừng: `failed` + `error` (kèm ngày lỗi). Flow, daily, thưởng của mọi ngày đã ghi, kể cả ngày lỗi, đều đã gắn `migrateHash` nên hoàn tác theo runbook backfill.

**Chi trùng thưởng mốc với Cộng trừ thủ công**: `UpdateWhenManualFlowHasCreated` kiểm mốc mà không lấy khoá event (`content_analytic_daily.go:172-190`), và hàm kiểm mốc đếm thưởng đã nhận ngoài khoá (`event_schema.go:706`). Sửa một chỗ: đếm lại thưởng đã nhận **bên trong** `WithBudgetLock` trước khi ghi (`event_schema.go:706-729`). Sửa này có lợi cho mọi đường, không chỉ nhập tay.

### 7.5 Chặn kết quả crawl về trễ

Trong `ProcessContentCallback`, sau khi lọc view ≤ 0 (`schedule.go:2292-2307`) và **trước** `ContentDAO().UpdateOne` (`:2343`):
- `D = StartOfDayHCM(callback.CreatedAt)`.
- Bỏ qua nếu content có daily `manualViewEntry` với ngày ≥ D, hoặc có `manual-view-entries` `applying`/`applied` với một ngày ≥ D. Vì khoảng nhập tay luôn kết thúc ở E_end (7.1 #4), mọi kết quả trễ của event đã nhập tay đều bị chặn.
- Khi bỏ qua: không `$set` statistic, không `CreateFlow`. Callback `completed`, `description = "Bỏ qua: ngày đã nhập tay"`. Callback giữ 3 tháng làm lịch sử (AC10).
- Bản ghi nhập tay chuyển `applying` **trước** bước `CreateView` đầu tiên, nên callback xử lý giữa chừng cũng bị chặn.

### 7.6 Truy vấn khoá đối soát

```
db.reconciliation.find({
  "conditions.events": eventId,
  "type": {$in: ["event-reward", "event-reward-statistic", "event-reward-milestone"]},
  "status": {$ne: "rejected"},
  "conditions.toAt": {$gte: startOfDayHCM(D)}
})
```

Có kết quả → khoá. Thông báo: `completed` → "Kỳ đối soát đã chốt"; `pending`, `processing`, `processed`, `running`, `run_failed` → "Kỳ đang đối soát". Truy vấn chạy trên collection `reconciliation`. Không dựa vào `conditions.fromAt` vì trường này không được ghi.

### 7.7 Màn đối soát

Danh sách và file xuất dòng đối soát thêm cột / bộ lọc "Có view nhập tay" (theo `event-rewards.fromManualViewEntry`), kèm link tới bản ghi nhập tay (người nhập, người duyệt, ảnh, `noNewReward`). Đáp ứng PRD "Báo cáo đối soát lọc riêng được view nhập tay".

## 8. Thông báo creator khi token hết hạn

- Gửi ở các chỗ **hệ thống** phát hiện hết hạn: `schedule.go:2232` (`isTokenExpired = true`), `GetAccessToken` ghi `inactive` (`pkg/public/service/content.go:496-506`), `RenewAccessToken` ghi `expired` (`internal/service/user_social.go`). Không gửi ở `InactiveUserTiktok` (2.2).
- Chống gửi trùng: update có điều kiện `tokenExpiredNotifiedAt` không tồn tại, đọc `MatchedCount`; khớp 1 document mới `Notification().Push`.
- Type mới `crawl_tiktok_token_expired` (`internal/constants/notification.go`). Trong `internal/service/notification.go`:
  - `notificationGetActionByType` thêm case `open_self_page`, `Value = "/lien-ket-tai-khoan"` (route trang Quản lý tài khoản, `creator-app/config/routes.ts:72-75`).
  - `GetAppResponse` thêm type mới vào switch `ClickAction` (`:189-197`) để push FCM mở đúng trang.
  - `Options` (`Title`, `Message`, `Text`) bắt buộc khác nil vì bị dereference ở `:138, 164, 203`.
- `Partner` trống: thông báo hiện ở mọi domain của creator. Creator-app không cần sửa (hiển thị theo `action`).
- Creator kết nối lại thì xoá `tokenExpiredNotifiedAt` (4.1). Không gửi email (AC24).

## 9. Phân quyền

| Mã | Nhãn | Cho phép |
| --- | --- | --- |
| `crawl_monitor.view` | Xem Theo dõi crawl | Tổng quan, danh sách, chi tiết, lịch sử, badge |
| `crawl_monitor.process` | Xử lý crawl | Crawl lại, nhận xử lý, Đã xử lý / Bỏ qua, chọn loại lỗi |
| `crawl_monitor.manual_view` | Nhập view tay | Xem trước, lưu nhập tay. `Money = true` |
| `bonus.approve` (có sẵn) | Duyệt thưởng | Duyệt / từ chối nhập tay; xem danh sách và chi tiết bản ghi nhập tay |

Việc phải làm:
- `internal/constants/permission.go`: hằng `Perm*` + `PermissionDef`. `*.view` tự suy ra từ quyền hành động (`ExpandImpliedView`).
- `pkg/admin/router/routeauth/registry_routes.go`: gắn route. Route `/:id` dùng guard phạm vi ADV kiểu `EventInScope` (`routeauth/partner_scope.go`). API danh sách và đếm (`overview`, `summary`, `items`, `manual-view`) ép `partner ∈ StaffInfo.Partners` như các màn admin khác (`AssignPartnerFilter`, AC28). Crawl lại theo event kiểm ADV của event.
- Role:
  - `admin` tự có quyền mới trong SeedRoles (`permissionsExcept`).
  - `tech_support` tự có `crawl_monitor.view` qua `viewPermissionsExcept`. Đề xuất giữ (chỉ xem).
  - Role vận hành: `view` → ops_manager, ops_content, ops_performance; `process` → ops_manager, ops_content; `manual_view` → ops_manager.
- Migration RBAC cho DB đang chạy (`pkg/admin/server/initialize/rbac_migrations.go`): release đang ở `rbac-v5`, nhưng develop đã dùng `rbac-v6`, `rbac-v7` cho MCN. **Lấy dấu kế tiếp sau mọi dấu đã có trên develop lúc merge** (hiện là `rbac-v8`), xếp sau MCN. Nội dung: Grant `admin` cả 3 mã; Grant `tech_support` `crawl_monitor.view`; Grant role vận hành theo dòng trên. SeedRoles chỉ dùng cho DB mới.
- `internal/constants/permission_docs.go`: thêm mục `permissionDocs` cho 3 mã (Detail, Screens); `crawl_monitor.manual_view` có Notes chứa "Liên quan tiền" (`TestPermissionDocsCoverCatalog`). Cân nhắc đưa `manual_view` vào `PermissionMakerCodes`.
- Test: cập nhật golden (`go test ./pkg/admin/router -run Golden -update`, review diff). Số mã ghi cứng ở `permission_test.go` và `permission_roles_test.go`: **cộng 3 vào số trên nhánh lúc merge** (sau MCN: 94 → 97, admin 74 → 77, tech_support 27 → 28), sửa comment tương ứng. `TestRBACMigrationsReproduceSeedRoles` phải xanh.
- FE: thêm 3 mã vào `PERMISSION_CODES` (`admin/src/utils/permission.ts:12`). Thiếu là route mở cho mọi người.
- Job nền dùng `StaffInfo{AllPartners: true}`.

## 10. Không để job chết lặng lẽ

- Timeout cho client Content Catcher: `resty.New().SetTimeout(30 * time.Second)` (`content_catcher/client.go:205`).
- Giữ `cron.WithLocation(l)`, thêm `cron.WithChain(cron.Recover(cron.DefaultLogger))` ở public và admin. Bỏ `WithLocation` là lịch chạy lệch 7 giờ.
- Kiểm lỗi `AddFunc`, log job không đăng ký được. Hai job hoa hồng chỉ log, không sửa (2.2).
- Job chạy mà không gửi được request nào: `crawl-job-runs` và batch ghi lại, Tổng quan hiện "Sự cố" (AC25).

## 11. API, màn hình, cron, triển khai

### 11.1 API admin (`/api/admin`)

| Method, path | Quyền | Ghi chú |
| --- | --- | --- |
| `GET /crawl-monitor/overview` | `crawl_monitor.view` | Lọc event, nguồn, ADV |
| `GET /crawl-monitor/summary` | `crawl_monitor.view` | Số "Sự cố" cho menu |
| `GET /crawl-monitor/items` | `crawl_monitor.view` | Lọc event, nguồn, lý do, ADV, trạng thái event (`eventEndAt`), trạng thái xử lý, loại lỗi, quá hạn. Xếp quá hạn trước rồi theo `dueAt` |
| `GET /crawl-monitor/items/:id` | `crawl_monitor.view` | Chi tiết, lịch sử, callback gần nhất |
| `POST /crawl-monitor/items/:id/claim` | `crawl_monitor.process` | Update có điều kiện `assignee` trống hoặc là mình → `in_progress`. `MatchedCount = 0` → "Đang được xử lý bởi …" (AC26) |
| `PATCH /crawl-monitor/items/:id` | `crawl_monitor.process` | Đặt `errorType`, ghi chú, ảnh, item vẫn mở. `private`, `not_exist`, `wrong_link`, `deleted` → `errorKind = creator_data`, `excludeFromSla = true` |
| `POST /crawl-monitor/items/:id/resolve` | `crawl_monitor.process` | `done` / `skipped` (AC30) |
| `POST /crawl-monitor/recrawl` | `crawl_monitor.process` | Mục 6 |
| `POST /crawl-monitor/manual-view/preview` | `crawl_monitor.manual_view` | Trả B, `manualAdjustTotal`, các ngày, `addView`, `needApproval`, lỗi điều kiện |
| `POST /crawl-monitor/manual-view` | `crawl_monitor.manual_view` | Lưu |
| `GET /crawl-monitor/manual-view`, `GET /crawl-monitor/manual-view/:id` | `crawl_monitor.view` hoặc `bonus.approve` | Lọc trạng thái, gồm `pending_approval` |
| `POST /crawl-monitor/manual-view/:id/approve`, `/reject` | `bonus.approve` | Mục 7.3 |

Mọi thao tác ghi trên item (`PATCH`, `resolve`, `recrawl` theo item, `manual-view`) đều yêu cầu `assignee` trống hoặc là mình. Ảnh upload trước qua `/admin/photo` của file service.

### 11.2 Màn hình admin

- Route mới trong `admin/config/routes.ts`, nhãn trong `admin/src/locales/vi-VN/menu.ts`, badge số "Sự cố".
- Một trang 3 tab: **Tổng quan**, **Cần xử lý**, **Nhập tay chờ duyệt**. Theo khuôn `admin/src/pages/user-partner` (tab theo quyền, Filter + `RcTableNew`).
- Drawer chi tiết video: lý do, ngày thiếu, lịch sử, callback gần nhất.
  - "Crawl lại", "Nhận xử lý", "Đã xử lý / Bỏ qua": event đang chạy (Crawl lại) và có `crawl_monitor.process`.
  - "Nhập view tay": event đã hết hạn **và** có `crawl_monitor.manual_view` (AC16).
- Form nhập tay: tổng view, giờ chụp, ảnh, các ngày (mặc định `missingDates`), bảng xem trước số chia từng ngày, `manualAdjustTotal`.

### 11.3 Cron mới

Mọi cron mới dùng `NewMutexWithExpiration` với thời hạn ≥ thời gian chạy tối đa, bỏ lượt nếu Redis chưa sẵn sàng.

| Service | Lịch | Job |
| --- | --- | --- |
| public | `0 * * * * *` | `ProcessRecrawlRequests` (6.1) |
| admin | `0 */10 * * * *` | Callback chờ quá 2 giờ (5.3) |
| admin | `0 0 13 * * *` | Ngày không có số (5.4) |
| admin | `0 5 * * * *` | Hạn, Quá hạn, tự đóng (5.5) |
| admin | `0 15 13 * * *`, `0 0 8 * * 1`, `0 0 8 1 * *` | Báo cáo ngày, tuần, tháng. Thêm unique `crawl-report-logs` |

### 11.4 Báo cáo email

- Gateway AccessTrade `POST /v1.0/partner/email/send` (`template_code`, `template_data`, `send_tos`), theo mẫu `notifyMismatches` (`pkg/admin/service/reconciliation_mismatch_notify.go:118-140`).
- Mã template đọc từ ENV `CRAWL_REPORT_TEMPLATE_DAILY/WEEKLY/MONTHLY`. Gateway không có tệp đính kèm: số liệu nằm trong nội dung, kèm link về màn hình.
- ENV `CRAWL_REPORT_TO` (mặc định `operation@interspace.vn`).
- Nội dung theo PRD. Tỉ lệ lỗi theo nguồn không tính lỗi dữ liệu creator. Tuần và tháng so với `metrics` kỳ trước trong `crawl-report-logs` (AC31, AC32).

### 11.5 Migration và lên prod

1. Index:
   - `contents-callback`: `{status, createdAt}`, `{batch, status}`, `{content, status}`.
   - `crawl-batches`: `{event, source, startedAt}`. `crawl-job-runs`: `{source, startedAt}`.
   - `crawl-monitor-items`: unique một phần `{content}`; `{partner, status, dueAt}`.
   - `manual-view-entries`: `{content, status}`.
   - `content-analytic-daily {content, date}` đã có (`internal/module/database/mongodb/index.go:197`).
2. Migration qua API job (dry-run, rồi chạy, theo dõi `GET /migration/jobs/:id`): khởi tạo `crawlState.lastSuccessRequestAt/Date` cho content thuộc event/mission đang chạy, lấy từ callback `completed` "Success" mới nhất của link; không có thì từ flow view cuối trong `content-follows` hoặc `content-follow-backups`. Không lấy daily cuối, vì daily có thể sinh từ Cộng trừ thủ công.
3. Migration RBAC (mục 9).
4. Seed `crawl-monitor-config`.
5. Lên P0a trước, chạy 2–3 ngày kiểm số liệu Tổng quan và job 13:00, rồi lên P0b.

### 11.6 Test

| Nhóm | Cách | AC |
| --- | --- | --- |
| Chia đều, điều kiện 7.1 | Unit | AC11, AC12, AC13, AC13b, AC14, AC17 |
| Ghi số nhập tay: thưởng, mốc (schema hết hạn), mission, ngân sách | Tích hợp Mongo thật, so với `backfill-daily-view` cùng input | AC9, AC19, AC20 |
| Duyệt, B đổi trong lúc chờ duyệt | Tích hợp | AC15 |
| Kết quả trễ sau nhập tay (cùng ngày và ngày trước) | Tích hợp | AC10, AC5 |
| Khoá đối soát đủ trạng thái | Tích hợp | AC12, AC13d |
| Job 13:00, chờ < 2 giờ, callback `waiting`, ngày kết thúc, content tạo giữa ngày | Tích hợp, đồng hồ giả | AC1–AC4, AC6, AC8, AC8b |
| Lý do lỗi từ callback | Unit trên từng nhánh 3.2 | AC21, AC24 |
| Job 04:30 rồi kiểm item còn mở | Tích hợp | AC22 |
| Hạn, Quá hạn, tự đóng, từ chối bài | Tích hợp | AC13c, AC13d, AC23 |
| Nút theo trạng thái event và quyền | API + FE | AC7, AC16, AC18 |
| Quyền, phạm vi ADV | Golden matrix + API danh sách | AC16, AC28 |
| Nhận xử lý đồng thời | Hai request song song | AC26 |
| Lịch sử thao tác | API | AC27 |
| Tổng quan, Sự cố, % cập nhật, lỗi dữ liệu creator | Tích hợp | AC25, AC29, AC30 |
| Thông báo token | Tích hợp: hai lần phát hiện chỉ một thông báo | AC24 |
| Báo cáo | Hộp thư test, kiểm không trùng | AC31, AC32 |

## 12. Quyết định và rủi ro

### 12.1 Quyết định

| Quyết định | Phương án bỏ | Lý do |
| --- | --- | --- |
| Nhập tay dùng hai hàm tách từ `backfill-daily-view`, lặp theo ngày | Đường ghi mới; `add-statistic` | Đường đã chạy prod; `add-statistic` chỉ ghi hôm nay |
| Khoá theo event khi ghi số | Khoá theo content | Mốc tính theo user × event; khoá content để lọt chi trùng mốc |
| Lọc schema mốc theo ngày D | Gọi `CheckPassSchemaByViewMilestone` | Hàm có sẵn không kiểm hạn schema, sai AC19 |
| Khoá đối soát theo mọi trạng thái trừ `rejected`, cộng thưởng `completed` | Chỉ `completed` như chữ PRD | Bản đang chạy đã chụp số tiền; thưởng `completed` bị ghi đè khi tính lại |
| Chặn kết quả trễ cho ngày ≤ ngày nhập tay cuối | Chỉ đúng ngày nhập tay | Kết quả trễ của ngày trước cũng làm sai delta |
| Crawl lại qua hàng đợi, chỉ chạy khi không có job crawl nào | Gọi job / `crawl-info` từ admin | Cờ chạy nằm trong process public; chung giới hạn 120 request/phút |
| `lastSuccessDate` trên content, ghi bằng `$max` | Quét callback mỗi ngày | Callback cũ không có content; xử lý không theo thứ tự |
| Batch chỉ cho cặp có content; "Không chạy" theo `crawl-job-runs` | Batch cho mọi event | Event không có content của nguồn bị báo Sự cố nhầm; event cuối vòng lặp bắt đầu muộn |

### 12.2 Rủi ro

| Rủi ro | Cách giảm |
| --- | --- |
| Ghi số ngày cũ sai làm lệch thưởng | Kiểm `daily.View.Value == addView`; kiểm lại B trước khi ghi; test so với backfill; `migrateHash` để hoàn tác |
| Cron chạy trùng nếu nhiều replica | Khoá Redis có thời hạn; update trạng thái có điều kiện; unique theo kỳ cho báo cáo |
| Số nhập tay đọc sau ngày kết thúc gồm view sau event | PRD đã chấp nhận; ảnh có giờ chụp |
| Content trùng link | Callback mới có `content`, không còn tra theo link |
| Ảnh bằng chứng có URL public như mọi ảnh upload admin khác | Không đưa thông tin nhạy cảm vào ảnh; đổi sang bucket private là việc chung của file service, ngoài phạm vi |
| Daily sau của content không dời `Begin/End` khi ghi ngày cũ (`content_analytic_daily.go:381-405`) | Chỉ ảnh hưởng hiển thị Begin/End; ghi nhận, không sửa trong P0 |
| Cộng trừ thủ công nạp mọi schema mốc active, không lọc hạn (`content_analytic_daily.go:159-190`), nên có thể chi mốc đã hết hạn | Hành vi có sẵn, ngoài phạm vi. Nhập tay đã lọc theo ngày D |

## Lịch sử thay đổi

| Phiên bản | Ngày | Nội dung |
| --- | --- | --- |
| 1.0 | 14/12/2026 | Bản đầu, theo PRD 1.6 và code `origin/release` |
| 1.3 | 14/12/2026 | Bỏ mục câu hỏi chờ chốt, thay bằng cách làm mặc định (khoá Redis cho cron, upload ảnh có sẵn, mã template email qua ENV, quyền theo mục 9) |
| 1.2 | 14/12/2026 | Kiểm chéo vòng 2: đánh giá Sự cố sau khi batch xong + ngưỡng số lỗi tối thiểu, batch theo job (tách TikTok self, bỏ recrawl), bỏ kết quả cũ về sau, crawl lại lọc lại event lúc gửi, khoảng nhập tay luôn tới E_end, gắn tag trước khi kiểm, đếm lại thưởng mốc trong khoá, giữ ngày đang đối soát, đồng bộ `eventEndAt`, nội dung `rbac-v8` và `permissionDocs`, tên collection thật |
| 1.1 | 14/12/2026 | Sửa theo kiểm chéo với code: ghi số lặp theo ngày như `runApply`, khoá theo event, lọc schema mốc theo ngày, khoá đối soát mọi trạng thái trừ `rejected`, chặn kết quả trễ ngày ≤ ngày nhập tay, token theo cả `status inactive/expired`, batch chỉ cho cặp có content, `crawl-job-runs`, callback `waiting` không tính thiếu số, truyền batch qua request log, quyền và migration RBAC đúng dấu, màn đối soát lọc view nhập tay |
