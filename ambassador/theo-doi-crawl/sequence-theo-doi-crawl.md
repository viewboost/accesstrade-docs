# Theo dõi crawl

Hiểu là: đội vận hành mở admin là biết crawl view đang khoẻ hay không (chỉ số), xem được từng request gửi sang nhà cung cấp crawl và kết quả từng video, và tìm ra video lâu chưa được cập nhật view để xử lý, có tag để chia nhóm.

## 1. Ghi nhận dữ liệu mỗi lượt crawl

Thành phần có sẵn: cron crawl, Content Catcher V2, callback, job xử lý phút 50, công cụ tay trên admin. Phần ghi thêm (đề xuất, SA được đổi cách lưu) có ghi "mới".

```mermaid
sequenceDiagram
    autonumber
    participant Cron as Cron crawl (backend)
    participant CC as Content Catcher V2
    participant DB as MongoDB
    participant CB as API nhận callback
    participant Job as Job xử lý phút 50
    participant Ops as Vận hành (admin)

    Note over Cron,DB: UC-08
    Cron->>CC: Gửi request, tối đa 10 video của 1 chương trình
    alt Gửi được
        Cron->>DB: Ghi log request kèm đối tác, chương trình, nguồn gửi (mới)
        Cron->>DB: Mỗi video một dòng kết quả, đang chờ
    else Lỗi mạng, 429, 5xx
        Cron->>DB: Ghi log lỗi, chờ gửi lại (tối đa 3 lần, cách 5 phút)
        Note over Cron,DB: Hết lượt thì cả request là Gửi lỗi
    end

    CC->>CB: Trả kết quả từng video
    CB->>DB: Lưu kết quả, chờ xử lý

    Note over Job,DB: UC-10, UC-06
    Job->>DB: Đọc kết quả, khớp video
    alt Có số view
        Job->>DB: Ghi view, ghi lần cập nhật tự động (mới)
        Job->>DB: Gỡ tag tự động của video (mới)
    else Lỗi (token hết hạn, không tìm thấy, view 0, lỗi nhà cung cấp)
        Job->>DB: Ghi kết quả lỗi kèm mã lỗi chuẩn (mới)
        Job->>DB: Gắn tag tự động theo mã lỗi (mới)
    end

    Note over Job,DB: UC-09
    Job->>DB: Video quá 2 giờ chưa có kết quả thì đánh dấu Quá hạn chờ (mới)

    Note over Ops,DB: UC-10
    Ops->>DB: Cập nhật thông số, crawl lại, cộng trừ thủ công
    DB-->>DB: Ghi lần cập nhật thủ công (mới)
```

## 2. Vận hành theo dõi trên admin

```mermaid
sequenceDiagram
    autonumber
    participant Ops as Vận hành
    participant Web as Admin web
    participant API as Admin API
    participant DB as MongoDB

    Note over Ops,DB: UC-01
    Ops->>Web: Mở Theo dõi sức khoẻ
    Web->>API: Lấy số theo bộ lọc (mặc định 7 ngày, tất cả)
    API->>DB: Đếm request, video, lỗi trong phạm vi đối tác được phân
    alt Lọc đối tác ngoài phạm vi
        API-->>Web: Từ chối
    else Trong phạm vi
        API-->>Web: 4 con số
    end

    Note over Ops,DB: UC-02, UC-03
    Ops->>Web: Mở Theo dõi request
    Web->>API: Danh sách request mới nhất trước, lọc trạng thái
    API->>DB: Gộp trạng thái request từ kết quả từng video
    API-->>Web: Danh sách, trạng thái, x thành công / y lỗi / z chờ
    Ops->>Web: Mở một request
    Web->>API: Chi tiết request
    API-->>Web: Kết quả từng video, request và response đã che khoá

    Note over Ops,DB: UC-04, UC-05
    Ops->>Web: Mở Theo dõi video
    Web->>API: Danh sách video, mặc định Quá 24 giờ chưa cập nhật
    API->>DB: Lấy video đang theo dõi, lần cập nhật tự động và thủ công
    API-->>Web: Video cũ view nhất lên đầu, kèm tag

    Note over Ops,DB: UC-07
    Ops->>Web: Chọn nhiều video, gắn hoặc gỡ tag
    Web->>API: Cập nhật tag
    API->>DB: Ghi tag và lịch sử người gắn, giờ gắn
    API-->>Web: Danh sách đã cập nhật
```

## Làm đợt này

- UC-01 Vận hành xem số sức khoẻ crawl theo đối tác, chương trình, nền tảng, thời gian
- UC-02 Vận hành xem danh sách request mới nhất trước, kèm trạng thái, lọc theo trạng thái
- UC-03 Vận hành mở một request, xem kết quả từng video và request, response đã che khoá
- UC-04 Vận hành xem danh sách video, video lâu chưa cập nhật view nhất lên đầu, thấy riêng lần tự động và lần thủ công
- UC-05 Vận hành lọc video cần crawl (quá 24 giờ chưa cập nhật, chưa từng có view, crawl gần nhất lỗi, không được gửi, nền tảng không tự crawl)
- UC-06 Hệ thống tự gắn, tự gỡ tag theo kết quả crawl của video
- UC-07 Vận hành gắn, gỡ tag tay cho một hoặc nhiều video, có lịch sử
- UC-08 Hệ thống ghi đối tác, chương trình và nguồn gửi cho mỗi request
- UC-09 Hệ thống đánh dấu video quá 2 giờ chưa có kết quả là Quá hạn chờ
- UC-10 Hệ thống ghi lần cập nhật view tự động và thủ công gần nhất của mỗi video

## Để sau

- UC-11 Vận hành tự thêm, sửa danh sách tag tay (đợt này dùng danh sách cố định)
- UC-12 Vận hành giao video cho người xử lý
- UC-13 Vận hành bấm crawl lại ngay từ màn Theo dõi video
- UC-14 Biểu đồ số theo ngày ở màn Theo dõi sức khoẻ

## Cần bạn quyết

1. "Số video đã gửi" đếm theo lượt gửi hay theo số video khác nhau? Đề xuất: theo lượt (một video gửi 2 lần trong ngày tính 2).
2. Cập nhật thông số và Crawl lại do admin bấm tính là cập nhật **thủ công** hay **tự động**? Đề xuất: thủ công. Từ khi lên tính năng mới phân biệt được; dữ liệu cũ không tách được vì hai công cụ này đang ghi giống hệt crawl tự động.
3. Ngưỡng: quá 2 giờ chưa có kết quả là Quá hạn chờ; quá 24 giờ chưa cập nhật là cần crawl? Đề xuất: giữ hai ngưỡng này, cho đổi sau.
