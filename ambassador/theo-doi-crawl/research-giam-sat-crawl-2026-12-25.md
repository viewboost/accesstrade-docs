# Research: các bên làm màn theo dõi crawl như thế nào

Ngày tra: 25/12/2026. Chỗ nào không mở được nguồn gốc thì ghi **chưa kiểm**.

## Kết luận

1. **Gửi theo lô nhưng đếm thành công theo từng link.** Oxylabs tách mỗi URL trong batch thành một job có ID và callback riêng; ScraperAPI trả `id`, `status` cho từng URL. Chỉ số chính nên là **% video lỗi**; % request lỗi là phụ và phải định nghĩa rõ.
2. **Không bên nào có trạng thái "thành công một phần" ở cấp job.** Bright Data: `starting/running/ready/failed/canceled`, lỗi từng input nằm trong record có `error_code`. Apify: `SUCCEEDED/FAILED/TIMED-OUT/ABORTED`. Zyte: `finished` vẫn có thể kèm lỗi. Phía mình phải tự đặt trạng thái gộp, kèm bộ đếm "x/y video thành công".
3. **Cần trạng thái quá hạn.** Apify có `TIMED-OUT`; Zyte tự huỷ job không có hoạt động sau 1 giờ. Video đã gửi mà không có kết quả sau N giờ thì chuyển quá hạn, không để "đang chờ" mãi.
4. **Lý do lỗi là mã cố định, không phải chữ tự do.** Bright Data khuyên xử lý theo `error_code` vì message có thể đổi; dev Apify phàn nàn lỗi chỉ hiện chung chung. Nên lưu mã lỗi chuẩn hoá cho từng video và cho lọc theo mã lỗi.
5. **Khoảng thời gian.** ScraperAPI: Last Day, Last 2 Days, Last Week, Last 2 Months. Apify: biểu đồ 30 ngày. Mặc định 7 ngày là hợp lý.
6. **Tách cập nhật tự động và thủ công có tiền lệ.** Modash cập nhật view khoảng 12 giờ một lần, cho sửa tay; khi sửa tay vẫn giữ số tự động gốc bên cạnh, đánh dấu `*`, có Reset, có lịch sử, nhóm được theo "Edited manually".
7. **"Cần crawl" thường tính theo tuổi bài.** Brandwatch Influence cập nhật hằng ngày trong 30 ngày đầu rồi hằng tháng (**chưa kiểm**, chỉ có trích dẫn từ kết quả tìm kiếm). Modash ưu tiên bài mới.
8. **Phân loại xử lý theo mẫu Monte Carlo.** Mỗi sự cố có người phụ trách, mức độ, trạng thái (No status, Acknowledged, Work in progress, Fixed, Expected, No action needed), gán hàng loạt được.

## Chi tiết

**Apify.** Trạng thái run: READY, RUNNING, SUCCEEDED, FAILED, TIMING-OUT, TIMED-OUT, ABORTING, ABORTED. Run chỉ FAILED khi code ném lỗi, nên có thể SUCCEEDED dù kết quả xấu. Monitoring: biểu đồ trạng thái 30 ngày, metric 200 run gần nhất, cảnh báo theo ngưỡng và gộp cảnh báo lặp 20 phút một lần.

**Bright Data (Web Scraper API).** Snapshot `starting/running/ready/failed/canceled`; `failed` kèm `error_message`. Lỗi từng input chỉ trả khi gọi `include_errors=true`, record lỗi giữ `input` gốc và `error_code`. Không tính phí record lỗi. Dashboard tỉ lệ thành công: **chưa kiểm**.

**ScraperAPI.** Analytics: số request, success rate, latency, concurrency, số domain, chi phí; biểu đồ tách thành công / thất bại. Error log: request ID, thời điểm, severity, URL, status code, số lần retry. Batch async: mỗi URL một job. Thời gian lưu log: **chưa kiểm**.

**Oxylabs.** Job `pending`, `done`, `faulted` (không tính phí). Batch tách thành từng job, mỗi job một callback. Kết quả giữ ít nhất 24 giờ.

**Zyte (Scrapy Cloud).** Outcome `finished` (có thể kèm lỗi), `cancelled`, `cancelled (stalled)` (1 giờ không hoạt động), `shutdown`, `failed`. API trả `items_scraped`, `errors_count`, `responses_received`.

**Monte Carlo.** Ngưỡng freshness tự động (ML) hoặc thủ công (ví dụ "ít nhất 6 giờ"); vi phạm tạo sự cố. Danh sách bảng xếp theo tuổi dữ liệu: **chưa kiểm**.

**Nền tảng influencer.** Modash như mục 6; hồ sơ creator làm mới 2–4 tuần. CreatorIQ, HypeAuditor: **chưa kiểm**.

**Người dùng phàn nàn.** Lý do lỗi chung chung (Apify); run báo thành công dù có lỗi (Discord Apify, chỉ thấy tiêu đề). Thời gian lưu quá ngắn: **chưa kiểm**.

## Nguồn (truy cập 25/12/2026)

- https://docs.apify.com/platform/actors/running/runs-and-builds
- https://docs.apify.com/platform/monitoring
- https://docs.apify.com/platform/storage/usage
- https://docs.apify.com/actors/development/programming-interface/status-messages
- https://discord.apify.com/why-actor-finished-successfully-when-it-actually-errored-Tqv6Zl4HqSDC (chỉ thấy tiêu đề)
- https://docs.brightdata.com/api-reference/scrapers/management-apis/monitor-progress
- https://docs.brightdata.com/products/scrapers/error-codes
- https://docs.scraperapi.com/account-management/analytics
- https://docs.scraperapi.com/making-requests/async-requests-method/async-batch-requests
- https://developers.oxylabs.io/products/web-scraper-api/integration-methods/push-pull
- https://support.zyte.com/support/solutions/articles/22000200413-understanding-job-outcomes
- https://docs.getmontecarlo.com/docs/freshness
- https://docs.getmontecarlo.com/docs/interacting-with-incidents
- https://docs.getmontecarlo.com/docs/incident-statuses
- https://help.modash.io/en/articles/13717084-understanding-campaign-analytics
- https://help.modash.io/en/articles/5467354-profile-updates-how-often-data-refreshes
- Brandwatch Influence: https://social-media-management-help.brandwatch.com/hc/en-us/articles/11412100346653-Data-Availability-in-Influence (trả 404)
- Meltwater: https://help.meltwater.com/articles/4064604 (chỉ có trích dẫn)
