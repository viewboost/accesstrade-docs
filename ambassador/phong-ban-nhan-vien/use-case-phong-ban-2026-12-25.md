# Phòng ban cho nhân viên: use case và sơ đồ

Bản nháp 0.4, ngày 25/12/2026. Đổi so với 0.3: đối tác phải import mã trước khi mở tính năng; thêm trường hợp chưa import mã và không dùng mã nhân viên. Chờ chị Huyền và anh Vĩnh duyệt trước khi code.
Mockup bấm được: `mockup-phong-ban-2026-12-25.html` (cùng thư mục).

## 1. Tóm tắt

- **Vấn đề:** hệ thống biết ai là nhân viên của đối tác, nhưng không biết người đó thuộc phòng nào. Muốn có số liệu theo phòng phải ghép file bằng tay.
- **Cách làm:** popup xác nhận nhân viên luôn có hai ô: mã nhân viên và phòng ban. Danh sách của đối tác ghi phòng khác thì lấy theo danh sách và báo cho nhân viên. Đối tác không có phòng ban thì popup giữ như hiện nay.
- **Thứ tự:** chạy đủ trên Ambassador trước, đạt rồi mới đưa sang HDBank và web khác.

**Khác PRD 1.6:** PRD 1.6 không cho nhân viên tự chọn phòng. Bản này cho chọn, vì danh sách của đối tác thường chưa có lúc nhân viên bắt đầu tham gia. Được duyệt thì sửa PRD (FR-003, FR-005, FR-006).

## 2. Ai làm gì

```mermaid
flowchart LR
  NV([Nhân viên])
  KH([Người không phải nhân viên])
  AD([Admin])
  HT([Hệ thống])
  subgraph Web Ambassador
    U1[UC-01 Xác nhận nhân viên: mã và phòng ban]
    U2[UC-02 Bổ sung phòng ban khi đã là nhân viên]
    U3[UC-03 Xem, bổ sung phòng ban ở trang tài khoản]
    U4[UC-04 Nộp bài]
    U5[UC-05 Dùng web của đối tác không có phòng ban hoặc không dùng mã]
  end
  subgraph Trang admin
    U6[UC-06 Quản lý danh mục phòng ban]
    U7[UC-07 Import danh mục phòng ban]
    U8[UC-08 Import danh sách nhân viên]
    U9[UC-09 Hoàn tác đợt import]
    U10[UC-10 Sửa phòng ban của một nhân viên]
    U11[UC-11 Lọc, thống kê, xuất file]
  end
  U12[UC-12 Gỡ nhân viên đã nghỉ sau 7 ngày]
  NV --> U1 & U2 & U3 & U4
  KH --> U5
  NV --> U5
  AD --> U6 & U7 & U8 & U9 & U10 & U11
  HT --> U12
```

## 3. Danh sách use case

### Trên web Ambassador

