# Tech-spec: Theo dõi crawl

| Mục | Nội dung |
| --- | --- |
| Dự án | Ambassador – backend public, backend admin, admin web |
| Ngày | 25/12/2026 |
| Phiên bản | 1.2 |
| Trạng thái | Nháp |
| Code đối chiếu | `AT-Core/ambassador`, nhánh `release` @`bff5c8aea` |
| Đi kèm | [Yêu cầu](yeu-cau-2026-12-25.md), [Use case](usecase-theo-doi-crawl-2026-12-25.md), [Thực trạng code](thuc-trang-code-2026-12-25.md) |

Tài liệu này thay cho [thiet-ke-2026-12-25.md](thiet-ke-2026-12-25.md) (mô hình bảng trạng thái theo video `content-metrics-states`).

## 1. Tóm tắt

- Thêm bảng **`content-metrics-daily`**: mỗi video, mỗi ngày một dòng. Đầu ngày (00:05) tạo dòng cho mọi video cần lấy số, phân nhóm và ghi lý do. Trong ngày, job crawl, kết quả crawl, nộp bài và thao tác tay cập nhật dòng đó.
- **Không đổi cách job chọn video và gửi crawl.** Chỉ thêm bước ghi sau khi gửi, sau khi có kết quả. Ghi lỗi chỉ log, không chặn crawl.
- Màn hình chỉ đọc `content-metrics-daily`. Một job mới (00:05). Quét quá hạn chạy trong job có sẵn `ProcessContentCallback`.
- Không cần service mới, không cần dịch vụ trả phí.

## 2. Hiện trạng trên `release`

### 2.1 Lịch chạy

Khai báo ở `backend/pkg/public/schedule/schedule.go`, logic ở `backend/pkg/public/service/schedule.go`.

| Job | Giờ chạy | Nền tảng |
| --- | --- | --- |
| `CrawlDataContentTiktok` | 11:30, 23:30 | TikTok, bài không có `userSocial` |
| `CrawlDataContentTiktokSelf` | 10:00, 22:00 | TikTok, bài có `userSocial` |
| `CrawlDataContentFacebookPost` | 08:30, 20:30 | `facebook_post`, chỉ khi `Facebook.IsEnable` |
| `CrawlDataContent` | 07:00, 19:00 | `youtube`, `youtube_shorts` |
| `CrawlDataContentThreads` | 05:30, 17:30 | `threads` |
| `CrawlDataContentFacebook` | 04:00, 16:00 | `facebook`, `facebook_reels`, chỉ khi `Facebook.IsEnable` |
| `RetryFailedCrawlRequests` | mỗi 2 phút | Gửi lại request lỗi tạm thời, tối đa `V2RetryMax = 3`, cách `V2RetryInterval = 5 phút` |
| `ProcessContentCallback` | phút 50 mỗi giờ | Ghi kết quả crawl đã về vào bài |
| `RecheckVideoNotFound` | mỗi 3 giờ | Kiểm lại video TikTok `totalNotFound` 3–5 |

`instagram`, `instagram_reels`, `shopee` không có job crawl.

### 2.2 Job chọn video thế nào

```mermaid
flowchart TD
    A[Job bắt đầu] --> B{Facebook.IsEnable?<br/>chỉ 2 job Facebook}
    B -- tắt --> Z[Dừng]
    B -- bật / job khác --> C[Lấy events active, startAt <= now < endAt<br/>missions active, đang chạy, type = WithCrawl]
    C --> D{Có chương trình?}
    D -- không --> Z
    D -- có --> E[Từng chương trình: query contents<br/>source, status, totalNotFound, userSocial]
    E --> F[Mỗi lô 10 bài, theo _id]
    F --> G{Job TikTok đã liên kết?}
    G -- có --> H{Token hết hạn, social không active,<br/>không lấy được token?}
    H -- có --> I[continue: bỏ qua cả tài khoản]
    H -- không --> J
    G -- không --> J[Gửi Content Catcher V2 async, nghỉ 1 giây]
    J -- được --> K[Tạo contents-callback cho từng link]
    J -- lỗi tạm thời --> L[Lưu crawl-request-logs, retryStatus = pending]
```

Lọc ở ba chỗ:

| Lọc ở đâu | Điều kiện | Video có đi qua code của job không |
| --- | --- | --- |
| Đầu job | `Facebook.IsEnable` tắt (2 job Facebook); không có chương trình đang chạy | Không |
| Query chương trình | `events`, `missions` đang chạy; mission phải `MissionTypeByContentWithCrawl` | Không |
| Query `contents` | Bảng dưới | Không |
| Vòng `for` (chỉ TikTok đã liên kết) | `isTokenExpired = true`, `userSocial.status != active`, `GetAccessToken` lỗi | Có |
| Vòng `for` (mọi job) | Gửi lỗi thì `continue`, để job gửi lại xử lý | Có |

| Job | `contents.status` | Điều kiện thêm |
| --- | --- | --- |
| YouTube, Threads, Facebook, FB Post | `approved`, `waiting_approved` | |
| TikTok không liên kết | khác `rejected` | `totalNotFound < 3`, không có `userSocial` |
| TikTok đã liên kết | khác `rejected` | `totalNotFound < 3`, có `userSocial` |

