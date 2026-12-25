# Tech spec: Phòng ban cho nhân viên trên Ambassador

| Mục | Giá trị |
|---|---|
| Dự án | KOC Ambassador, phòng ban cho nhân viên (clone tính năng nơi làm việc của Gen Green, một cấp) |
| Ngày | 2026-12-25 |
| Người viết | Nguyễn Đăng Định |
| Người review | Vinh Nguyễn |
| Version | 1.1 |
| Trạng thái | Draft, chờ review |
| PRD | [prd-phong-ban-nhan-vien-2026-12-22.md](./prd-phong-ban-nhan-vien-2026-12-22.md) (v1.7). Use case và mockup 0.4 cùng thư mục |
| Code | Repo `AT-Core/ambassador`, nhánh `feat/staff-workplace-department` @`5c12331a4`, cắt từ `release` @`bff5c8aea`. PR #418 → `release`, PR #419 → `develop` (đã merge, deploy dev 24/12) |
| Tài liệu nền | [techspec-employee-code-2026-08-06.md](../employee-code/techspec-employee-code-2026-08-06.md) (luồng mã nhân viên) |

Tài liệu này mô tả code đã commit trên nhánh. **Phần PRD v1.7 đổi mà code đang làm, chưa commit, ghi ở §1A**; chỗ nào §1A nói khác các mục sau thì theo §1A. Chỗ code khác PRD ghi ở §15. Đường dẫn tính từ gốc repo `ambassador/`.

## 1. Tóm tắt

### 1.1 Vấn đề

Ambassador đã biết ai là nhân viên của đối tác (`user-partners.statusStaff = employee`). Chưa biết nhân viên thuộc phòng ban nào.

Ops muốn trả lời "phòng X có bao nhiêu nhân viên tham gia chiến dịch Y" ngay trên admin. Hiện phải xuất file rồi ghép tay với file của HR.

### 1.2 Cách làm

1. Danh mục phòng ban phẳng (một cấp) theo từng đối tác: collection mới `departments`.
2. Phòng ban của nhân viên lưu trên `user-partners` (`departmentCode`, `departmentName`), cạnh `statusStaff`, `staffCode`.
3. Danh sách nhân viên do HR gửi là chính `manage-codes`, thêm họ tên, phòng ban, trạng thái làm việc.
4. Import danh sách nhân viên có bước xem trước 9 loại thay đổi, rồi Áp dụng, Huỷ hoặc Hoàn tác.
5. Người dùng chọn phòng ban khi xác nhận nhân viên; danh sách của đối tác có ghi phòng thì lấy theo danh sách (§1A).
6. Bài nộp lưu bản chụp phòng ban lúc nộp (`contents.staffSnapshot`). Chuyển phòng không làm đổi số liệu cũ.
7. HR xác nhận nghỉ việc thì sau 7 ngày cron mới gỡ tư cách nhân viên.
8. Lọc, cột, xuất theo phòng ban ở tab Creator, Nội dung, Thống kê nhân viên; thêm bảng thống kê theo phòng ban.

Phòng ban chỉ hiện khi đối tác bật mã nhân viên và có ít nhất một phòng ban đang hoạt động. Không thêm cờ.

### 1.3 Trả lời câu hỏi của tech lead

1. Phòng ban lưu ở đâu, sao không lưu trên `users`?
   Lưu trên `user-partners`, vì một người là nhân viên theo từng đối tác.
   Ví dụ: U là nhân viên HDBank phòng `PB0012`, đồng thời là creator ở FE Credit. `user-partners(U, HDBank)` có `departmentCode = PB0012`; `user-partners(U, FE Credit)` không có. Lưu trên `users` thì không ghi được hai trạng thái này.

2. Sao không tạo collection danh sách nhân viên riêng như Gen Green?
   Mở rộng `manage-codes`. Đây vẫn là nơi duy nhất trả lời "mã nào hợp lệ", `requireStaffCodeValidation` vẫn đọc ở đây.
   Ví dụ: mã cũ `NV001` (chỉ có mã, nhập tay) xác nhận như trước. Import file có dòng `NV001 | Nguyễn Văn A | 0901234567 | Phòng giao dịch Châu Phú` thì ghi thêm các trường đó vào đúng bản ghi `NV001`, không tạo bản ghi thứ hai.

3. Import danh mục HDBank chạy thế nào?
   File 442 đơn vị không có mã, đối tác chưa có phòng ban nào: tạo 442 phòng ban, mã `PB0001` → `PB0442`, đơn vị chủ quản theo file.
   Import lại cùng file: 0 tạo mới, 0 cập nhật, 442 không đổi.
   File có hai dòng trùng tên: báo lỗi ở cả hai dòng, không ghi dòng nào.

4. Mã tự sinh có cấp lại mã cũ không?
   Không. Mã mới = số `PB` lớn nhất đang dùng (trong danh mục hoặc còn trên bản chụp của bài) + 1.
   Ví dụ: danh mục có `PB0001` → `PB0442`. Admin đổi mã `PB0442` thành `CN-AG`, nhưng bài cũ vẫn mang `PB0442`. Phòng tạo sau nhận `PB0443`. Nếu cấp lại `PB0442`, bảng thống kê sẽ gộp bài cũ của phòng kia vào phòng mới.

5. Nhân viên chuyển phòng thì số liệu cũ đi đâu?
   Ở lại phòng cũ, nhờ `staffSnapshot` ghi lúc nộp.
   Ví dụ: A ở `PB0005` nộp 3 bài. Import chuyển A sang `PB0007`. A nộp thêm 2 bài. Tab Nội dung lọc `PB0005` ra 3 bài, lọc `PB0007` ra 2 bài. Tab Creator hiện A ở `PB0007`. Bảng theo phòng ban: số nhân viên hiện tại của `PB0007` có A; số bài `PB0005` là 3, `PB0007` là 2.

6. Khớp danh sách theo gì?
   Theo mã nhân viên trong cùng đối tác. File không có SĐT.
   Ví dụ: file có `HD123`, tài khoản giữ mã `HD123` chưa là nhân viên. Kết quả là Tự động duyệt.

7. Import danh sách nhân viên có an toàn khi bấm hai lần, hai người cùng làm không?
   Mỗi đối tác chỉ một đợt chưa xong (`preview` hoặc `processing`). Tạo đợt thứ hai trả 409.
   Apply đổi trạng thái `preview → processing` bằng một câu cập nhật có điều kiện. Bấm Apply hai lần: lần hai nhận 409, dữ liệu chỉ đổi một lần.
   Ví dụ: HDBank đang có đợt chờ Apply, FE Credit vẫn import được song song.

8. File lớn xử lý thế nào?
   Trên 1.000 dòng thì bước tạo bản xem trước chạy nền, khoá Redis theo `importId`. App hỏi trạng thái mỗi 3 giây.
   Ví dụ: file 1.200 dòng trả ngay `status = processing`; khi xong đợt sang `preview`.

9. Rà soát nghỉ việc có đánh dấu nhầm phòng khác không?
   Không. Phạm vi là các phòng Admin chọn; không chọn thì lấy các phòng có trong file. Phạm vi rỗng thì không đánh dấu ai.
   Ví dụ: file chỉ có nhân viên phòng A. Nhân viên phòng B vắng trong file không bị đánh dấu "Nghi ngờ nghỉ". Nếu mọi dòng đều sai tên phòng thì 0 dòng "Nghi ngờ nghỉ".

10. Nghỉ việc thì bao giờ mất tư cách nhân viên?
    Sau thời gian chờ (mặc định 168h), ở lượt cron kế tiếp (mặc định 08:00 hằng ngày).
    Ví dụ: Apply có tick xác nhận lúc 10:00 ngày 24/12. `staffRemovalScheduledAt = 31/12 10:00`. Cron 08:00 ngày 31/12 chưa tới hạn; cron 08:00 ngày 01/01 gỡ. Trong thời gian chờ người đó vẫn nộp bài chiến dịch nhân viên được.

11. Hoàn tác đảo được những gì?
    Mọi thay đổi đã áp dụng, theo ảnh chụp trước khi áp dụng của từng dòng, theo thứ tự ngược lại.
    Ví dụ: đợt có 2 Tự động duyệt, 1 Cập nhật hồ sơ, 1 Thêm mới. Hoàn tác: 2 tài khoản về trạng thái cũ, hồ sơ về giá trị cũ, bản ghi thêm mới bị xoá. Một dòng hoàn tác lỗi thì đợt giữ trạng thái `completed` để bấm lại; dòng đã hoàn tác không làm lại.

12. Quyền mới và migration?
    4 quyền: `department.view`, `department.edit`, `employee_registry.apply`, `employee_registry.rollback`. Cấp cho vai trò `admin` bằng dấu migration `rbac-v9`.
    Dùng `v9` vì `develop` đã dùng `rbac-v8` cho Theo dõi crawl và DB dev đã ghi dấu `v8`. Giữ `v8` thì admin dev không bao giờ nhận 4 quyền này.

13. Deploy cần gì?
    Không có ENV bắt buộc. Index tự tạo khi service kết nối Mongo. `rbac-v9` tự chạy khi admin khởi động. Chỉ chạy lại `POST /migration/rbac-admin-full` nếu vai trò admin trên môi trường đó đã bị bỏ tick quyền.

14. Đối tác chưa dùng tính năng có bị ảnh hưởng không?
    Đối tác chưa có phòng ban đang hoạt động: `status-employee` trả `hasDepartmentCatalog = false`, popup chỉ có ô mã, ô lọc phòng ban trên admin ẩn, luật không tự đổi mã không áp. Mã cũ chỉ có mã vẫn xác nhận như trước. Một ngoại lệ còn mở: đối tác bật mã nhân viên mà danh sách rỗng sẽ không xác nhận được nữa (§19.1, OQ-9 của PRD).