| Mã | Tên | Ai làm | Điều kiện trước | Luồng chính | Luồng phụ và lỗi | Kết quả |
|---|---|---|---|---|---|---|
| UC-01 | Xác nhận nhân viên: mã và phòng ban | Nhân viên | Đã đăng nhập; đối tác bật mã nhân viên; chưa là nhân viên | 1. Bấm "Gửi bài đăng" ở chiến dịch dành cho nhân viên<br>2. Nhập mã nhân viên<br>3. Tìm và chọn phòng ban, gõ có dấu hay không dấu đều được<br>4. Bấm "Xác nhận" | a. Không thấy phòng của mình: chọn "Chưa rõ / Không có trong danh sách", vẫn đi tiếp, không bị hỏi lại<br>b. Chọn khác phòng trong danh sách của đối tác: lấy theo danh sách, báo cho nhân viên<br>c. Đối tác không có phòng ban: popup chỉ có ô mã, như hiện nay<br>d. Mã không có trong danh sách: xem mục 5<br>đ. Mã đã nghỉ việc hoặc người khác đang dùng: báo lỗi dưới ô mã, giữ phòng đã chọn<br>e. Thiếu mã hoặc chưa chọn phòng: nút "Xác nhận" bị khoá<br>g. Phòng vừa bị admin ẩn: báo chọn phòng khác<br>h. Bấm "Để sau": đóng, chưa nộp được bài<br>i. Đối tác chưa import mã nào: không có ô nhập mã, chỉ báo liên hệ bộ phận hỗ trợ. Trang Mã nhân viên trên admin nhắc import | Thành nhân viên của đúng đối tác đó, có phòng ban hoặc "Chưa phân phòng ban" |
| UC-02 | Bổ sung phòng ban khi đã là nhân viên | Nhân viên | Đã là nhân viên từ trước, chưa có phòng, chưa từng chọn "Chưa rõ"; đối tác có phòng ban đang hoạt động | 1. Bấm "Gửi bài đăng"<br>2. Popup chỉ hỏi phòng ban, không hỏi lại mã<br>3. Chọn phòng, bấm "Lưu và tiếp tục" | a. Chọn "Chưa rõ": đi tiếp, không bị hỏi lại<br>b. Đóng popup: vẫn là nhân viên, lần gửi bài sau hỏi lại | Có phòng ban, hoặc "Chưa phân phòng ban" |
| UC-03 | Xem, bổ sung phòng ban ở trang tài khoản | Nhân viên | Đã đăng nhập; đối tác bật mã nhân viên | 1. Mở "Thông tin tài khoản"<br>2. Xem mục "Thông tin công tác" | a. Chưa là nhân viên: có ô nhập mã<br>b. Chưa có phòng: chọn được một lần<br>c. Đã có phòng: chỉ xem, muốn đổi thì liên hệ quản trị viên<br>d. Là nhân viên của nhiều đối tác: mỗi đối tác một khối riêng | Phòng ban đúng theo từng đối tác |
| UC-04 | Nộp bài | Nhân viên | Đã là nhân viên | 1. Gửi bài như hiện nay<br>2. Hệ thống lưu phòng ban lúc nộp lên bài | a. "Chưa phân phòng ban" vẫn nộp được<br>b. Sau này chuyển phòng: bài cũ vẫn tính cho phòng cũ | Số liệu kỳ trước không bị đổi |
| UC-05 | Dùng web của đối tác không có phòng ban hoặc không dùng mã nhân viên | Mọi người | Đối tác chưa có phòng ban, đã ẩn hết, hoặc không bật mã nhân viên | 1. Đăng nhập, nộp bài, xem tài khoản | a. Có mã, không có phòng ban: popup chỉ có ô mã, không có chữ "phòng ban" ở đâu<br>b. Không dùng mã nhân viên: không có popup, vào thẳng form gửi bài; tài khoản không có mục "Thông tin công tác" | Chạy y như trước |

### Trên trang admin

| Mã | Tên | Ai làm | Điều kiện trước | Luồng chính | Luồng phụ và lỗi | Kết quả |
|---|---|---|---|---|---|---|
| UC-06 | Quản lý danh mục phòng ban | Admin | Có quyền với đối tác | 1. Chọn đối tác<br>2. Thêm, sửa, ẩn hoặc hiện phòng ban | a. Trùng tên hoặc mã: báo lỗi<br>b. Ẩn phòng: người đang thuộc phòng giữ nguyên, người mới không chọn được<br>c. Không có quyền: không xem được | Phòng đang hoạt động hiện ở UC-01, UC-02 |
| UC-07 | Import danh mục phòng ban | Admin | Như UC-06 | 1. Tải file mẫu<br>2. Chọn file<br>3. Xem tổng kết | a. Một dòng lỗi: báo đúng dòng, không ghi dòng nào<br>b. Import lại cùng file: không tạo trùng<br>c. Phòng không có trong file: giữ nguyên | Có danh mục đầy đủ |
| UC-08 | Import danh sách nhân viên | Admin | Đã có file của đối tác | 1. Chọn file (bắt buộc cột Mã NV)<br>2. Xem trước, thay đổi chia 9 loại như Gen-Green<br>3. Bấm "Apply", xác nhận | a. Phòng ban trong file để trống: giữ phòng đang có<br>b. File ghi phòng khác phòng nhân viên tự chọn: lấy theo file, báo cho nhân viên<br>c. Tên phòng không có trong danh mục: dòng đó lỗi<br>d. Bật rà soát nghỉ việc: chỉ xét các phòng có trong file hoặc phòng admin chọn; phải tick xác nhận mới lên lịch gỡ<br>đ. Đang có đợt chưa xong: không tạo đợt mới | Phòng ban theo danh sách của đối tác |
| UC-09 | Hoàn tác đợt import | Admin | Đợt đã áp dụng | 1. Mở "Lịch sử import"<br>2. Bấm "Hoàn tác", xác nhận | Đã có đợt mới hơn: chờ chốt (Q7) | Dữ liệu về như trước đợt import |
| UC-10 | Sửa phòng ban của một nhân viên | Admin | Có quyền sửa trạng thái nhân viên | 1. Mở danh sách Creator<br>2. Chọn phòng mới, nhập lý do<br>3. Lưu | a. Không chọn được phòng đang ẩn hoặc của đối tác khác<br>b. Để trống: về "Chưa phân phòng ban" | Phòng mới, có lịch sử chuyển phòng |
| UC-11 | Lọc, thống kê, xuất file | Admin | Đã chọn đối tác | 1. Lọc theo phòng ban<br>2. Xem bảng theo phòng<br>3. Xuất file | Luôn có dòng "Chưa phân phòng ban" và "Không phải nhân viên" để tổng khớp | Trả lời được mỗi phòng có bao nhiêu người, bài, lượt xem |
| UC-12 | Gỡ nhân viên đã nghỉ sau 7 ngày | Hệ thống | Admin đã xác nhận nghỉ việc ở UC-08 | 1. Báo trước cho nhân viên<br>2. Sau 7 ngày gỡ tư cách nhân viên và phòng ban | Có tên lại trong file trước hạn: huỷ lịch gỡ | Không gỡ nhầm người đang làm |