- `contents.status` chỉ có ba giá trị (`ContentStatusInterface`, `backend/internal/constants/content.go:22`): `waiting_approved`, `approved`, `rejected`. Vì vậy mọi job lọc cùng một luật trạng thái.
- Job TikTok đã liên kết dùng câu gom `GetUserSocialAndContent` (`backend/internal/module/database/mongodb/aggregate_pipeline/content.go:54`): gom theo `userSocial`, chỉ trả danh sách link (`$addToSet`), không có id bài.
- `RecheckVideoNotFound`: video TikTok `totalNotFound` 3–5, khác `rejected`. Còn công khai thì đặt `totalNotFound = 0` (quay lại được crawl), không thì tăng 1. Từ 6 trở lên không còn được kiểm.

### 2.3 Kết quả crawl về

1. Content Catcher gọi API nhận callback (`POST`, `backend/pkg/public/router/content_callback.go`): lưu `contents-callback`, trạng thái `waiting`.
2. `ProcessContentCallback` (`schedule.go:2102`) lúc phút 50: lấy callback `waiting`, khớp bài theo link, rồi:

| Kết quả | Job làm gì | `contents-callback.status` |
| --- | --- | --- |
| Không tìm thấy bài, event, mission, user | Bỏ qua | `failed` |
| `statusCode = 401` | Đánh dấu tài khoản liên kết hết hạn | `failed_tiktok_unauthorized` |
| `statusCode` khác 1 | Không ghi view (`90` thì cập nhật bài) | `failed` |
| Không qua kiểm hashtag | Không ghi view | `completed` kèm ghi chú |
| View bằng 0 hoặc không có | Không ghi view | `failed` |
| Có view | Ghi `statistic.view.total`, flow, thưởng | `completed` |

Cuối job gọi `ProcessTiktokUnauthorized`. Callback về lúc nào thì view cũng chỉ vào bài ở lần chạy phút 50 kế tiếp.

### 2.4 Creator nộp bài

| | Event (`backend/pkg/public/service/content.go:41`) | Mission (`backend/pkg/public/service/mission.go:115`) |
| --- | --- | --- |
| Kiểm trước | Event đang chạy, nền tảng, gate email công ty, gate nhân viên, giới hạn bài mỗi ngày, tài khoản liên kết của chính người nộp | Nền tảng, gate email công ty. Câu kiểm mission còn chạy (`mission.go:126`) là `StartAt.After(now) && EndAt.Before(now)`, không bao giờ đúng nên không chặn |
| Crawl lúc nộp | Đồng bộ, 1 link. Instagram chỉ khi `Instagram.IsEnable`; Facebook, Facebook Reels chỉ khi `Facebook.IsEnable`; nếu không thì dữ liệu mặc định | `WithCrawl`, `WithLink`: như event, riêng Threads, Shopee dùng dữ liệu mặc định. `WithData`: không crawl, `source = "file"` |
| Crawl lỗi | Báo lỗi, không tạo bài | Như event |
| Tạo bài | `status = waiting_approved`, view từ lượt crawl (`content.go:436`) | `mission.go:392` (`WithCrawl`, `WithLink`), `mission.go:461` (`WithData`) |

Chỉ mission `WithCrawl` được job crawl về sau. Mission `WithLink` chỉ được crawl một lần lúc nộp.

### 2.5 Dữ liệu theo dõi hiện có và chỗ thiếu

- `crawl-request-logs`: URL đã gửi, request, response (đã che khoá), `retryStatus`; không có đối tác, chương trình, id bài; giữ 30 ngày.
- `contents-callback`: mỗi link một dòng, khớp bài theo link, lỗi là chữ tự do, không gắn request.
- Không có chỗ nào cho biết một video hôm nay có cần lấy số không, đã có số chưa, bị bỏ qua vì sao.

## 3. Kiến trúc mới

```mermaid
flowchart LR
    subgraph Public["Backend public (đang có)"]
        Daily["Job 00:05 tạo dòng (MỚI)"]
        Jobs["6 job crawl + job gửi lại"]
        Submit["Nộp bài vào event"]
        Proc["ProcessContentCallback<br/>+ quét quá hạn (THÊM)"]
        Rec["Package ghi theo dõi (MỚI)"]
    end
    subgraph Admin["Backend admin (đang có)"]
        Manual["Cập nhật thông số, Cộng trừ,<br/>Bù view, Crawl lại"]
        MonAPI["API Theo dõi crawl (MỚI)"]
    end
    Web["Admin web: menu Theo dõi crawl (MỚI)"]
    CC["Content Catcher V2"]
    subgraph DB["MongoDB"]
        CMD[("content-metrics-daily (MỚI)")]
        Logs[("crawl-request-logs (đang có)")]
        Cb[("contents-callback (đang có)")]
    end
    Jobs --> CC
    CC --> Cb
    Proc --> Cb
    Daily --> Rec
    Jobs --> Rec
    Submit --> Rec
    Proc --> Rec
    Manual --> Rec
    Rec --> CMD
    Web --> MonAPI
    MonAPI --> CMD
    MonAPI --> Logs
    classDef new fill:#d4f7dc,stroke:#2e8b57
    class Daily,Rec,MonAPI,Web,CMD new
```

Mọi lệnh ghi đi qua một package dùng chung (đề xuất `internal/service/crawlmonitor`).

## 4. Data model

### 4.1 `content-metrics-daily` (mới)

Khoá duy nhất `{content, date}`. `date` = đầu ngày giờ HCM (`util.TimeStartOfDayInHCM`).