### 1.4 Còn chờ chốt

- OQ-8, OQ-9 của PRD: quyền còn thiếu của `ops_manager`; luật chặn khi danh sách mã rỗng.
- OQ-1 → OQ-4, OQ-7 của PRD (HDBank, AT) không chặn code. OQ-5 đã đóng (giữ web riêng `hdbank/`), OQ-6 đã đóng.

## 1A. Thay đổi theo PRD v1.7 (đang code)

Theo use case + mockup 0.4, 10 chốt 24/12, review 25/12. Các mục sau tả code ở `5c12331a4` (đã push).

Tình trạng lúc viết (25/12):

| Phần | Tình trạng |
|---|---|
| `admin/` | Đã commit ở máy dev, chưa push (`69136870c`, `35fc023d7`) |
| `frontend/` | Đã commit ở máy dev, chưa push (`80a4023fc`) |
| Backend (API, khớp, đợt import, `rbac-v10`) | Chưa có commit. Giao diện ở trên chưa chạy được đầy đủ khi thiếu phần này |
| `hdbank/` phần phòng ban theo v1.7 | Chưa có commit |

### Dữ liệu

| Collection | Thay đổi |
|---|---|
| `user-partners` | Thêm `departmentAsked bool`: người dùng đã chọn "Chưa rõ", không hỏi lại. Có phòng ban thì về `false`. Rời `employee` thì `$unset` |
| `manage-codes` | Bỏ hẳn `phone` (model, parser, response, tìm kiếm, file mẫu). `fullName` không bắt buộc |

### API cho người dùng

| Method | Path | Nội dung |
|---|---|---|
| GET | `/partners/:id/departments` | Bắt đăng nhập. Phòng `active` `{code, name, parentName}`, `order` giảm rồi tên. Đối tác chưa bật mã nhân viên → `[]` |
| GET | `/partners/:id/status-employee` | Thêm `departmentAsked`, `hasCodes` (đối tác có ≥ 1 bản ghi `manage-codes`) |
| POST | `/users/confirm-is-staff` | Nhận `departmentCode`: `""` = không gửi, `"?"` = Chưa rõ, còn lại = mã phòng `active` của đối tác. Trả `data: {department:{code,name}, source: "registry"\|"user"\|"", overridden}` |
| PUT | `/users/department` | `{partner, departmentCode}`. Chỉ khi là nhân viên và chưa có phòng. `"?"` → `departmentAsked = true`. Đã có phòng → "Cần đổi phòng ban, vui lòng liên hệ quản trị viên." |

Luật của `confirm-is-staff`:

- `hasCodes = false` ở đối tác bật mã nhân viên → từ chối.
- Thứ tự kiểm mã: người khác đang dùng → `terminated` (luôn chặn, kể cả tắt kiểm mã) → không có trong danh sách khi bật kiểm mã.
- Bản ghi danh sách có phòng → lấy theo danh sách; không có → lấy phòng người dùng chọn; `"?"` → `departmentAsked = true`. Lịch sử nguồn `confirm`, người dùng tự chọn thì ghi rõ.
- `overridden = true` khi người dùng chọn khác phòng trong danh sách, để web hiện câu "Theo danh sách của …".
- Luật không tự đổi mã chỉ áp cho đối tác có phòng ban đang hoạt động (`staff_code.go:145` đang áp cho mọi đối tác).

### API admin

| Việc | Nội dung |
|---|---|
| `POST /departments/hide-all {partner}` | Ẩn mọi phòng, tắt tính năng cho đối tác |
| Trang Phòng ban | Bỏ ô và cột Thứ tự, Ngày tạo ở FE; backend giữ `order` |
| Trang Mã nhân viên | Đối tác chưa bật mã nhân viên vẫn import được danh sách (import xong rồi bật) |
| Import danh mục | Phòng mã `PBxxxx` mà file có mã thật và tên khớp → đổi mã, cập nhật mã trên `user-partners`, `manage-codes`; tổng kết thêm số "Đổi mã". Phòng đã có mã thật khác → lỗi |
| Đọc file nhân viên | Cột theo tên tiêu đề; chỉ Mã NV bắt buộc; cột SĐT bỏ qua; ô trống giữ giá trị cũ; phòng có ghi mà không có trong danh mục → dòng lỗi |
| Khớp | Thêm `info_updated` "Cập nhật thông tin" (đã khớp tài khoản, chỉ đổi họ tên): cập nhật bản ghi, không đổi trạng thái, không thông báo. Counters thêm `infoUpdated` |
| Rà soát | Đối tác không có phòng ban → xét toàn bộ danh sách. Có phòng ban → một phòng admin chọn, hoặc các phòng có trong file |
| Đợt `preview` quá 24 giờ | Tự huỷ, trạng thái `expired` "Hết hạn" |
| Hoàn tác | Chỉ đợt `completed*` mới nhất của đối tác, chưa ai trong đợt bị gỡ. Lịch sử trả `canRollback`, `rollbackBlockedReason` |
| `GET /manage-codes` | Bỏ `phone`; thêm `removalScheduled` |
| `PUT /user-partners/:id/department` | `{departmentCode, reason}`, `reason` bắt buộc; quyền `user_partner.edit_staff_status` |
| `GET /user-partners/:id/department-histories` | `[{fromName, toName, source, reason, staffName, createdAt}]` |
| Hộp sửa trạng thái | Đổi mã nhân viên thì FE điền sẵn phòng của mã mới, vẫn sửa được |
| Bảng theo phòng ban | FE bỏ cột Tiền thưởng, backend giữ trường |

### Quyền

Thêm migration `rbac-v10`: cấp `department.view`, `department.edit`, `employee_registry.apply`, `employee_registry.rollback` cho `ops_manager`. Không sửa `rbac-v9` (DB dev đã ghi dấu). Sửa `SeedRoles`, golden và test đếm quyền theo.

### Web

- `frontend/`: popup mã + phòng ban, popup bổ sung khi gửi bài, dòng "Bài này tính cho", mục "Thông tin công tác" mới ở trang tài khoản. Câu chữ theo mockup, vi/en.
- `hdbank/`: như `frontend/`. Khung popup và trang tài khoản đã lấy từ `fecredit/` (cùng Umi 3 + react-bootstrap). Không nâng Umi 4 trong việc này.
- `fecredit/`, `creator-app/`: giữ popup chỉ có mã và mục phòng ban chỉ xem.

## 2. Thuật ngữ

| Thuật ngữ | Nghĩa |
|---|---|
| Phòng ban | Một bản ghi `departments` của một đối tác. Tương ứng cấp Cơ sở/Bộ phận của Gen Green |
| Chưa phân phòng ban | Nhân viên (`employee`) không có `departmentCode` |
| Danh sách nhân viên | Các bản ghi `manage-codes` loại nhân viên. Bản ghi có họ tên, phòng ban hoặc `importId` là bản ghi "của HR"; bản ghi chỉ có mã là mã cũ |
| Đợt import | Một lần tải file danh sách nhân viên của một đối tác: `employee-import-histories` |
| Dòng thay đổi | Một dòng của đợt: `employee-import-changes`, mang hành động, giá trị cũ/mới, ảnh chụp trước khi áp dụng |
| Bản chụp trên bài | `contents.staffSnapshot`: `statusStaff` và phòng ban của người đăng lúc nộp |
| Lịch sử chuyển phòng | `department-histories`: mỗi lần phòng ban của một `user-partners` đổi |
| Thời gian chờ | `STAFF_REMOVAL_GRACE_PERIOD`, từ lúc xác nhận nghỉ việc tới lúc được gỡ |

## 3. Phạm vi

### 3.1 Có trong code

Mọi FR của PRD v1.4, trừ phần ở §3.2 và các chỗ lệch ở §15. Chi tiết ở §6 đến §14.

### 3.2 Không có

- Nhiều cấp phòng ban, cờ bật riêng, giá trị "other" ở backend.
- Người dùng tự đổi phòng khi đã có phòng.
- Ô chọn phòng ban trên `fecredit/`, `creator-app/`; các web ADV khác vốn không có luồng nhân viên.
- Nâng Umi 4 + React 18 cho `hdbank/` (PRD riêng).
- Xuất file kết quả xem trước, tính thưởng theo phòng ban, kiêm nhiệm.

### 3.3 Ràng buộc

- Không dùng transaction Mongo. Tính đúng khi chạy song song dựa vào câu cập nhật có điều kiện, khoá Redis và index unique.
- Khoá dùng `internal/module/keyedlock` (mutex trong tiến trình + Redis redsync, TTL 10 giây) và `redismodule.NewMutexWithExpiration` cho việc dài.
- Mọi ghi vào phòng ban/trạng thái nhân viên của `user-partners` đi qua một hàm: `internalservice.SaveStaffPatch` (`backend/internal/service/staff_department.go:134`).

## 4. Quyết định kỹ thuật