**Điều kiện trước khi bật cho một đối tác:** đối tác đã gửi danh sách mã nhân viên, admin đã import (UC-08) và bật kiểm mã theo danh sách. File chỉ bắt buộc cột Mã NV.

## 4. Sơ đồ

### 4.1 Nhân viên gửi bài lần đầu (UC-01, UC-02, UC-04)

```mermaid
flowchart TD
  A[Bấm Gửi bài đăng ở chiến dịch nhân viên] --> B{Đã là nhân viên?}
  B -- Chưa --> F{Đối tác có phòng ban?}
  F -- Có --> C[Popup: nhập mã và chọn phòng ban]
  F -- Không --> C2[Popup: chỉ nhập mã]
  C --> D{Mã dùng được?}
  C2 --> D
  D -- Không --> E[Báo lỗi dưới ô mã, nhập lại]
  D -- Được --> G{Danh sách đối tác có ghi phòng?}
  G -- Có --> H[Lấy phòng theo danh sách, khác thì báo]
  G -- Không --> I[Lấy phòng nhân viên chọn, hoặc Chưa phân phòng ban]
  B -- Rồi --> K{Cần bổ sung phòng ban?}
  K -- Có --> L[Popup: chỉ chọn phòng ban]
  K -- Không --> Z[Mở form gửi bài]
  L --> Z
  H --> Z
  I --> Z
  Z --> M[Bài lưu phòng ban lúc nộp]
```

### 4.2 Admin import danh sách nhân viên (UC-08, UC-09, UC-12)

```mermaid
flowchart TD
  A[Chọn file danh sách nhân viên] --> B[Xem trước từng thay đổi]
  B --> C{Đồng ý?}
  C -- Không --> D[Huỷ, không đổi gì]
  C -- Có --> E[Áp dụng]
  E --> F{File có ghi phòng ban?}
  F -- Có --> G[Lấy phòng theo file, báo nhân viên nếu đổi]
  F -- Để trống --> H[Giữ phòng đang có]
  E --> I{Đã tick xác nhận nghỉ việc?}
  I -- Có --> J[Chờ 7 ngày rồi gỡ]
  I -- Không --> K[Không gỡ ai]
  E --> L[Sai thì Hoàn tác]
```

### 4.3 Phòng ban của một nhân viên thay đổi thế nào

```mermaid
stateDiagram-v2
  direction LR
  state "Chưa là nhân viên" as N
  state "Chưa phân phòng ban" as C
  state "Có phòng ban" as P
  state "Chờ gỡ 7 ngày" as R
  [*] --> N
  N --> P: Mã đã có phòng trong danh sách
  N --> P: Tự chọn phòng
  N --> C: Chọn Chưa rõ
  C --> P: Chọn phòng, admin sửa hoặc import
  P --> R: Xác nhận nghỉ việc
  C --> R: Xác nhận nghỉ việc
  R --> P: Có tên lại trong file
  R --> N: Hết 7 ngày
```

Khi đã có phòng, admin sửa tay hoặc import sẽ đổi sang phòng khác. Admin bỏ trống thì về "Chưa phân phòng ban".

**Nguồn nào được ưu tiên:** danh sách của đối tác và admin luôn đổi được phòng nhân viên tự chọn. Giữa hai nguồn này thì lần cập nhật sau cùng thắng.

## 5. Trả lời các câu hỏi trong họp 25/12