| Field | Kiểu | Ý nghĩa |
| --- | --- | --- |
| `content` | ObjectID | Video |
| `date` | time | Ngày |
| `partner` | ObjectID | Đối tác, chép từ `contents.partner` |
| `event` | ObjectID | Event, chép từ `contents.event` |
| `source`, `user`, `userSocial`, `link` | | Chép từ bài để lọc, hiện danh sách |
| `metricsType` | enum | Cách lấy số của video: `MANUAL` hoặc tên job (`JOB_CrawlDataContentTiktok`, `JOB_CrawlDataContentTiktokSelf`, `JOB_CrawlDataContentFacebookPost`, `JOB_CrawlDataContent`, `JOB_CrawlDataContentThreads`, `JOB_CrawlDataContentFacebook`) |
| `group` | enum | Nhóm đầu ngày, mục 5 |
| `state` | enum | `NONE`, `CRAWLING`, `RETRYING`, `SUCCESS`, `MANUAL_SUCCESS`, `FAILED`, `IGNORED`; mục 6 |
| `needAction` | bool | Dòng cần vận hành xử lý, mục 6.4 |
| `reason` | enum | Lý do bỏ qua hoặc lỗi, mục 6.3 |
| `errorMessage` | string | Câu lỗi gốc gần nhất |
| `runs` | array | Từng lượt lấy số trong ngày, mục 4.2 |
| `sentCount`, `successCount`, `failCount`, `timeoutCount`, `manualCount` | int | Bộ đếm trong ngày |
| `lastSentAt`, `lastRequestId` | | Lượt gửi gần nhất |
| `view` | int | View sau lần lấy số gần nhất |
| `lastAutoUpdatedAt` | time | Lần crawl có view gần nhất, **mang sang từ dòng hôm trước** |
| `lastManualUpdatedAt` | time | Lần cập nhật tay gần nhất, mang sang từ dòng hôm trước |
| `createdAt`, `updatedAt` | time | |

- Index: `{content, date}` duy nhất; `{date, partner, event, state}`; `{state, reason, date}` (thống kê lý do); `{state, lastSentAt}` (quét quá hạn); `{needAction, partner, event, content}` (Màn 3); `{runs.requestId}` (khớp kết quả).
- Giữ 90 ngày (TTL theo `date`).
- `lastAutoUpdatedAt`, `lastManualUpdatedAt` mang sang ngày sau nên không cần bảng riêng theo video.

### 4.2 `runs`: từng lượt trong ngày

Mỗi lượt một phần tử, tối đa vài phần tử mỗi ngày (2 lượt job, cộng nộp bài, crawl lại, nhập tay).

| Field | Ý nghĩa |
| --- | --- |
| `kind` | Lượt job: `JOB_CrawlDataContentTiktok_1130`, `JOB_CrawlDataContentTiktok_2330`… (tên job + giờ chạy theo lịch). Khác: `SUBMIT`, `ADMIN_RECRAWL`, `MANUAL_INPUT` |
| `requestId` | `res.Data.RequestID` của Content Catcher (lượt job); gửi lại thì thay bằng id mới |
| `sentAt`, `resolvedAt` | |
| `state` | `CRAWLING`, `RETRYING`, `SUCCESS`, `FAILED` |
| `reason`, `view` | |

Job chạy bằng tay (`/api/public/schedules/*`, chỉ mở ở develop, staging) ghi `kind` có hậu tố `_MANUAL_RUN`.

## 5. Phân loại đầu ngày

Tập video: bài `status != rejected` thuộc event đang chạy (`status = active`, `startAt <= now < endAt`). Không theo dõi bài của mission. Không có chương trình bắt đầu hay kết thúc giữa ngày, nên lấy theo thời điểm 00:05.

Xét từ trên xuống, gặp dòng đầu tiên đúng thì lấy:

| # | `group` | Điều kiện | `state` | `reason` |
| --- | --- | --- | --- | --- |
| 1 | `MANUAL` | `instagram`, `instagram_reels`, `shopee` | `NONE` | `manual_source` |
| 2 | `MANUAL` | `facebook`, `facebook_reels`, `facebook_post` và `Facebook.IsEnable = false` | `NONE` | `source_disabled` |
| 3 | `USER_SOCIAL` | TikTok có `userSocial`, tài khoản liên kết không còn | `IGNORED` | `social_missing` |
| 4 | `USER_SOCIAL` | `userSocial.status != active` | `IGNORED` | `social_inactive` |
| 5 | `USER_SOCIAL` | `isTokenExpired = true` | `IGNORED` | `token_expired` |
| 6 | `LINK_RECHECKING` | TikTok, `totalNotFound` 3–5 | `IGNORED` | `not_found_rechecking` |
| 7 | `LINK_CHECK` | TikTok, `totalNotFound >= 6` | `IGNORED` | `not_found_check_link` |
| 8 | `WAIT_CRAWL` | Còn lại | `NONE` | |