| Quyết định | Lý do | Phương án bỏ |
|---|---|---|
| Phòng ban lưu trên `user-partners`, không trên `users` | Nhân viên tính theo từng đối tác (§1.3 câu 1). Lọc, xuất Creator đọc thẳng, không join | Lưu trên `users` như Gen Green: sai khi một người ở nhiều đối tác |
| Lưu cả mã lẫn tên phòng ban trên `user-partners`, `manage-codes` | Lọc, xuất, hiển thị không phải join `departments` | Chỉ lưu mã, join khi đọc: chậm ở danh sách lớn, xuất file phức tạp |
| Danh sách nhân viên = mở rộng `manage-codes` | Một nơi duy nhất cho "mã hợp lệ"; luồng mã nhân viên và `requireStaffCodeValidation` không đổi | Collection `employee-registries` riêng: hai nơi nói về cùng một mã, phải đồng bộ |
| Danh mục một cấp | Anh Vĩnh chốt 23/12: mỗi đối tác là một ADV | 3 cấp Thương hiệu → Công ty → Cơ sở của Gen Green |
| `parentName` (đơn vị chủ quản) chỉ là chữ | HDBank cần hiện "Chi nhánh An Giang" cạnh phòng giao dịch, không cần lọc theo nó | Thêm cấp thứ hai: quay lại mô hình nhiều cấp |
| Khớp theo mã, không có SĐT | Ambassador không thu SĐT ở popup mã nhân viên; nhiều nhân viên chưa xác thực SĐT | Khớp mã + SĐT như Gen Green: từ chối nhầm người đúng mã |
| Bản chụp `staffSnapshot` trên bài lúc nộp | Báo cáo kỳ trước không đổi khi chuyển phòng; tính thưởng theo phòng ban sau này cần dữ liệu từ đầu | Tính theo phòng hiện tại: số cũ đổi mỗi lần chuyển phòng. Dựng lại từ lịch sử: phức tạp, sai khi lịch sử thiếu |
| Không backfill bản chụp cho bài cũ | Không biết phòng ban lúc nộp của bài cũ | Backfill theo phòng hiện tại: ghi dữ liệu sai |
| Mã tự sinh = số `PB` lớn nhất từng dùng (cả trên bài) + 1 | Không cấp lại mã còn trên bài cũ (§1.3 câu 4) | Lấp chỗ trống nhỏ nhất: gộp nhầm thống kê |
| Import danh mục: cả file hoặc không (ở bước kiểm) | File HR thường lỗi vài dòng; ghi một phần thì khó biết đã ghi gì | Bỏ qua dòng lỗi như import mã cũ |
| Import danh sách nhân viên: lỗi một dòng không chặn dòng khác | Đợt lớn, lỗi lẻ (dữ liệu đổi sau xem trước) không nên chặn cả đợt | Một transaction cho cả đợt: hàng nghìn tài khoản, quá dài |
| Một hàm `SaveStaffPatch` cho mọi đường đổi trạng thái/phòng ban | Lịch sử chuyển phòng chỉ ghi ở một chỗ, không sót đường nào | Mỗi đường tự ghi lịch sử: dễ sót (Gen Green sót ở đổi tên danh mục) |
| Dấu migration `rbac-v9`; test chỉ yêu cầu dấu tăng dần, không trùng | `develop` đã dùng `rbac-v8` cho Theo dõi crawl. Mỗi dấu áp độc lập theo tên nên lên release theo thứ tự nào cũng đúng | Giữ `rbac-v8`: DB dev đã có dấu `v8`, admin dev không nhận quyền. Test cũ ép liên tiếp thì `v9` thiếu `v8` trên release sẽ đỏ |
| Trạng thái sau khi bị gỡ là `not_verify` | Người được tuyển lại khai lại được; mã cũ đã `terminated` nên không dùng lại được khi đối tác bật kiểm mã | `not_employee`: người dùng không tự khai lại được |
| Không thêm cờ bật tính năng | Hiện khi bật mã nhân viên và có phòng ban đang hoạt động | Cờ `enableDepartment`: thêm cấu hình thừa |

## 5. Dữ liệu

### 5.1 Collection mới

`departments` (`backend/internal/model/mg/department.go`)

| Trường | Kiểu | Ghi chú |
|---|---|---|
| `partner` | ObjectId | Đối tác |
| `code` | string | Duy nhất trong đối tác. Tối đa 50 ký tự |
| `name` | string | Duy nhất trong đối tác (không phân biệt hoa thường, bỏ khoảng trắng thừa). Tối đa 200 ký tự |
| `nameKey` | string | Tên chuẩn hoá (NFC, chữ thường, gộp khoảng trắng). Không trả ra API |
| `parentName` | string | Đơn vị chủ quản, chỉ để xem và tìm |
| `order` | int | Hiển thị `order` giảm dần rồi `name` |
| `searchString` | string | Mã + tên + đơn vị chủ quản, bỏ dấu |
| `status` | string | `active` / `inactive`. Không xoá cứng |
| `createdAt`, `updatedAt` | time | |

`department-histories` (`backend/internal/model/mg/department_history.go`): `user`, `partner`, `userPartner`, `fromCode`, `fromName`, `toCode`, `toName`, `source` (`confirm` / `import` / `admin` / `removal` / `rollback`), `importId`, `staff`, `createdAt`. Rỗng ở From/To = Chưa phân phòng ban. Chưa có API đọc; dùng để tra và cho tính năng sau.

`employee-import-histories` (`backend/internal/model/mg/employee_import.go`): một đợt.

| Trường | Ghi chú |
|---|---|
| `importId` | UUID, unique. Mọi API tra đợt theo trường này |
| `partner` | Đối tác của đợt. Dùng để kiểm phạm vi, không tin đối tác client gửi |
| `fileName`, `fileChecksum`, `filePath`, `uploadedBy` | `filePath` = `employee-registry-imports/<partner>/<importId>.xlsx` trên bucket private |
| `detectMissing`, `detectMissingScope` | Bật rà soát; phạm vi đã chốt (mã phòng ban) |
| `totalRows`, `validRows`, `processedRows`, `changeCount` | Tiến độ xử lý nền |
| `counters` | Số dòng theo 9 loại + `total` |
| `status` | §7.7 |
| `appliedBy/At`, `rolledBackBy/At`, `error` | `error` chỉ để dò lỗi, không trả client |

`employee-import-changes`: một dòng của đợt. Trường chính: `importId`, `partner`, `row`, `employeeCode`, `fullName`, `phone`, `departmentCode`, `departmentName`, `action`, `reason`, `field`, `oldValue`, `newValue`, `priority`, `userPartner`, `user`, `registry`, `phase` (`preview` / `applied` / `skipped` / `failed` / `cancelled` / `rolled_back`), `applySeq`, `before` (ảnh chụp để hoàn tác), `createdAt`, `appliedAt`.

### 5.2 Trường thêm vào collection có sẵn

| Collection | Trường | Ghi chú |
|---|---|---|
| `user-partners` | `departmentCode`, `departmentName` | Chỉ có khi `statusStaff = employee`. Rời `employee` thì `$unset` |
| `user-partners` | `staffRemovalScheduledAt` | Hẹn gỡ. Rời `employee` thì `$unset` |
| `manage-codes` | `fullName`, `phone` (chuẩn hoá `0xxxxxxxxx`), `departmentCode`, `departmentName` | Mã cũ để trống |
| `manage-codes` | `employmentStatus` | `active` / `terminated`. Rỗng = coi như `active` |
| `manage-codes` | `userPartner` | Tài khoản đã khớp. `StaffCodeRelease` giờ xoá cả trường này khi trả mã |
| `manage-codes` | `importId`, `lastSeenImportId`, `importedAt` | Đợt tạo / thấy lần cuối |
| `contents` | `staffSnapshot {statusStaff, departmentCode, departmentName}` | Ghi lúc nộp, không đổi. Nil = bài cũ |
| `data-exports.filterCondition` | `accountType`, `departmentCode`, `departmentUnassigned` | Bộ lọc của file xuất |

### 5.3 Index

Tạo khi service kết nối Mongo (`backend/internal/module/database/mongodb/index.go:72-112,147`).

| Collection | Index | Dùng cho |
|---|---|---|
| `departments` | unique `(partner, code)` | Chặn trùng mã, kể cả khi hai request chen nhau |
| `departments` | partial unique `(partner, nameKey)` khi `nameKey` tồn tại | Chặn trùng tên |
| `departments` | `(partner, status)` | Danh sách, `hasDepartmentCatalog` |
| `department-histories` | `(partner, user, -createdAt)` | Tra lịch sử một người |
| `employee-import-histories` | unique `importId`; `(partner, status)`; `(partner, -createdAt)` | Tra đợt; kiểm đợt chưa xong; lịch sử |
| `employee-import-changes` | `(importId, action, priority)`; `(importId, phase)`; `(phase, createdAt)` | Xem trước; áp dụng; dọn bản xem trước |
| `user-partners` | `(partner, departmentCode)` | Lọc, thống kê, đổi tên đã lưu |
| `manage-codes` | `(partner, departmentCode)` | Lọc, đổi tên đã lưu |
| `contents` | `(partner, staffSnapshot.departmentCode)` | Lọc bài, tìm mã còn trên bài khi sinh mã |

Index tạo trên collection có sẵn (`user-partners`, `manage-codes`, `contents`) là index thường, chạy nền, không khoá ghi.

## 6. Danh mục phòng ban

Code: `backend/pkg/admin/service/department.go`, `department_import.go`.

### 6.1 CRUD

- Mọi thao tác kiểm phạm vi đối tác trước (`isAllowStaffPartner`), rồi mới kiểm đối tác có thật. Người ngoài phạm vi nhận 403, không dò được đối tác nào tồn tại.
- Sửa, đổi trạng thái tra phòng ban theo `id` rồi kiểm phạm vi theo `partner` của bản ghi, không theo body.
- Tạo, sửa, import chạy trong khoá đối tác `department:<partnerId>`.
- Kiểm trùng mã, tên trong bộ nhớ trước; index unique là lớp chặn cuối.
- Tạo để trống mã → tự sinh (§6.3). Sửa để trống mã → giữ mã cũ. Sửa để trống `parentName` → xoá.
- `PATCH /:id/status` đảo `active ↔ inactive`, điều kiện trạng thái cũ nằm trong câu cập nhật.