| Câu hỏi | Trả lời |
|---|---|
| Admin chưa nhập phòng ban thì nhân viên mới làm gì? | Đối tác chưa có danh mục phòng ban: popup chỉ có ô mã, vẫn nộp bài. Có danh mục mà chưa có danh sách nhân viên: nhân viên tự chọn phòng |
| Mã nhân viên chưa tồn tại thì sao? | Báo mã không hợp lệ, liên hệ quản trị viên. Admin import bổ sung mã rồi nhân viên nhập lại |
| Đối tác không dùng mã nhân viên thì sao? | Không bật tính năng, mọi người gửi bài như hiện nay; không tạo chiến dịch dành riêng cho nhân viên. Muốn có thì cấp mã cho từng người (mã nên có phần ngẫu nhiên), import rồi bật |
| Vì sao Gen-Green bắt nhân viên chọn? | Vì dữ liệu phòng ban không phải lúc nào cũng có sẵn. Mình giữ cách này |
| Khác Gen-Green chỗ nào? | Xem bảng dưới |
| Làm sao để web khác không lỗi? | Phòng ban là thông tin gửi thêm. Web chưa có ô này vẫn xác nhận mã được như cũ, nhân viên hiện "Chưa phân phòng ban". Ẩn hết phòng ban là tắt được tính năng cho đối tác đó |

| Điểm | Gen-Green | Ambassador | Được gì | Mất gì |
|---|---|---|---|---|
| Số cấp | 3 cấp | 1 cấp | Chọn một lần là xong | Không gom được theo công ty |
| Thời điểm chọn | Cùng popup với mã nhân viên | Giống Gen-Green | Một bước là xong, có số liệu ngay | Người đã có phòng trong danh sách vẫn phải chọn; người chưa xác nhận mã cũng thấy tên các phòng ban |
| Bắt buộc chọn | Có | Có, kèm lựa chọn "Chưa rõ" | Không chặn người không thấy phòng của mình | Còn một số người chưa có phòng, admin bổ sung sau |
| Họ tên, SĐT, OTP | Có | Không | Không trùng luồng đăng ký | Không đối chiếu được theo SĐT |
| Mã chưa có trong danh sách | Cho "Đang xác minh", chờ admin duyệt hoặc HR import | Báo lỗi, admin import bổ sung rồi nhập lại | Kịp 31/12, không thêm màn duyệt | Nhân viên mới phải tự liên hệ và nhập lại. Phần chờ xác minh đề xuất làm tháng 1 |
| Chờ admin duyệt | Có | Không | Tham gia được ngay | Chỉ kiểm mã, không kiểm đúng người: ai biết mã của người khác vẫn nhập được nếu mã chưa ai dùng |

**Import danh sách nhân viên giống Gen-Green:** màn upload, xem trước 9 loại thay đổi, rà soát nghỉ việc theo phạm vi, chờ 7 ngày mới gỡ, hủy, lịch sử import. Chỉ khác:

| Điểm | Gen-Green | Ambassador | Vì sao |
|---|---|---|---|
| Cột SĐT | Bắt buộc | Không có | Chị Huyền chốt 24/12; popup không hỏi SĐT nên không có gì để so |
| Khớp người | Theo mã và SĐT | Chỉ theo mã | Như trên |
| Xung đột | Lệch mã hoặc SĐT thì từ chối, gỡ tư cách nhân viên | Mã đã gắn tài khoản khác thì chỉ đánh dấu để admin kiểm | Không gỡ nhầm người |
| Phòng ban trong file | Bắt buộc | Để trống được | Có đối tác không chia phòng |
| Nút Hoàn tác | Đang bị khoá | Dùng được | Lỗi của Gen-Green, sửa khi mang sang |

## 6. Cần anh Vĩnh chốt

| # | Câu hỏi | Đề xuất |
|---|---|---|
| 1 | Popup luôn hiện ô phòng ban, bắt buộc chọn, kèm "Chưa rõ"? | Có. Chị Huyền đã chốt luôn hiện 25/12 |
| 2 | Nhân viên mới vào, mã chưa có trong danh sách đã import thì sao? | Đợt này báo mã không hợp lệ, admin import bổ sung rồi nhân viên nhập lại. Gen-Green cho "Đang xác minh", mình đề xuất làm tháng 1 |
| 3 | Danh sách của đối tác ghi phòng khác phòng nhân viên tự chọn? | Lấy theo danh sách và báo cho nhân viên |
| 4 | Hoàn tác đợt import cũ khi đã có đợt mới hơn (Q7)? | Chặn, phải hoàn tác đợt mới trước |

## 7. Không làm trong đợt này

- Tính thưởng theo phòng ban.
- Nâng nền tảng web HDBank.
- Ô chọn phòng ban trên fecredit và creator-app: thêm sau khi Ambassador và HDBank đạt.
- Nhân viên tự đổi phòng sau khi đã có phòng.
- Trạng thái "Đang xác minh" cho mã chưa có trong danh sách: đề xuất tháng 1.
- Xác nhận nhân viên bằng email công ty, cho đối tác không muốn cấp mã.