```
func Classify(content, ctx) (group, state, reason):
    if content.source in [instagram, instagram_reels, shopee]:  return MANUAL, NONE, manual_source
    if content.source in [facebook, facebook_reels, facebook_post] and !ctx.facebookEnabled:
                                                                  return MANUAL, NONE, source_disabled
    if content.source == tiktok and content.userSocial != nil:
        s = ctx.userSocials[content.userSocial]
        if s == nil:                 return USER_SOCIAL, IGNORED, social_missing
        if s.status != active:       return USER_SOCIAL, IGNORED, social_inactive
        if s.isTokenExpired:         return USER_SOCIAL, IGNORED, token_expired
    if content.source == tiktok and 3 <= content.totalNotFound <= 5:
                                     return LINK_RECHECKING, IGNORED, not_found_rechecking
    if content.source == tiktok and content.totalNotFound >= 6:
                                     return LINK_CHECK, IGNORED, not_found_check_link
    return WAIT_CRAWL, NONE, ""
```

- Nhóm `MANUAL` gồm cả bài `waiting_approved` (founder 25/12).
- Không phân loại lại trong ngày. Ngoại lệ duy nhất: job TikTok đã liên kết không lấy được token thì chuyển `USER_SOCIAL` / `token_unavailable` (mục 7).
- `LINK_CHECK`: vận hành kiểm link, thường dẫn tới huỷ bài; bài `rejected` thì từ hôm sau không còn dòng.
- Nhóm `USER_SOCIAL` sẽ được sửa lại sau (báo creator, UC-21).

## 6. Trạng thái dòng

### 6.1 Luật

- Trong ngày chỉ cần **một lượt thành công là `SUCCESS`**. Khi đã `SUCCESS`, các lượt sau chỉ cộng bộ đếm và thêm `runs`, không đổi `state`, `reason`.
- Lượt crawl lúc nộp bài có số thật tính là một lượt thành công.
- Nhập tay, Crawl lại ghi được view thì dòng thành `MANUAL_SUCCESS`, trừ khi đã `SUCCESS` (giữ `SUCCESS`). Áp cả cho dòng `IGNORED`, `FAILED`.
- Dòng `MANUAL_SUCCESS` mà sau đó có lượt crawl có view thì thành `SUCCESS`.

### 6.2 Chuyển trạng thái

```mermaid
stateDiagram-v2
    [*] --> NONE: WAIT_CRAWL, MANUAL
    [*] --> IGNORED: USER_SOCIAL, LINK_*
    NONE --> CRAWLING: job gửi được
    NONE --> RETRYING: gửi lỗi tạm thời
    RETRYING --> CRAWLING: gửi lại được
    RETRYING --> FAILED: hết lượt, event hết hạn
    CRAWLING --> SUCCESS: có view
    CRAWLING --> FAILED: báo lỗi, quá 2 giờ
    FAILED --> CRAWLING: lượt sau gửi được
    FAILED --> SUCCESS: kết quả muộn có view
    NONE --> SUCCESS: nộp bài có số
    NONE --> IGNORED: không lấy được token
    NONE --> MANUAL_SUCCESS: nhập tay, crawl lại
    FAILED --> MANUAL_SUCCESS: nhập tay, crawl lại
    IGNORED --> MANUAL_SUCCESS: nhập tay, crawl lại
    MANUAL_SUCCESS --> SUCCESS: lượt crawl có view
    SUCCESS --> SUCCESS: lượt sau, chỉ cộng bộ đếm
```

### 6.3 Lý do (`reason`)

| `state` | `reason` | Nguồn |
| --- | --- | --- |
| `NONE` | `manual_source`, `source_disabled` | Phân loại đầu ngày |
| `IGNORED` | `social_missing`, `social_inactive`, `token_expired`, `not_found_rechecking`, `not_found_check_link` | Phân loại đầu ngày |
| `IGNORED` | `token_unavailable` | Vòng `for` job TikTok đã liên kết |
| `FAILED` | `send_failed` | Gửi lỗi không gửi lại được, hoặc hết 3 lượt |
| `FAILED` | `retry_expired` | Chương trình hết hạn khi đang chờ gửi lại |
| `FAILED` | `tiktok_unauthorized` (401), `provider_error` (statusCode khác 1), `zero_views`, `empty_views`, `content_not_matched` (không tìm thấy bài, event, mission, user) | `ProcessContentCallback` |
| `FAILED` | `timeout` | Quá 2 giờ không có kết quả |

Bài không qua kiểm hashtag: callback vẫn `completed` nhưng không ghi view. Đề xuất ghi `FAILED` / `hashtag_invalid` để vận hành thấy; cần chốt (mục 12).

### 6.4 Cần xử lý (`needAction`)

```
needAction = (group == MANUAL and state not in [SUCCESS, MANUAL_SUCCESS])
             or state in [FAILED, IGNORED]
```

| Trường hợp | `needAction` |
| --- | --- |
| Nhóm `MANUAL` chưa nhập | `true` |
| Nhóm `MANUAL` đã nhập (`MANUAL_SUCCESS`) | `false` |
| `FAILED` | `true`; crawl lại được hoặc nhập tay thì về `false` |
| `IGNORED` (`USER_SOCIAL`, `LINK_RECHECKING`, `LINK_CHECK`) | `true`; nhập tay được thì về `false` |
| `NONE`, `CRAWLING`, `RETRYING` của `WAIT_CRAWL` | `false` (đang chờ) |
| `SUCCESS` | `false` |

- Tính lại ở mọi điểm ghi làm đổi `state` (cùng hàm trong package ghi theo dõi).
- **Đóng cờ hằng ngày** (bước cuối của job 00:05): dòng `needAction = true` thuộc event có `endAt` cũ hơn 3 ngày, hoặc bài đã `rejected`, đặt `needAction = false`.
- Dòng `WAIT_CRAWL` ở `NONE` cả ngày (job không chạy) ra `false`; hiếm, chỉ khi job lỗi hoặc bị dừng.