### 6.2 Đổi mã hoặc tên

`Update` (`department.go:254`) gọi `departmentRenameStored` (`department.go:294`) trước khi ghi danh mục:

1. `user-partners` của đối tác có `departmentCode = mã cũ` → mã, tên mới.
2. `manage-codes` cùng điều kiện → mã, tên mới.
3. `employee-import-changes` của đối tác: dòng chờ áp dụng và ảnh chụp `before` (cả `before.userPartner.fields` và mảng `before.registries`) → mã, tên mới. Không thì Áp dụng hoặc Hoàn tác sau đó ghi lại mã đã bỏ.
4. Ghi danh mục.

- Không đổi `contents.staffSnapshot`. Bài đã nộp giữ tên lúc nộp.
- Không ghi `department-histories`: đây không phải chuyển phòng.
- Không chạy transaction. Hỏng giữa chừng thì bấm Lưu lại; bộ lọc vẫn theo mã cũ cho tới khi xong.

Ẩn một phòng ban: không gỡ ai. Import danh sách nhân viên không khớp được phòng đã ẩn (`INVALID_DEPARTMENT`). Admin sửa tay cũng không gán mới được phòng đã ẩn; người đang thuộc phòng đó giữ nguyên được (`backend/pkg/admin/service/staff_status.go`, commit `734605e9d`).

### 6.3 Mã tự sinh

`departmentCodes` (`department.go:168`):

- Gom mã đang có trong danh mục đối tác và mã còn trên bài (`distinct contents.staffSnapshot.departmentCode` theo đối tác).
- `seq` = số lớn nhất trong các mã đúng dạng `PB%04d`. Mã mới = `PB` + `seq + 1`, bỏ qua mã đã có.
- Import: mã ghi trong file được giữ chỗ trước khi sinh mã cho dòng trống mã.
- Insert trùng `(partner, code)` thì lấy mã kế, tối đa 20 lần.

### 6.4 Import danh mục

`POST /departments/import`, multipart `file`, `partner`. Quyền `department.edit`.

Đọc file (`departmentImportRead`):

- `.xlsx` (sheet đầu, giới hạn giải nén như import nhân viên) hoặc `.csv` UTF-8, bỏ BOM. CSV không phải UTF-8 thì từ chối.
- CSV ngăn bằng `;` nếu dòng đầu có nhiều `;` hơn `,` (Excel vùng Việt Nam).
- Tối đa 5MB (handler và service cùng kiểm), tối đa 5.000 dòng dữ liệu.

Cột theo tiêu đề, dòng tiêu đề nằm trong 6 dòng đầu:

| Tiêu đề nhận | Trường | Bắt buộc |
|---|---|---|
| `Tên phòng ban`, `Đơn vị` | `name` | Có |
| `Mã phòng ban`, `Mã` | `code` | Không |
| `Đơn vị chủ quản`, `Chi nhánh / Đơn vị chủ quản` | `parentName` | Không |
| `Thứ tự` | `order` (số nguyên ≥ 0) | Không |
| `STT` | bỏ qua; dòng có STT `VD` (ví dụ của file mẫu) bị bỏ | Không |

Kiểm cả file (`departmentImportParse`, `departmentImportMatch` ở `department_import.go:290`):

- Thiếu tên; tên, mã, đơn vị chủ quản quá dài; thứ tự không phải số.
- Trùng tên hoặc trùng mã trong file: báo ở mọi dòng liên quan.
- Có mã: khớp theo mã. Tên trong file đang thuộc một phòng ban mã khác → lỗi.
- Không mã: khớp theo tên.
- Hai dòng cùng trỏ tới một phòng ban → lỗi.

Có lỗi: trả `errors` theo dòng, `created = updated = unchanged = 0`, không ghi gì.

Không lỗi (`applyImport`, `department_import.go:101`):

- Khớp được: cập nhật tên, đơn vị chủ quản, thứ tự; ô trống giữ giá trị cũ; không đổi trạng thái. Đổi tên thì cập nhật tên đã lưu như §6.2.
- Không khớp: tạo mới, `active`.
- Phòng ban vắng trong file: giữ nguyên.
- Trả `{created, updated, unchanged, errors: []}`. Ghi audit `department.import` kèm `completed`.

Bước ghi không chạy transaction. Lỗi DB giữa chừng giữ phần đã ghi, audit ghi `completed = false`; import lại cùng file chạy tiếp phần còn lại.

Lỗi mức file trả 400: `DepartmentKeyImportInvalidFile`, `DepartmentKeyImportFileTooBig`, `DepartmentKeyImportRowLimit`.

## 7. Gắn phòng ban cho nhân viên

### 7.1 `SaveStaffPatch`

`backend/internal/service/staff_department.go:134`.

- Nhận filter, một `StaffPatch` (các trường cần `$set`/`$unset`), nguồn thay đổi, `setOnInsert` (tuỳ chọn).
- Ghi bằng `FindOneAndUpdate` trả bản trước. Điều kiện nằm trong filter nên nguyên tử (vd cron chỉ gỡ khi vẫn tới hạn).
- Mã phòng ban trước khác sau → ghi một dòng `department-histories`. Ghi lịch sử lỗi chỉ log, không làm hỏng thay đổi chính.
- Người gọi giữ khoá người + mã (`StaffCodeLockUser`) nếu cần đọc-kiểm-ghi.

Năm đường gọi:

| Nguồn | Nơi gọi |
|---|---|
| `confirm` | `writeStaffStatus`, `backend/pkg/public/service/staff_code.go:279` |
| `import` | `applyMatched`, `applyMissing`, `backend/pkg/admin/service/employee_import_apply.go:233,324` |
| `rollback` | `rollbackOne`, `employee_import_rollback.go:99` |
| `admin` | `updateStaffStatus`, `backend/pkg/admin/service/staff_status.go:114` |
| `removal` | `removeStaffAfterGrace`, `backend/pkg/admin/service/staff_removal.go:102` |

### 7.2 Người dùng xác nhận nhân viên

Code hiện tại; v1.7 đổi theo §1A.

`POST /users/confirm-is-staff` (`staff_code.go`):

- Body không còn trường phòng ban; gửi kèm cũng bị bỏ.
- Đã là `employee` có mã, gửi mã khác → `StaffCodeKeyAlreadyConfirmed`: "Bạn đã xác nhận mã nhân viên. Vui lòng liên hệ quản trị viên nếu cần đổi." (`staff_code.go:145`). Gửi lại đúng mã vẫn được.
- `requireStaffCodeValidation` bật: mã phải có trong `manage-codes` và không `terminated` (`staff_code.go:213`).
- Mã khớp bản ghi của HR (đang làm việc, có thông tin HR) và bản ghi có phòng ban → ghi phòng ban theo bản ghi. Gắn `manage-codes.userPartner`. Gửi thông báo "Xác minh nhân viên thành công".
- Gửi lại đúng mã khi đã có phòng ban: không đè phòng ban (Admin có thể đã sửa tay), không gửi thông báo lần hai.
- Mã cũ chỉ có mã, hoặc bản ghi thiếu phòng ban: `employee`, Chưa phân phòng ban, không thông báo.
- Chọn "không phải nhân viên" (khi chưa là nhân viên): xoá mã, phòng ban, lịch gỡ.

`GET /partners/:id/status-employee` trả thêm:

- `department: {code, name}`; mã rỗng = Chưa phân phòng ban.
- `hasDepartmentCatalog`: đối tác bật mã nhân viên và có ≥ 1 phòng ban `active`.

### 7.3 Admin sửa tay

`PUT /user-partners/:id/staff-status`, quyền `user_partner.edit_staff_status` (sẵn có). Body thêm `departmentCode` (con trỏ):

| Gửi | Kết quả |
|---|---|
| Không gửi trường | Giữ phòng ban đang có |
| `""` | Chưa phân phòng ban |
| Mã phòng ban của đúng đối tác | Ghi mã + tên theo danh mục |
| Mã không thuộc đối tác | `DepartmentKeyNotFound`, không ghi gì |

- Chỉ áp khi `statusStaff = employee`. Chuyển sang trạng thái khác thì xoá mã, phòng ban, lịch gỡ.
- Sửa phòng ban trong thời gian chờ gỡ không huỷ lịch gỡ.
- Lịch sử ghi nguồn `admin` + id người sửa.

### 7.4 Bản chụp trên bài

`StaffSnapshotOf` (`backend/internal/service/staff_snapshot.go:15`) đọc `user-partners` của (người đăng, đối tác của bài) và trả `{statusStaff, departmentCode, departmentName}`. Phòng ban chỉ chép khi là `employee`.

Gọi ở cả ba đường tạo bài:

- Bài sự kiện: `backend/pkg/public/service/content.go:436`.
- Bài nhiệm vụ không dữ liệu / có dữ liệu: `backend/pkg/public/service/mission.go:392,462`.

Chưa có `user-partners` thì bản chụp có `statusStaff` rỗng. Bài nộp trước khi lên tính năng không có bản chụp.

## 8. Import danh sách nhân viên

Code: `backend/pkg/admin/service/employee_import*.go`. Route dưới `/manage-codes`.

### 8.1 Tải file

`POST /manage-codes/employee-import`, multipart `file`, `partner`, `detectMissing` (`"true"`/`"false"`), `scopeDepartments` (mã nối phẩy).

- Middleware `UploadSingleXLSX` (`backend/internal/echo/upload_xlsx.go`): chỉ `.xlsx`, ≤ 10MB, kiểm trước khi ghi đĩa, tên file tạm do máy chủ đặt.
- Thứ tự trong `Create` (`employee_import.go:122`): kiểm phạm vi đối tác → đọc file → đối chiếu cột Phòng ban với danh mục → giữ chỗ đợt (khoá) → lưu file lên bucket private → tạo bản xem trước.
- Giữ chỗ đợt (`reserveImport`, `employee_import.go:196`): trong khoá `employee-import:<partnerId>`, đánh dấu `failed` các đợt `processing` không cập nhật quá 30 phút, rồi đếm đợt `preview`/`processing` của đối tác. Có thì trả 409 "Đã có 1 đợt import chưa hoàn tất. Vui lòng Apply hoặc Hủy đợt đó trước khi tạo đợt mới."
- ≤ 1.000 dòng: tạo bản xem trước ngay, trả `status = preview` kèm `counters`.
- > 1.000 dòng: trả `status = processing`, chạy nền trong goroutine; khoá Redis `employee-import:<importId>` (TTL 30 phút); lỗi hoặc panic → đợt `failed`. App hỏi `GET .../:importId/status` (`{status, percent}`) mỗi 3 giây.
- Ghi dòng thay đổi theo lô 500, cập nhật `processedRows` sau mỗi lô.

### 8.2 Đọc file

Code hiện tại; v1.7 đổi sang đọc theo tên tiêu đề, bỏ SĐT, chỉ Mã NV bắt buộc (§1A).

`employee_import_parser.go`, chép parser Gen Green:

- Dòng tiêu đề: dòng đầu tiên có ô "STT" hoặc "Họ tên", trong 6 dòng đầu (bỏ dòng trống và tối đa 5 dòng ghi chú).
- Cột tính từ cột "STT": STT, Họ tên, SĐT, Phòng ban, Mã NV.
- Bỏ dòng ví dụ "VD" và một dòng mô tả định dạng ngay sau nó.
- Kiểm từng ô, gom hết lỗi.

| Mã lỗi | Khi nào |
|---|---|
| `INVALID_STT` | STT trống hoặc không đúng 5 chữ số |
| `EMPTY_FULL_NAME` | Họ tên trống |
| `INVALID_PHONE` | SĐT trống hoặc không chuẩn hoá được về 10 số (nhận dạng 9 số do Excel bỏ số 0) |
| `EMPTY_DEPARTMENT` | Phòng ban trống |
| `INVALID_DEPARTMENT` | Không trùng mã hoặc tên một phòng ban `active` của đối tác |
| `EMPTY_EMPLOYEE_CODE` | Mã trống |
| `INVALID_EMPLOYEE_CODE` | Mã không gõ được (khác `IsValidStaffCode`) |
| `DUPLICATE_EMPLOYEE_CODE` | Mã trùng một dòng trước trong file |
| `WARNING_NAME_CASE` | Cảnh báo: có từ không viết hoa chữ cái đầu |

- Mã chuẩn hoá bằng `NormalizeStaffCode`.
- Cột Phòng ban (`employeeImportApplyDepartments`, `employee_import_match.go:46`): so không phân biệt hoa thường, chuẩn hoá Unicode. Trùng mã thắng trùng tên. Chỉ xét danh mục của đúng đối tác.
- Mã ở dòng lỗi vẫn tính là "có mặt trong file" khi rà soát nghỉ việc. Gen Green chỉ đếm dòng hợp lệ nên một dòng sai SĐT làm người đó bị nghi nghỉ.

### 8.3 Khớp: 9 loại hành động

Nạp một lần cho cả đợt (`loadEmployeeImportMatchData`): bản ghi `manage-codes` theo các mã trong file (lô 1.000), và mọi `user-partners` đang giữ mã của đối tác. So trong bộ nhớ.

Luật (`buildEmployeeImportChanges`, `employee_import_match.go:167`), mỗi dòng hợp lệ:

| Danh sách có mã | Tài khoản giữ mã | Điều kiện | Hành động |
|---|---|---|---|
| Không | Không | | `new_record` Thêm mới |
| Không | Có | | `auto_verified` Tự động duyệt (tạo bản ghi, gắn tài khoản) |
| Có | Không | Họ tên, SĐT, phòng ban đổi, hoặc bản ghi đang `terminated` | `registry_updated` Cập nhật hồ sơ |
| Có | Không | Không đổi | `unchanged` |
| Có | Có, bản ghi gắn tài khoản khác vẫn đang giữ đúng mã này | | `cancelled_mismatch` Xung đột |
| Có | Có, đúng tài khoản hoặc chưa gắn | Tài khoản chưa là `employee` | `auto_verified` |
| Có | Có, đúng tài khoản | Phòng ban trên bản ghi hoặc trên tài khoản khác file | `workplace_updated` Điều chuyển |
| Có | Có, đúng tài khoản | Bản ghi đang `terminated` | `registry_updated` (đưa về `active`) |
| Có | Có, đúng tài khoản | Còn lại | `unchanged` |

Thêm:

- `missing_from_file` Nghi ngờ nghỉ (§8.4).
- `invalid` Lỗi định dạng: một dòng thay đổi cho mỗi dòng file lỗi, gom lý do mọi ô.
- `no_match`: có trong enum, ô đếm và bộ lọc, nhưng luật khớp theo mã không sinh ra loại này (§15).

Thứ tự ưu tiên hiển thị: Xung đột → Điều chuyển → Cập nhật hồ sơ → Nghi ngờ nghỉ → Tự động duyệt → Thêm mới → Không khớp → Không đổi → Lỗi định dạng (`constants/employee_import.go`).

SĐT của tài khoản đối tác khác không được đọc, nên không ảnh hưởng kết quả.

### 8.4 Rà soát nghỉ việc

`detectMissingEmployees` (`employee_import_match.go:304`), chỉ khi `detectMissing = true`:

- Phạm vi = `scopeDepartments` Admin chọn; trống thì lấy các phòng ban có trong các dòng hợp lệ của file.
- Phạm vi rỗng → không đánh dấu ai.
- Lấy bản ghi `manage-codes` của đối tác, không `terminated`, `departmentCode` trong phạm vi, mã không có trong file → `missing_from_file`. Có tài khoản giữ mã thì dòng mang tài khoản đó.
- Phạm vi đã chốt lưu vào `detectMissingScope` của đợt. Bản xem trước trả tên các phòng trong phạm vi.

Mã cũ chỉ có mã (không có phòng ban) không bao giờ nằm trong phạm vi, nên không bị nghi nghỉ.

### 8.5 Xem trước

`GET .../employee-imports/:importId/preview`, query `page` (từ 1), `pageSize`, `sortByPriority`, `q`, `departmentCode`, `action` (lặp; `transferred` = `workplace_updated`; giá trị lạ bị bỏ).

Trả `{partner, counters, list, pagination, status, detectMissing, detectMissingScope}`.

- `counters` đếm trên toàn đợt, không theo bộ lọc.
- `q` escape regex, tìm trên mã, họ tên, SĐT.
- SĐT (kể cả trong `oldValue`/`newValue` của trường `phone`) chỉ hiện 4 số cuối nếu người xem không có `user.view_contact`.
- Đợt đã áp dụng, huỷ, hoàn tác vẫn xem được; FE ẩn nút Apply.

### 8.6 Áp dụng

`POST .../:importId/apply {confirmTerminate}`, đồng bộ (`employee_import_apply.go:58`).

1. `FindOneAndUpdate` có điều kiện `status = preview` → `processing`. Không khớp → 409 `EmployeeImportKeyNotAllowed`.
2. Context không bị huỷ khi client ngắt kết nối (`context.WithoutCancel`).
3. Đọc các dòng `preview` có hành động cần làm, theo `priority`, `row`.
4. Từng dòng: khoá người + mã (cùng khoá với người dùng tự xác nhận và Admin sửa tay), đọc lại bản ghi, chụp trạng thái trước vào `before`, rồi ghi. Mỗi 500 dòng cập nhật `updatedAt` để không bị coi là treo.
5. Dữ liệu đã đổi kể từ lúc xem trước (người dùng đổi mã, Admin sửa) → dòng `skipped`, `error = stale`, không ghi.
6. Lỗi một dòng → dòng `failed`, giữ `before` nếu đã ghi dở, chạy tiếp dòng khác.
7. Kết thúc: `completed`, hoặc `completed_with_errors` nếu có dòng `failed`.
8. Ghi audit theo lô 500; gửi thông báo ở goroutine nền.

Từng loại:

| Hành động | Ghi gì |
|---|---|
| `auto_verified` | `user-partners`: `employee`, mã, phòng ban theo file, xoá lịch gỡ. `manage-codes`: cập nhật theo file (hoặc thêm mới), `active`, gắn `userPartner`, `isUsed`. Thông báo Xác minh thành công |
| `workplace_updated` | Như trên nhưng không đổi trạng thái, mã. Thông báo Cập nhật nơi làm việc |
| `registry_updated` | Chỉ `manage-codes`: họ tên, SĐT, phòng ban theo file, về `active`. Không đụng tài khoản |
| `new_record` | Thêm `manage-codes` `active`. Mã đã có (đợt khác chen vào) thì cập nhật bản ghi đó |
| `cancelled_mismatch` | Không đổi dữ liệu. Ghi audit để Ops kiểm tay. Không thông báo |
| `missing_from_file` | Chỉ khi `confirmTerminate`. Có tài khoản `employee` giữ mã: đặt `staffRemovalScheduledAt = now + grace` (đã có lịch thì không dời, không báo lần hai), thông báo Hẹn gỡ. Không có: bản ghi → `terminated` ngay |
| `unchanged` | Ghi `lastSeenImportId` theo lô 1.000, có ảnh chụp riêng trường này để hoàn tác |
| `invalid`, `no_match` | Không làm gì, dòng `skipped` |