## 7. Điểm ghi

| Điểm trong code | Ghi gì |
| --- | --- |
| Job mới 00:05 | Upsert dòng hôm nay cho tập video mục 5; mang sang `lastAutoUpdatedAt`, `lastManualUpdatedAt` từ dòng gần nhất; tính `needAction`. Sau đó đóng cờ dòng cũ (mục 6.4) |
| `content.go:436` (sau `InsertOne`, nộp bài vào event) | Upsert dòng hôm nay; lượt crawl có số thật thì `SUCCESS`, `runs` kind `SUBMIT` |
| 6 job crawl, sau `GetDataV2` | Mỗi bài: `sentCount++`, `lastSentAt`, `lastRequestId`, thêm `runs`; `CRAWLING` hoặc `RETRYING`, `FAILED` / `send_failed` |
| Job TikTok đã liên kết, nhánh không lấy được token | Dòng các bài của tài khoản đó: `USER_SOCIAL`, `IGNORED`, `token_unavailable`. Câu gom phải trả thêm id bài |
| `RetryFailedCrawlRequests` (`schedule_crawl_retry.go:38`) | Gửi lại được: `CRAWLING`; hết lượt: `send_failed`; hết hạn: `retry_expired`. |
| `ProcessContentCallback`, từng nhánh kết quả | Tìm dòng theo `runs.requestId` + `content`; `SUCCESS` hoặc `FAILED` + `reason` |
| `ProcessContentCallback`, sau khi xử lý callback | Dòng `CRAWLING` có `lastSentAt` quá 2 giờ: `FAILED` / `timeout`, `timeoutCount++` |
| Admin: Cập nhật thông số, Cộng trừ thủ công, Bù view, Crawl lại | Ghi được view thì upsert dòng hôm nay: `manualCount++`, `lastManualUpdatedAt`, `MANUAL_SUCCESS` (giữ `SUCCESS` nếu đã có), `runs` kind `MANUAL_INPUT` hoặc `ADMIN_RECRAWL` |

- Callback hiện khớp bài theo link. Dòng theo dõi tìm theo `requestId` + `content`, để một link thuộc nhiều bài không ghi nhầm dòng. Ngày của dòng là ngày gửi, nên lượt 23:30 có kết quả sau 0h vẫn vào dòng hôm trước.
- Mỗi lô 10 bài ghi một lần (bulk). Lỗi ghi chỉ log.

## 8. Sequence

### Luồng 1: Đầu ngày tạo dòng (job mới, 00:05)

```mermaid
sequenceDiagram
    autonumber
    participant Daily as Job tạo dòng 00:05 (mới)
    participant DB as MongoDB

    Daily->>DB: events active, startAt <= now < endAt
    Daily->>DB: Nạp cấu hình Facebook.IsEnable, user-socials của các bài TikTok
    loop Mỗi lô 1.000 contents thuộc các event trên, status != rejected
        Daily->>Daily: Phân loại group, state, reason (bảng phân loại)
        Daily->>DB: Upsert content-metrics-daily theo {contentId, date hôm nay}
    end
    Note over Daily,DB: Chạy lại cùng ngày không tạo dòng trùng
```

### Luồng 2: Creator nộp bài

```mermaid
sequenceDiagram
    autonumber
    actor Creator
    participant API as Backend public (Content.Create)
    participant CC as Content Catcher V2
    participant DB as MongoDB

    Creator->>API: Nộp link vào event
    API->>API: Kiểm event, nền tảng, gate, trùng link (như hiện nay)
    API->>CC: Crawl đồng bộ 1 link (như hiện nay)
    alt Crawl lỗi
        API-->>Creator: Báo lỗi, không tạo bài, không có dòng
    else Có dữ liệu
        API->>DB: Tạo contents, status = waiting_approved (như hiện nay)
        API->>DB: Upsert content-metrics-daily hôm nay: group theo bảng phân loại
        alt Lượt crawl có số thật
            API->>DB: state = SUCCESS, successCount = 1, lastSuccessAt, view
        else Dữ liệu mặc định (Instagram, Facebook đang tắt)
            API->>DB: state = NONE
        end
        API-->>Creator: Nộp thành công
    end
```

### Luồng 3: Job crawl theo lịch và job gửi lại

```mermaid
sequenceDiagram
    autonumber
    participant Job as 6 job crawl theo lịch
    participant Retry as Job gửi lại 2 phút
    participant CC as Content Catcher V2
    participant DB as MongoDB

    Note over Job,CC: Chọn video và gửi giữ nguyên như hiện nay
    opt Job TikTok đã liên kết, không lấy được access token
        Job->>DB: Dòng của các bài thuộc userSocial đó: group = USER_SOCIAL, state = IGNORED, reason = token_unavailable
    end
    loop Mỗi lô 10 bài
        Job->>CC: Gửi request (như hiện nay)
        alt Gửi được
            Job->>DB: sentCount++, lastSentAt, lastRequestId, thêm runs (kind = tên job + giờ chạy), state = CRAWLING nếu chưa SUCCESS
        else Lỗi mạng, 429, 5xx
            Job->>DB: sentCount++, lastSentAt, state = RETRYING nếu chưa SUCCESS
        else Lỗi không gửi lại được
            Job->>DB: failCount++, reason = send_failed, state = FAILED nếu chưa SUCCESS
        end
    end

    Retry->>CC: Gửi lại request đang chờ (như hiện nay)
    alt Gửi lại được
        Retry->>DB: lastRequestId mới, state = CRAWLING nếu chưa SUCCESS
    else Hết 3 lượt
        Retry->>DB: failCount++, reason = send_failed, state = FAILED nếu chưa SUCCESS
    else Chương trình đã hết hạn
        Retry->>DB: reason = retry_expired, state = FAILED nếu chưa SUCCESS
    end
```