Kết quả trả: số từng loại, `skippedCount`, `failedCount`, tối đa 200 câu lỗi.

### 8.7 Huỷ

`POST .../:importId/cancel`: điều kiện `status = preview` → `cancelled` trong một câu cập nhật. Dòng chuyển `phase = cancelled`, giữ để tra cứu. Ghi audit. Sai trạng thái → 409.

### 8.8 Hoàn tác

`POST .../:importId/rollback` (`employee_import_rollback.go:28`):

1. Điều kiện `status ∈ {completed, completed_with_errors}` → `processing`. Sai → 409.
2. Đọc các dòng `applied` hoặc `failed`, theo `applySeq` giảm dần.
3. Từng dòng có `before`: khoá người + mã, khôi phục `user-partners` qua `SaveStaffPatch` (nguồn `rollback`), khôi phục các bản ghi `manage-codes` theo ảnh chụp (trường vắng trong ảnh thì `$unset`), xoá bản ghi do dòng đó thêm mới. Dòng thành `rolled_back`.
4. Không lỗi → `rolled_back`. Có lỗi → trả về trạng thái cũ để bấm lại; dòng đã hoàn tác không làm lại.

Đảo đủ mọi loại, gồm `registry_updated` và bản ghi bị `terminated` ngay (lỗi #3 của Gen Green). Hoàn tác ghi đè thay đổi người dùng tự làm sau lúc áp dụng; FE cảnh báo ở hộp xác nhận. Thông báo đã gửi không thu hồi.

### 8.9 Trạng thái đợt

| Từ | Sang | Khi |
|---|---|---|
| (mới) | `processing` | Giữ chỗ đợt |
| `processing` | `preview` | Tạo xong bản xem trước |
| `processing` | `failed` | Lỗi tạo bản xem trước, lỗi lưu file, hoặc treo quá 30 phút (kiểm khi có lần tải mới) |
| `preview` | `processing` → `completed` / `completed_with_errors` | Apply |
| `preview` | `cancelled` | Huỷ |
| `completed*` | `processing` → `rolled_back` | Hoàn tác thành công |

### 8.10 Lịch sử import

`GET /manage-codes/employee-imports`, query `partner`, `status`, `dateFrom`, `dateTo`, `page` (từ 0), `limit`. Item: `importId`, `fileName`, `uploadedBy`, `status`, `totalRecords`, `counters`, `createdAt`.

## 9. Gỡ nhân viên sau thời gian chờ

`RunStaffRemovalCron` (`backend/pkg/admin/service/staff_removal.go:36`), đăng ký ở `backend/pkg/admin/schedule/init.go:40`.

| ENV | Mặc định | Ghi chú |
|---|---|---|
| `STAFF_REMOVAL_CRON` | `0 0 8 * * *` | robfig/cron có giây, giờ Hồ Chí Minh. Sai cú pháp thì log và bỏ job, không ảnh hưởng job khác |
| `STAFF_REMOVAL_GRACE_PERIOD` | `168h` | Dev đặt `2m` để thử. Giá trị ≤ 0 thì dùng 7 ngày |

Không bắt buộc khai (`backend/internal/config/env.go:69`). Tên hai biến chép của Gen Green.

Một lượt cron:

1. Khoá Redis `cron:staff-removal` (TTL 30 phút). Pod khác đang giữ khoá thì bỏ lượt.
2. Quét `user-partners` có `statusStaff = employee`, `staffRemovalScheduledAt <= now`, theo `_id` từng lô 200.
3. Từng người: khoá người, đọc lại; không còn tới hạn (vừa được import lại, Admin vừa sửa) thì bỏ qua.
4. `manage-codes` của mã hoặc của `userPartner` → `terminated`, bỏ `userPartner`, `usedBy`, `usedAt`, `isUsed = false`. Làm trước để lượt sau làm lại được nếu bước 5 hỏng.
5. `SaveStaffPatch` với điều kiện vẫn tới hạn: `not_verify`, xoá mã, phòng ban, lịch gỡ. Nguồn `removal`.
6. Thông báo Đã gỡ, audit không người thao tác.
7. Dọn dòng `preview` của đợt `failed` cũ hơn 24 giờ, lọc theo `createdAt` của dòng (lỗi #2 của Gen Green lọc theo trường không tồn tại).

Import lại có người này (`auto_verified` hoặc `workplace_updated`) trước hạn → xoá lịch gỡ.

## 10. Thông báo

`NotifyStaffRegistry` (`backend/internal/service/staff_registry_notify.go:39`), type `staff_registry`, gắn theo đối tác. Lưu khoá câu + tham số; câu dựng theo ngôn ngữ người xem (`notification.go`, `GetContentLang`). Gửi theo lô 200. Lỗi chỉ log.

| Khoá | Tiêu đề | Ai gửi |
|---|---|---|
| `staffRegVerified` | Xác minh nhân viên thành công | Người dùng xác nhận mã có bản ghi HR; Apply `auto_verified` |
| `staffRegWorkplace` | Cập nhật nơi làm việc | Apply `workplace_updated` |
| `staffRegScheduled` | Mã nhân viên của bạn không còn hợp lệ ("... sau %s ngày") | Apply `missing_from_file` có tài khoản |
| `staffRegRemoved` | Mã nhân viên của bạn không còn hợp lệ | Cron gỡ |
| `staffRegFailed` | Xác minh nhân viên thất bại | Có câu vi/en, không đường nào gửi (§15) |

Câu đặt ở `backend/internal/locale/properties/{vi,en}/staff_registry_notification.properties`. Chữ "tập đoàn" đổi thành tên đối tác. Mỗi thay đổi đúng một thông báo (lỗi #1 của Gen Green gửi hai lần).

## 11. Lọc, cột, xuất

### 11.1 Bộ lọc chung

Query `accountType` (`staff` | `creator`), `departmentCode`, `departmentUnassigned` (`"true"`). Kiểu `mgquery.DepartmentFilter` (`backend/internal/util/mgquery/common.go`).

| Bộ lọc | `user-partners` (phòng hiện tại) | `contents` (bản chụp) |
|---|---|---|
| `staff` | `statusStaff = employee` | `staffSnapshot.statusStaff = employee` |
| `creator` | `statusStaff = not_employee` (không gồm chưa khai, `not_verify`) | `staffSnapshot.statusStaff = not_employee` |
| `departmentCode = X` | `employee` và `departmentCode = X` | `staffSnapshot.departmentCode = X` |
| Chưa phân phòng ban | `employee` và không có mã | `employee` và không có mã; cộng bài cũ không có bản chụp (trừ khi đã chọn `staff`) |
| Mâu thuẫn (`creator` + phòng ban, hoặc chưa phân + một mã) | Rỗng | Rỗng |

Lọc theo phân loại không trả bài cũ không có bản chụp.

### 11.2 Từng màn

| Màn | API | Thêm |
|---|---|---|
| Mã nhân viên | `GET /manage-codes` | Query `keyword` (mã/họ tên/SĐT, escape regex), `departmentCode`, `departmentUnassigned`, `employmentStatus`, `matched`. Item thêm `fullName`, `phone` (che theo quyền), `departmentCode/Name`, `employmentStatus`, `userPartner`, `importedAt` |
| Creator | `GET /partners/users` | Bộ lọc §11.1, giao với lọc `statusStaffs` sẵn có. Item thêm `departmentCode/Name` (chỉ khi `employee`), `staffRemovalScheduledAt` |
| Nội dung | `GET /contents` | Bộ lọc §11.1 theo bản chụp. Item thêm `userPartner {statusStaff, departmentCode, departmentName}` lấy từ bản chụp |
| Thống kê nhân viên | `GET /events/staff-statistic` | Bộ lọc §11.1 theo phòng hiện tại. Item thêm phòng ban. Lọc `creator`: bảng liệt kê nhóm đó, dòng "Tổng — Nhân viên" = 0 |

### 11.3 Xuất file

`POST /data-exports`, `condition` thêm `accountType`, `departmentCode`, `departmentUnassigned` (nhận cả boolean). File tôn trọng bộ lọc.

- Creator (cả bản đầy đủ và bản rút gọn): thêm cột "Phòng ban". Không phải nhân viên "—", nhân viên chưa có phòng "Chưa phân phòng ban".
- Nội dung: thêm "Phân loại" (Cán bộ/Nhân viên / Không phải là nhân viên / Chưa khai báo) và "Phòng ban" theo bản chụp. Bài cũ: "Chưa khai báo", "Chưa phân phòng ban".

## 12. Bảng thống kê theo phòng ban

`GET /events/staff-statistic/by-department`, cùng query với `/events/staff-statistic`, quyền `statistic.view`. Code `staff_statistic_department.go:78`.

Trả `data.list[]: {code, name, staffCount, staffWithContent, contentCount, view, reward}` và `data.total`.

| Cột | Nguồn |
|---|---|
| `staffCount` | `user-partners` đã tham gia (`isJoined`), theo phòng hiện tại |
| `contentCount`, `staffWithContent` | `contents` không `rejected`, trong bộ lọc chiến dịch/ngày, theo bản chụp |
| `view`, `reward` | `event-rewards` cùng điều kiện, gom theo bài; phòng của khoản thưởng = bản chụp của bài; khoản không gắn bài = phòng hiện tại của người nhận |

Dòng:

- Mỗi phòng `active` một dòng, theo `order` giảm dần rồi tên. Phòng đã ẩn chỉ hiện khi có số liệu.
- Mã cũ còn trên bài mà không còn trong danh mục: dòng riêng, tên lấy từ bản chụp.
- Hai dòng cuối: `_unassigned` (Chưa phân phòng ban, gồm bài cũ không có bản chụp), `_not_employee` (Không phải nhân viên).
- `total` cộng các dòng; riêng `total.staffWithContent` đếm người không trùng (người chuyển phòng có bài ở hai dòng).

FE tự xuất CSV từ bảng.

## 13. API

### 13.1 Admin (`/api/admin`)

Mọi API kiểm quyền RBAC (`routeauth/registry_routes.go`) và phạm vi đối tác ở service.

| Method | Path | Quyền | Ghi chú |
|---|---|---|---|
| GET | `/departments` | `department.view` hoặc `code.view`, `user_partner.view`, `content.view`, `statistic.view` | `partner`, `page` (từ 0), `limit`, `keyword`, `status` → `{list, total, limit}` |
| POST | `/departments` | `department.edit` | `{partner, code?, name, parentName?, order}` |
| PUT | `/departments/:id` | `department.edit` | Như trên |
| PATCH | `/departments/:id/status` | `department.edit` | Đảo trạng thái |
| POST | `/departments/import` | `department.edit` | §6.4 |
| GET | `/manage-codes` | `code.view` | Query thêm §11.2 |
| POST | `/manage-codes/employee-import` | `code.import` | §8.1 |
| GET | `/manage-codes/employee-imports` | `code.view` | §8.10 |
| GET | `/manage-codes/employee-imports/:importId/status` | `code.view` | `{status, percent}` |
| GET | `/manage-codes/employee-imports/:importId/preview` | `code.view` | §8.5 |
| POST | `/manage-codes/employee-imports/:importId/cancel` | `code.import` | §8.7 |
| POST | `/manage-codes/employee-imports/:importId/apply` | `employee_registry.apply` | §8.6 |
| POST | `/manage-codes/employee-imports/:importId/rollback` | `employee_registry.rollback` | §8.8 |
| PUT | `/user-partners/:id/staff-status` | `user_partner.edit_staff_status` | Body thêm `departmentCode` §7.3 |
| GET | `/partners/users`, `/contents`, `/events/staff-statistic` | Quyền sẵn có | Query thêm §11.1 |
| GET | `/events/staff-statistic/by-department` | `statistic.view` | §12 |
| POST | `/data-exports` | Quyền sẵn có | `condition` thêm §11.3 |

`importId` hoặc `id` phòng ban của đối tác ngoài phạm vi → 403. Không tồn tại → lỗi không tồn tại. Xung đột trạng thái → 409 (`respondImportError` trong `handler/employee_import.go`).

### 13.2 Public

| Method | Path | Thay đổi |
|---|---|---|
| GET | `/partners/:id/status-employee` | Thêm `department {code, name}`, `hasDepartmentCatalog` |
| POST | `/users/confirm-is-staff` | Bỏ qua trường phòng ban; chặn đổi mã khi đã là nhân viên; phòng ban theo danh sách |

Không có API công khai đọc danh mục, không có API người dùng tự sửa phòng ban.

### 13.3 Mã lỗi mới

`backend/internal/locale/department.go`, `staff_code.go`: `DepartmentKeyCodeExisted`, `DepartmentKeyNameExisted`, `DepartmentKeyNotFound`, `DepartmentKeyParentNameInvalid`, `DepartmentKeyImportInvalidFile`, `DepartmentKeyImportFileTooBig`, `DepartmentKeyImportRowLimit`, `EmployeeImportKeyPending`, `EmployeeImportKeyNotAllowed`, `EmployeeImportKeyNotFound`, `EmployeeImportKeyInvalidFile`, `EmployeeImportKeyFileTooBig`, `StaffCodeKeyAlreadyConfirmed`. Câu vi và en.

## 14. Quyền RBAC, migration, frontend

### 14.1 Quyền

| Quyền | Cho phép |
|---|---|
| `department.view` | Menu Phòng ban |
| `department.edit` | Thêm, sửa, ẩn/hiện, import danh mục |
| `code.import` (sẵn có) | Tải file danh sách nhân viên, huỷ đợt |
| `code.view` (sẵn có) | Xem trạng thái, bản xem trước, lịch sử import |
| `employee_registry.apply` | Áp dụng đợt |
| `employee_registry.rollback` | Hoàn tác đợt |

- Khai ở `backend/internal/constants/permission.go` (danh mục 94 → 98 mã), mô tả màn hình ở `permission_docs.go`.
- `SeedRoles`: vai trò `admin` có đủ 4 mã. Kỹ thuật hỗ trợ không tự nhận `department.view` (`permission_roles.go`).
- `RBACAdminFullCodes` thêm 4 mã (20 → 24), để chạy tay luôn đưa admin về đủ quyền.
- Golden test ma trận route × quyền (`backend/pkg/admin/router/testdata/role-route-*.golden.tsv`) thêm 13 dòng cho các route mới.

### 14.2 Migration `rbac-v9`

`backend/pkg/admin/server/initialize/rbac_migrations.go:124`: cấp 4 mã cho vai trò `admin`. Chạy khi admin khởi động, chỉ một lần theo dấu.

`TestRBACMigrationsWellFormed` đổi luật: dấu phải dạng `rbac-v<số>`, tăng dần, không trùng; cho phép hở số. Lý do ở §4.

Khi `develop` gộp nhánh này: thứ tự trong `rbacMigrations` phải là `... v7, v8 (crawl), v9 (phòng ban)`.

### 14.3 Admin FE

| Màn | File | Nội dung |
|---|---|---|
| Phòng ban | `admin/src/pages/department/` | Bảng theo đối tác, tìm, lọc trạng thái, thêm/sửa, ẩn/hiện, modal import + file mẫu `admin/public/file-mau-danh-muc-phong-ban.xlsx` |
| Mã nhân viên | `admin/src/pages/manage-code/` | Thêm cột, bộ lọc, nút "Import danh sách nhân viên" (file mẫu `file-mau-danh-sach-nhan-vien.xlsx`), "Lịch sử import" |
| Lịch sử import, xem trước | `admin/src/pages/manage-code/employee-imports/` | Ô đếm, lọc loại/phòng ban/tìm, 50 dòng/trang, Apply ẩn khi thiếu quyền, checkbox xác nhận nghỉ việc, Hoàn tác có hộp cảnh báo, hỏi trạng thái mỗi 3 giây |
| Ô lọc dùng chung | `admin/src/components/department-filter/` | Phân loại + Phòng ban; ẩn khi chưa chọn đối tác hoặc đối tác không có phòng `active`; nạp tối đa 500 phòng |
| Creator, Nội dung | `pages/user-partner/`, `pages/content/` | Lọc + cột; hộp Sửa trạng thái nhân viên thêm ô Phòng ban |
| Thống kê | `pages/event-statistic/` | Lọc phòng ban, cột Phòng ban, bảng theo phòng ban + xuất CSV |

### 14.4 App người dùng

- `fecredit/`, `creator-app/`, `hdbank/` trang tài khoản: mục "Thông tin công tác", ô Phòng ban chỉ xem (`department.name`, trống thì "Chưa phân phòng ban"). Chỉ hiện khi `hasDepartmentCatalog`.
- `hdbank/` có popup mã nhân viên và chặn nộp bài chiến dịch chỉ dành cho nhân viên như `fecredit/` (`401ccb188`), đa ngôn ngữ vi/en.
- Popup `ModalStaffCode` ở `frontend/`, `fecredit/`, `creator-app/`, `hdbank/` chỉ nhập mã.
- Phần đổi theo v1.7: §1A.

## 15. Chỗ code khác PRD v1.4 (đã xử lý)

PRD v1.5 đã sửa theo các mục "Sửa PRD"/"Ghi rõ"/"Giữ" dưới đây; mục 3 đã sửa code.

| # | PRD v1.4 | Code | Xử lý |
|---|---|---|---|
| 1 | FR-017: bước `rbac-v8` | `rbac-v9`, test dấu migration nới (§14.2) | Sửa PRD |
| 2 | FR-017: `code.import` cho import, xem trước, huỷ | Tải file, huỷ = `code.import`; xem trạng thái, xem trước, lịch sử = `code.view` | Giữ code: xem là quyền xem. Sửa PRD |
| 3 | FR-002: ẩn phòng ban thì không cho chọn mới khi admin sửa tay | Hộp sửa trạng thái hiện cả phòng đã ẩn (nhãn "(Ẩn)"); `PUT /staff-status` không kiểm `status` (`backend/pkg/admin/service/staff_status.go:114-121`) | Đã sửa code (`734605e9d`): modal chỉ hiện phòng `active` + phòng đang thuộc, backend từ chối gán mới phòng `inactive` (`DepartmentKeyInactive`), có test tích hợp |
| 4 | FR-013: năm loại thông báo | Bốn loại được gửi. "Xác minh thất bại" có câu nhưng không đường nào gửi: v1.2 bỏ từ chối theo SĐT, Xung đột không thông báo | Sửa PRD: bỏ loại này |
| 5 | FR-013: câu Hẹn gỡ "sau 7 ngày" | Số ngày lấy từ `STAFF_REMOVAL_GRACE_PERIOD`, làm tròn lên, tối thiểu 1 | Giữ code |
| 6 | FR-009: danh sách mã lỗi | Thêm `INVALID_EMPLOYEE_CODE`. SĐT bắt buộc, STT bắt buộc 5 chữ số (như Gen Green); SĐT chỉ không dùng để khớp | Ghi rõ vào PRD |
| 7 | FR-010: loại `no_match` | Không bao giờ sinh ra khi khớp theo mã; ô đếm luôn 0 | Giữ (FE nhận đủ enum) |
| 8 | FR-002: import danh mục "cả file hoặc không" | Đúng ở bước kiểm. Bước ghi không transaction; lỗi DB giữa chừng giữ phần đã ghi, import lại chạy tiếp | Giữ, ghi rõ |
| 9 | FR-002: mã tự sinh "bỏ qua mã đã dùng" | Số lớn nhất + 1, tính cả mã trên bài, không lấp chỗ trống | Giữ (§1.3 câu 4) |
| 10 | Không nói | Gửi lại đúng mã khi đã có phòng ban: giữ phòng đang có | Giữ |
| 11 | Không nói | Bảng theo phòng ban: phòng đã ẩn chỉ hiện khi có số liệu; mã cũ còn trên bài thành dòng riêng | Giữ |

## 16. Bảo mật

| Chủ đề | Cách làm |
|---|---|
| IDOR | Phòng ban tra theo `id` rồi kiểm `partner` của bản ghi; đợt import tra theo `importId` rồi kiểm `partner` của đợt. Có test HTTP 403 |
| Phạm vi đối tác | `isAllowStaffPartner`, partner rỗng bị từ chối |
| Upload | `.xlsx` ≤ 10MB (nhân viên), `.xlsx`/`.csv` ≤ 5MB (danh mục). Kiểm trước khi đọc; trần giải nén 200MB / XML 64MB chống zip bomb |
| File gốc | Bucket private, tên `<importId>.xlsx`, không dùng tên người dùng đặt |
| Dữ liệu cá nhân | Code hiện tại che SĐT còn 4 số cuối nếu thiếu `user.view_contact`; v1.7 bỏ hẳn SĐT khỏi danh sách. Có test quét PII trong response |
| Tìm kiếm | Escape regex (`regexp.QuoteMeta`) |
| Lỗi trả client | Câu chung theo locale; lý do chi tiết ở log và trường `error` không trả ra |
| Audit | `department.import`, mỗi dòng áp dụng, huỷ/áp dụng/hoàn tác đợt, tự gỡ nhân viên |

## 17. Triển khai

1. Không có ENV bắt buộc. Muốn thử cron trên dev: `STAFF_REMOVAL_GRACE_PERIOD=2m`, có thể đặt `STAFF_REMOVAL_CRON=0 */1 * * * *`.
2. Index tự tạo khi service kết nối Mongo. 4 collection mới tạo khi có dữ liệu đầu tiên.
3. `rbac-v9` (và `rbac-v10` khi code xong) tự chạy khi admin khởi động. Sau deploy kiểm vai trò admin, `ops_manager` có 4 quyền mới.
4. Vai trò admin trên môi trường đã bị bỏ tick quyền: chạy `POST /migration/rbac-admin-full` (dryRun trước, rồi gửi `confirmEmails`).
5. Không có migration dữ liệu. Bài cũ không có bản chụp; mã cũ giữ nguyên.
6. Vận hành HDBank: tạo danh mục bằng import file 442 đơn vị trước, rồi mới import danh sách nhân viên (cột Phòng ban phải khớp danh mục).

## 18. Test

Unit (không cần Mongo), chạy ngày 24/12 trên nhánh, đều pass:

- `internal/config` (ENV mặc định của cron), `internal/constants` (danh mục 98 mã, `SeedRoles`), `internal/util/mgquery` (bộ lọc).
- `pkg/admin/model/request`, `pkg/admin/router/routeauth` (route phòng ban trong registry), `pkg/admin/server/initialize` (dấu migration).
- `internal/service` (`StaffPatch`), `pkg/public/service` (khớp danh sách, câu thông báo), `pkg/admin/service` (parser, bảng khớp, phạm vi rà soát, đếm, mã tự sinh, che SĐT, nhãn xuất file).

Tích hợp (`-tags integration`, Mongo thật `127.0.0.1:27099`, mỗi test một DB riêng):

| File | Nội dung chính |
|---|---|
| `pkg/admin/service/department_e2e_test.go` | CRUD + IDOR, admin sửa phòng ban |
| `pkg/admin/service/department_import_e2e_test.go` | File 442 đơn vị HDBank → `PB0001`…`PB0442`, import lại 0/0/442, các luật lỗi, tạo tay |
| `pkg/admin/service/department_filter_e2e_test.go` | Lọc Creator, Nội dung, Thống kê, bảng theo phòng ban, xuất file, danh sách nhân viên |
| `pkg/admin/service/employee_import_e2e_test.go` | Đủ 9 loại, Apply + Hoàn tác, xác nhận nghỉ việc + cron, import lại huỷ lịch gỡ, phạm vi rà soát, đồng thời + 409, IDOR, phòng ban đối tác khác, file lỗi, xử lý nền lỗi → `failed`, `SaveStaffPatch` |
| `pkg/admin/service/employee_import_gen_green_e2e_test.go` | Hai file mẫu Gen Green ra đúng số đếm |
| `pkg/public/service/staff_department_e2e_test.go` | Xác nhận nhân viên lấy phòng ban theo danh sách, chặn đổi mã, bản chụp trên bài |
| `pkg/public/service/staff_registry_notify_e2e_test.go` | Mỗi thay đổi một thông báo |
| `pkg/admin/router/department_http_e2e_test.go`, `employee_import_http_e2e_test.go` | Qua HTTP: quyền, 403, 409 |

Lần chạy ngày 24/12 trên head `15c4a8510`, lọc theo tên test của tính năng (`-run 'Department|EmployeeImport|SaveStaffPatch|ConfirmIsStaff|StaffSnapshot|StaffDepartment|SnapshotMatches|StaffRegistry'`): `pkg/admin/service` pass (154 giây), `pkg/public/service` pass (55 giây), `pkg/admin/router` pass (26 giây).

Chưa chạy trong lần này: toàn bộ `go test ./...` (cả test ngoài tính năng), typecheck admin FE, build `fecredit/`, `creator-app/`.

## 19. Rủi ro và việc chưa làm

### 19.1 Rủi ro

| Rủi ro | Mức | Giảm thiểu |
|---|---|---|
| Đối tác bật mã nhân viên mà chưa có mã nào sẽ không xác nhận được (v1.7), kể cả đối tác đang tắt kiểm mã và không dùng phòng ban | Cao | Rà trước khi deploy; chờ chốt OQ-9 |
| `ops_manager` có quyền Apply/Hoàn tác nhưng không có `code.view`, `code.import`, `user_partner.edit_staff_status` (`permission_roles.go:60-76`) | Trung bình | Chờ chốt OQ-8 |
| Ops bật rà soát với file chỉ có một phần nhân sự | Cao | Rà soát mặc định tắt; phạm vi theo phòng trong file; checkbox xác nhận; chờ 7 ngày; Hoàn tác |
| Apply chạy đồng bộ trong request. Đợt vài nghìn dòng có thể quá thời gian chờ của proxy | Trung bình | Server chạy tiếp (`WithoutCancel`), FE tải lại trang là thấy kết quả. Nếu thành vấn đề thì chuyển Apply sang chạy nền như bước xem trước |
| Tiến trình chết giữa lúc Apply: đợt treo `processing`, sau 30 phút thành `failed`. Đợt `failed` không Hoàn tác được dù đã ghi một phần | Thấp | Các dòng đã ghi có `before`. Chưa có nút; nếu xảy ra cần script hoàn tác theo `before` |
| Khoá danh mục dùng `keyedlock` TTL 10 giây. Import 5.000 dòng hoặc đổi tên phòng đông người có thể vượt 10 giây | Thấp | Admin hiếm khi sửa danh mục cùng lúc; index unique vẫn chặn trùng |
| Bảng theo phòng ban đọc mọi bài của đối tác trong bộ lọc vào bộ nhớ (chỉ `user`, `staffSnapshot`) | Thấp | Lọc theo chiến dịch/ngày như màn Thống kê. Theo dõi khi đối tác lớn |
| Cron gỡ quét `user-partners` theo `statusStaff`, `staffRemovalScheduledAt`, chưa có index riêng | Thấp | Chạy một lần/ngày, theo lô 200 |
| Ô chọn phòng ban trên admin nạp tối đa 500 phòng. HDBank 442 | Thấp | Đối tác vượt 500 thì phải đổi sang tìm theo chữ gọi API |
| Hoàn tác ghi đè thay đổi người dùng tự làm sau Apply | Trung bình | Cảnh báo ở hộp xác nhận |

### 19.2 Việc chưa làm

- Toàn bộ §1A.
- `hdbank/` mới có popup chỉ nhập mã và mục phòng ban chỉ xem (`401ccb188`), đa ngôn ngữ vi/en (`4bea64863` → `5c12331a4`). HDBank phải có popup trước khi bật.
- `creator-app/` chưa build local sau thay đổi; cần kiểm trên dev.
- Chưa có API, màn xem `department-histories`.
- Chưa có xuất file kết quả xem trước (ngoài phạm vi PRD).