### Luồng 4: Kết quả crawl về

```mermaid
sequenceDiagram
    autonumber
    participant CC as Content Catcher V2
    participant CB as API nhận callback
    participant Proc as ProcessContentCallback (phút 50 mỗi giờ)
    participant DB as MongoDB

    CC->>CB: Kết quả từng link
    CB->>DB: contents-callback (như hiện nay)
    Proc->>DB: Đọc callback, khớp bài, ghi view, flow, thưởng (như hiện nay)
    Proc->>DB: Tìm dòng daily theo requestId + contentId (ngày = ngày gửi)
    alt Có số view
        Proc->>DB: successCount++, lastSuccessAt, view, state = SUCCESS
    else Báo lỗi (token, không tìm thấy, view 0 hoặc rỗng, lỗi nhà cung cấp)
        Proc->>DB: failCount++, reason, câu lỗi gốc, state = FAILED nếu chưa SUCCESS
    end
    Note over Proc,DB: Lượt 23:30 có kết quả sau 0h vẫn ghi vào dòng của ngày gửi
```

### Luồng 5: Quét quá hạn (trong `ProcessContentCallback`)

```mermaid
sequenceDiagram
    autonumber
    participant Proc as ProcessContentCallback (phút 50 mỗi giờ)
    participant DB as MongoDB

    Proc->>DB: Xử lý callback đang chờ (luồng 4)
    Proc->>DB: Sau đó: dòng daily state = CRAWLING có lastSentAt quá 2 giờ
    loop Mỗi dòng quá hạn
        Proc->>DB: timeoutCount++, reason = timeout, state = FAILED
    end
    Note over Proc,DB: Kết quả về muộn ở lần chạy sau: timeoutCount--, rồi ghi như luồng 4
```

### Luồng 6: Nhập tay và Crawl lại

```mermaid
sequenceDiagram
    autonumber
    actor Ops as Vận hành
    participant Admin as Backend admin
    participant DB as MongoDB

    alt Cập nhật thông số, Cộng trừ thủ công, Bù view
        Ops->>Admin: Nhập số
        Admin->>DB: Ghi view (như hiện nay)
    else Crawl lại
        Ops->>Admin: Bấm Crawl lại
        Admin->>Admin: Crawl đồng bộ, ghi view nếu có số (như hiện nay)
    end
    opt Đã ghi được view vào bài
        Admin->>DB: Upsert dòng daily hôm nay: runs (MANUAL_INPUT hoặc ADMIN_RECRAWL), manualCount++, lastManualAt, view, state = MANUAL_SUCCESS nếu chưa SUCCESS
    end
```

### Luồng 7: Đóng cờ cần xử lý (trong job 00:05)

```mermaid
sequenceDiagram
    autonumber
    participant Daily as Job 00:05
    participant DB as MongoDB

    Daily->>DB: Tạo dòng hôm nay (luồng 1), tính needAction từng dòng
    Daily->>DB: events có endAt < now - 3 ngày
    Daily->>DB: Dòng needAction = true thuộc các event đó: needAction = false
    Daily->>DB: Dòng needAction = true có content đang rejected
    Daily->>DB: Các dòng đó: needAction = false
    Note over Daily,DB: Mọi điểm ghi khác tính lại needAction mỗi khi state đổi
```

### Luồng 8: Màn Content

```mermaid
sequenceDiagram
    autonumber
    actor Ops as Vận hành
    participant Web as Admin web
    participant API as API Theo dõi crawl
    participant DB as MongoDB

    Ops->>Web: Mở màn Content, chọn đối tác, event, nền tảng, nhóm
    Web->>API: GET /contents
    alt Thiếu quyền hoặc đối tác ngoài phạm vi
        API-->>Web: 403
    else Hợp lệ
        API->>DB: Aggregate content-metrics-daily: match needAction = true và bộ lọc
        API->>DB: Group theo content: số ngày, sum sentCount, successCount, failCount, timeoutCount, manualCount, max lastAutoUpdatedAt, max lastManualUpdatedAt, nhóm và trạng thái ngày gần nhất
        API->>DB: Sắp lastAutoUpdatedAt tăng dần (chưa có lên đầu), phân trang
        API->>DB: Nạp thông tin bài, creator, event để hiện
        API-->>Web: Danh sách content
    end
```

## 9. Màn hình theo dõi

Cả ba màn chỉ đọc `content-metrics-daily`. Bộ lọc chung: đối tác (`partner`), event (`event`), khoảng ngày (`date` from–to, mặc định 7 ngày gần nhất, tối đa 90). Người xem chỉ thấy đối tác trong phạm vi được phân.

### 9.1 Màn 1: Sức khoẻ

**Thẻ số**

| Thẻ | Công thức |
| --- | --- |
| Tổng số bài đăng | Số bài khác nhau có dòng trong khoảng lọc |
| Mỗi `state` một thẻ (`SUCCESS`, `MANUAL_SUCCESS`, `FAILED`, `IGNORED`, `NONE`, `CRAWLING`, `RETRYING`) | Số bài đang ở `state` đó, lấy theo **dòng của ngày gần nhất** trong khoảng mà bài có dòng |

Tổng các thẻ trạng thái bằng thẻ tổng.

**Biểu đồ theo ngày**

- Trục ngang là ngày trong khoảng lọc, trục dọc là số dòng.
- Mỗi `state` một đường, một màu; thêm một đường tổng (số dòng của ngày), một màu riêng.
- Video chỉ được đếm ở ngày có dòng: hết event thì từ hôm sau không còn.

**Thống kê theo lý do**

Hai bảng, mỗi lý do một dòng, đếm số dòng trong khoảng lọc, nhiều nhất lên trước:

| Bảng | Lấy dòng | Ví dụ lý do |
| --- | --- | --- |
| Lỗi | `state = FAILED` | `send_failed`, `retry_expired`, `tiktok_unauthorized`, `provider_error`, `zero_views`, `empty_views`, `content_not_matched`, `timeout` |
| Bỏ qua | `state = IGNORED` | `social_missing`, `social_inactive`, `token_expired`, `token_unavailable`, `not_found_rechecking`, `not_found_check_link` |

Bấm một lý do thì mở Màn 2 đã lọc sẵn `state` và `reason` đó.

```
cards:   group by content, keep the row with max(date) in range -> count by state; total = count(distinct content)
chart:   group by date, state -> count;  total per date = count rows
reasons: match state in [FAILED, IGNORED] -> group by state, reason -> count, sort desc
```

### 9.2 Màn 2: Lượt

- Danh sách dòng `content-metrics-daily`, **mới nhất trước** (`date` giảm dần, rồi `updatedAt` giảm dần), phân trang.
- Lọc: đối tác, event, `state`, khoảng ngày. Lọc thêm `reason` (để đi từ Màn 1 sang).
- Mỗi dòng: ngày, bài (link, tiêu đề), creator, đối tác, event, nền tảng, `group`, `state`, `reason` kèm câu lỗi gốc, view, số lần gửi / thành công / lỗi / quá hạn / thủ công trong ngày, lần cập nhật tự động gần nhất, lần thủ công gần nhất.
- Mở một dòng: các lượt trong ngày (`runs`): giờ chạy, job, `state`, `reason`, view.

### 9.3 Màn 3: Content

Mỗi bài một dòng, gom các dòng theo dõi `needAction = true` của bài. Lọc: đối tác, event, nền tảng, nhóm.

```
match   needAction = true, partner, event, source, group (bộ lọc)
group   by content:
          days          = count rows
          sentCount     = sum(sentCount)
          successCount  = sum(successCount)
          failCount     = sum(failCount)
          timeoutCount  = sum(timeoutCount)
          manualCount   = sum(manualCount)
          lastSuccessAt = max(lastAutoUpdatedAt)
          lastManualAt  = max(lastManualUpdatedAt)
          latest        = group, state, reason of the row with max(date)
sort    lastSuccessAt asc, nil first
```

- Mỗi dòng: bài, creator, đối tác, event, nền tảng, nhóm / trạng thái / lý do ngày gần nhất, số ngày cần xử lý, các tổng, lần có số tự động và thủ công gần nhất.
- Bấm một bài thì sang Màn 2 lọc theo bài đó.
- Bài ra khỏi màn khi mọi dòng của bài về `needAction = false` (đã có số, event kết thúc quá 3 ngày, hoặc bài bị huỷ).

### 9.4 API admin

Đặt ở `/api/admin/crawl-monitor`. Quyền mới `crawl_monitor.view`, khai ở `internal/constants/permission.go`, `permission_docs.go`, gắn route ở `pkg/admin/router/routeauth/registry_routes.go`. Phạm vi đối tác lọc bằng `AssignPartnerFilter` (`internal/model/mg/staff_scope.go`).

| API | Đầu vào | Đầu ra |
| --- | --- | --- |
| `GET /health` | `partner`, `event`, `fromDate`, `toDate` | `cards` (tổng, từng `state`), `chart` (mỗi ngày: số theo `state` và tổng), `reasons` (lỗi, bỏ qua) |
| `GET /runs` | `partner`, `event`, `state`, `reason`, `content`, `fromDate`, `toDate`, `page`, `limit` | Danh sách dòng mới nhất trước, kèm `runs` |
| `GET /contents` | `partner`, `event`, `source`, `group`, `page`, `limit` | Danh sách bài cần xử lý, mục 9.3 |

Lỗi: 400 khi khoảng quá 90 ngày hoặc `fromDate > toDate`; 403 thiếu quyền hoặc đối tác ngoài phạm vi.

## 10. Dung lượng, rủi ro

- `content-metrics-daily`: số bài của event đang chạy mỗi ngày × 90. Ví dụ 20.000 bài: 1,8 triệu dòng, khoảng 1 KB mỗi dòng kể cả `runs` → khoảng 2 GB kể cả index. **Cần đếm số bài thuộc event đang chạy trên production.**
- Màn 1, 7 ngày × 20.000 dòng: ba câu gom có index `{date, partner, event, state}`, dự kiến dưới 1 giây; chậm thì thêm bảng tổng hợp theo ngày.

| Rủi ro | Cách giảm |
| --- | --- |
| Ghi theo dõi làm chậm job crawl | Ghi theo lô; lỗi ghi chỉ log; đo thời gian job trên bản sao dữ liệu |
| Job 00:05 đọc nhiều bài | Chỉ lấy trường cần, đi theo `_id`, upsert theo lô 1.000 |
| Đổi câu gom của job TikTok đã liên kết để có id bài | Chỉ thêm trường trả về, giữ `$addToSet` link để không đổi danh sách gửi; có test |
| Kết quả về khớp sai dòng khi một link thuộc nhiều bài | Khớp bằng `requestId` + `content` |

## 11. Tương thích ngược, migration, quay lại

- Chỉ thêm một collection mới, không thêm trường vào collection cũ, không đổi điều kiện chọn video hay cách gửi.
- Số liệu chỉ tính từ ngày lên tính năng (founder 25/12). Lần chạy 00:05 đầu tiên tạo dòng; `lastAutoUpdatedAt`, `lastManualUpdatedAt` của ngày đầu điền một lần từ `content-follows`, `content-follow-backups`, `content-manual-follows` (giờ mới nhất theo bài).
- Quay lại: ẩn menu, tắt job 00:05, bỏ lệnh ghi; xoá `content-metrics-daily` nếu cần. Không ảnh hưởng view, thưởng.

## 12. Quyết định

Founder đã chốt (25/12):

| Quyết định |
| --- |
| Bảng theo dõi theo ngày, mỗi bài mỗi ngày một dòng, tạo lúc 00:05; lưu `partner`, `event` để lọc |
| Tập bài: event đang chạy, bài khác `rejected`; bài mới nộp cũng tạo dòng; không theo dõi mission |
| Không có event bắt đầu, kết thúc giữa ngày; không phân loại lại trong ngày |
| Facebook đang tắt thì vào nhóm nhập tay |
| Tài khoản liên kết không còn, không lấy được token: vào nhóm `USER_SOCIAL`; nhóm này sửa lại sau |
| `totalNotFound` 3–5: hệ thống tự kiểm; từ 6: vận hành kiểm link |
| Nhóm nhập tay gồm cả bài `waiting_approved` |
| Một lượt thành công trong ngày là thành công |
| Lượt crawl lúc nộp bài tính thành công |
| Phân biệt từng lượt chạy theo tên job và giờ chạy |
| Quét quá hạn chạy trong `ProcessContentCallback` |
| Màn 1: thẻ số theo `state`, biểu đồ theo ngày, thống kê lỗi và bỏ qua theo lý do |
| Màn 2: danh sách dòng theo dõi, mới nhất trước, lọc đối tác, event, `state`, ngày |
| Nhập tay có trạng thái riêng `MANUAL_SUCCESS` |
| Cờ `needAction`: nhóm `MANUAL` chưa có số, hoặc `FAILED`, `IGNORED`; đóng cờ hằng ngày khi event kết thúc quá 3 ngày hoặc bài bị huỷ |
| Màn 3: gom theo bài các dòng `needAction = true`, tổng bộ đếm, lần có số gần nhất |
| Giữ 90 ngày; số từ ngày lên tính năng; tính cả Crawl lại và nhập tay khi ghi được vào bài |
| Không đổi cách job chọn video và gửi crawl |

Còn chờ:

1. Thẻ số Màn 1 tính theo bài khác nhau, trạng thái lấy ở ngày gần nhất (như 9.1), hay đếm số dòng của cả khoảng?
2. Ngưỡng quá hạn: đề xuất 2 giờ.
3. Bài không qua kiểm hashtag (callback `completed` nhưng không ghi view): đề xuất ghi `FAILED` / `hashtag_invalid`.
4. Bài đã có lại số tự động thì đóng cờ các dòng ngày trước: đề xuất có.
5. Cờ dạng `bool` hay enum ghi lý do đóng cờ (`CLOSED_EVENT_ENDED`, `CLOSED_REJECTED`, `CLOSED_RECOVERED`): đề xuất enum.

## 13. Đối chiếu use case

| Use case | Mục |
| --- | --- |
| UC-15 Tạo dòng đầu ngày | 4.1, 5, 7, sequence luồng 1 |
| UC-16 Phân nhóm, ghi lý do | 5, 6.3 |
| UC-17 Tạo dòng khi nộp bài | 2.4, 7, sequence luồng 2 |
| UC-18 Ghi tiến trình crawl | 4.2, 6, 7, sequence luồng 3, 4 |
| UC-19 Kết quả muộn về đúng ngày | 7, sequence luồng 4 |
| UC-09 Quá hạn 2 giờ | 6.3, 7, sequence luồng 5 |
| UC-20 Không lấy được token | 5, 7, sequence luồng 3 |
| UC-10 Lần cập nhật tự động, thủ công | 4.1, 7, sequence luồng 6 |
| UC-01 Màn Sức khoẻ | 9.1, API `GET /health` |
| UC-22 Thống kê lỗi, bỏ qua theo lý do | 9.1, API `GET /health` |
| UC-23 Màn Lượt | 9.2, API `GET /runs` |
| UC-24 Màn Content | 9.3, API `GET /contents`, sequence luồng 8 |
| UC-25 Đánh dấu cần xử lý | 6.4, 7 |
| UC-26 Đóng cờ hằng ngày | 6.4, sequence luồng 7 |
