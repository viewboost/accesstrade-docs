# Product Requirements Document: Phòng ban cho nhân viên trên Ambassador

**Date:** 2026-12-22
**Author:** Nguyễn Đăng Định
**Reviewer:** Vinh Nguyễn
**Version:** 1.6 — thêm web riêng HDBank
**Project Level:** Level 3
**Status:** Draft — chờ review
**Phạm vi:** Đối tác đã bật mã nhân viên (`enableStaffCode`). Đối tác chưa bật không đổi hành vi.

---

## Document Overview

PRD clone tính năng **phân nhóm nhân viên theo nơi làm việc** của Gen Green (repo vcreator) sang Ambassador. Ba phần:

1. **Danh mục phòng ban** theo từng đối tác: một danh sách phẳng (mã + tên). Gen Green dùng 3 cấp Thương hiệu → Công ty → Cơ sở vì Vin có nhiều đơn vị; mỗi đối tác Ambassador là một ADV nên chỉ cần một cấp, tương ứng cấp Cơ sở/Bộ phận của Gen Green.
2. **Gắn phòng ban cho nhân viên**: theo mã nhân viên trong danh sách HR; Admin sửa tay, xem, lọc, xuất theo phòng ban; bài nộp lưu phòng ban lúc nộp.
3. **Danh sách nhân viên do HR cung cấp** (employee registry): import Excel có xem trước, tự khớp tài khoản, phát hiện điều chuyển và nghỉ việc, gỡ tư cách nhân viên sau thời gian chờ.

Gen Green chia ba phần này thành V1, V2, V3. Ambassador làm một lần, một PRD.

### Nguyên tắc

**Bám sát Gen Green.** Bản đó đã chạy production. Câu chữ hiển thị, luật khớp, chín loại hành động của import, thời gian chờ 7 ngày đều chép nguyên.

Chỉ đi khác ở ba loại tình huống, ghi rõ lý do tại chỗ:
1. **Bắt buộc**: Ambassador đa đối tác, Gen Green một đơn vị (mục 2.2).
2. **Đã có sẵn trên Ambassador**: dùng lại luồng mã nhân viên, quyền RBAC, trang Mã nhân viên thay vì dựng song song (mục 2.3).
3. **Lỗi đã kiểm chứng trên code Gen Green**: sửa, không port (mục 2.4).

**Related Documents:**
- Gen Green PRD V1 (popup, nơi làm việc 3 cấp, xác minh thủ công): [../../gen-green/registration-grouping/prd-registration-v1-2026-04-12.md](../../gen-green/registration-grouping/prd-registration-v1-2026-04-12.md)
- Gen Green PRD V2 (employee registry, import): [../../gen-green/registration-grouping/prd-registration-v2-2026-04-12.md](../../gen-green/registration-grouping/prd-registration-v2-2026-04-12.md)
- Gen Green logic import cho người không làm kỹ thuật: [../../gen-green/registration-grouping/overview-v2-import-logic.md](../../gen-green/registration-grouping/overview-v2-import-logic.md)
- Gen Green PRD V3 (lọc/cột tab Nội dung, Creator, export, suy phòng ban + phạm vi rà soát): [../../gen-green/registration-grouping/prd-registration-v3-2026-04-30.md](../../gen-green/registration-grouping/prd-registration-v3-2026-04-30.md)
- Gen Green V3 tổng quan: [../../gen-green/registration-grouping/overview-v3.md](../../gen-green/registration-grouping/overview-v3.md)
- PRD Mã nhân viên Ambassador (nền của PRD này): [../employee-code/prd-employee-code-2026-08-06.md](../employee-code/prd-employee-code-2026-08-06.md)
- Tech spec phòng ban cho nhân viên (theo code nhánh `feat/staff-workplace-department`): [techspec-phong-ban-nhan-vien-2026-12-24.md](./techspec-phong-ban-nhan-vien-2026-12-24.md)
- Code nguồn: `Vin-VCreator/vcreator`, nhánh `develop` @`2041d524` (29/09/2026)
- Code đích: `AT-Core/ambassador`, nhánh `release` @`bff5c8aea` (18/12/2026)

---

## 0. Thuật ngữ

| Thuật ngữ | Định nghĩa |
|---|---|
| Phòng ban | Đơn vị làm việc của nhân viên trong một đối tác, một cấp (collection `departments`). Tương ứng cấp 3 Cơ sở/Bộ phận của Gen Green (*workplace unit*) |
| Chưa phân phòng ban | Nhân viên (`employee`) chưa có phòng ban: mã không có trong danh sách hoặc bản ghi thiếu phòng ban |
| Danh sách nhân viên (employee registry) | Danh sách chính thức do HR đối tác gửi: mã NV, họ tên, SĐT, phòng ban. Nguồn sự thật để xác minh nhân viên |
| Đợt import | Một lần upload file danh sách nhân viên. Trạng thái: đang xử lý → xem trước → áp dụng / huỷ / hoàn tác |
| Xem trước (dry-run preview) | Bước tính sẵn mọi thay đổi trước khi ghi, để Admin kiểm rồi mới bấm Áp dụng |
| Hoàn tác (rollback) | Đảo ngược các thay đổi một đợt import đã áp dụng |
| Rà soát nghỉ việc | Chế độ import khi file là danh sách đầy đủ: ai có trong hệ thống mà vắng trong file thì bị đánh dấu "Nghi ngờ nghỉ" |
| Thời gian chờ (grace period) | 7 ngày từ lúc xác nhận nghỉ việc tới lúc hệ thống gỡ tư cách nhân viên |
| `statusStaff` | Trạng thái nhân viên trên `user-partners`: `employee`, `not_employee`, `not_verify` (rỗng = chưa hỏi) |
| Khớp (match) | Bản ghi danh sách nhân viên đã gắn với một tài khoản Ambassador trong cùng đối tác |

---

## 1. Executive Summary

Ambassador đã biết ai là nhân viên (PRD Mã nhân viên), nhưng chưa biết **nhân viên thuộc bộ phận nào**. PRD Mã nhân viên ghi nhận đây là giới hạn đã biết: *"Không có cách nhóm nhân viên theo bộ phận. Muốn số liệu theo phòng ban/khu vực thì phải xử lý ngoài hệ thống bằng chính file mã Ops giữ"* (`prd-employee-code-2026-08-06.md:875`).

Gen Green đã giải bài này. PRD này đưa sang Ambassador, gắn theo từng đối tác.

```
Admin đối tác ──► Danh mục phòng ban (theo đối tác, 1 cấp)
                      │
HR đối tác ──► Import danh sách nhân viên ──► Xem trước 9 loại thay đổi ──► Áp dụng
                      │                                                        │
Người dùng ──► Xác nhận nhân viên: nhập mã ──► khớp danh sách theo mã ─┤
                                                                               ▼
                            user-partners: statusStaff, staffCode, phòng ban
                                                                               │
Admin vận hành ◄── Lọc / cột / xuất theo phòng ban ở tab Creator, Nội dung, Thống kê nhân viên
```

**Kết quả mong đợi:** Ops trả lời "bao nhiêu nhân viên bộ phận X tham gia chiến dịch Y" ngay trên admin, không cần xuất file rồi ghép tay.

---

## 2. Bối cảnh

### 2.1 Hiện trạng Ambassador — đã verify trên `release` @`bff5c8aea`

| Thành phần | Hiện trạng | Bằng chứng |
|---|---|---|
| Trạng thái nhân viên | `user-partners.statusStaff` (`employee` / `not_employee` / `not_verify`), `staffCode` đã chuẩn hoá. Chỉ `employee` tính là nhân viên | `backend/internal/model/mg/user_partner.go:13-23`, `internal/constants/staff_code.go:13-30` |
| Danh sách mã hợp lệ | `manage-codes` theo đối tác, mỗi bản ghi chỉ có mã. Không có họ tên, SĐT, đơn vị | `internal/model/mg/manage_code.go:22-35` |
| Cờ theo đối tác | `enableStaffCode`, `requireStaffCodeValidation`, `allowedEmailDomains`, `requireCompanyEmailLogin` | `internal/model/mg/partner.go:33-55` |
| Xác nhận nhân viên | `GET /partners/:id/status-employee`, `POST /users/confirm-is-staff` `{partner, isStaff, code}`. Một chiều: người dùng không tự gỡ nhãn nhân viên | `pkg/public/router/partner.go:25`, `pkg/public/router/user.go:46`, `pkg/public/service/staff_code.go:38-227` |
| App có luồng nhân viên | Chỉ `frontend/`, `fecredit/`, `creator-app/` (popup `ModalStaffCode`, trang tài khoản). 13 app ADV khác không có | `fecredit/src/components/layout/main/header/index.tsx:117-126` |
| SĐT người dùng | `users.phone` có `verified`, `verifiedAt` | `internal/model/mg/user.go:23,138-143` |
| Admin sửa trạng thái nhân viên | `PUT /user-partners/:id/staff-status`, bắt buộc lý do, ghi audit | `pkg/admin/service/staff_status.go:155-188` |
| Trang Mã nhân viên | `/manage-code`: CRUD, import 1 cột mã, gỡ mã. Quyền `code.view`, `code.edit`, `code.import` | `admin/config/routes.ts:284-288`, `routeauth/registry_routes.go:163-168` |
| Thống kê nhân viên | Đếm nhân viên / ngoài / chưa khai, bảng từng nhân viên. Không có chiều phòng ban | `pkg/admin/service/staff_statistic.go`, `admin/src/pages/event-statistic/components/staff-statistic.tsx:204-272` |
| Tab Creator | Lọc "Trạng thái nhân viên", cột Nhân viên + Mã nhân viên | `admin/src/pages/user-partner/components/filter.tsx:108-121`, `table.tsx:135-167` |
| Tab Nội dung | Không có lọc hay cột nhân viên | `admin/src/pages/content/components/filter.tsx:172-269` |
| Xuất dữ liệu | Creator có cột Nhân viên, Mã nhân viên. Nội dung không có. Chưa có chọn cột | `pkg/admin/service/export_user_partner.go:44-45`, `export_content.go:26-48` |
| Import có sẵn | Mã nhân viên: bỏ qua dòng lỗi, trả danh sách lỗi. Thưởng thêm: lỗi cú pháp thì từ chối cả file. **Không có bước xem trước** | `pkg/admin/service/manage_code.go:292-470`, `event_bonus.go:497-720` |
| Hạ tầng | Cron (`robfig/cron`, có giây), thông báo `Notification().Push`, audit `Audit().CreateAudits`, RBAC + migration `rbacMigrations` | `pkg/admin/schedule/init.go:13-37`, `internal/service/notification.go`, `internal/service/audit.go`, `server/initialize/rbac_migrations.go:63-117` |

### 2.2 Hai khác biệt bắt buộc do kiến trúc

1. **Gen Green một đơn vị, Ambassador nhiều đối tác.** Gen Green lưu nơi làm việc trên `users` và danh mục dùng chung toàn hệ thống. Ambassador mỗi đối tác một sơ đồ tổ chức, một người có thể là nhân viên của đối tác này mà không phải của đối tác kia. Vì vậy:
   - Danh mục phòng ban, danh sách nhân viên, đợt import đều có trường `partner`.
   - Mỗi đối tác là một ADV → danh mục chỉ một cấp (anh Vĩnh chốt 23/12).
   - Phòng ban của người dùng lưu trên `user-partners`, cạnh `statusStaff` và `staffCode`.
   - Mã (`code`) của phòng ban và mã nhân viên chỉ cần duy nhất **trong một đối tác**.
2. **Gen Green phân quyền bằng tài khoản root, Ambassador dùng RBAC theo đối tác.** Mọi thao tác Gen Green chặn bằng `IsRoot` ở đây thành quyền RBAC riêng, và admin chỉ thấy đối tác trong phạm vi của mình (`StaffInfo.IsAllowPartner`).

### 2.3 Dùng lại cái Ambassador đã có, không dựng song song

| Gen Green | Ambassador làm thế nào |
|---|---|
| `users.accountType` (`creator`/`staff`) + `staffStatus` (`pending`/`verified`/`rejected`/`pending_removal`) | Dùng `user-partners.statusStaff` sẵn có. Thêm trường hẹn gỡ (FR-012). Không thêm `accountType` |
| Popup hoàn thiện hồ sơ (họ tên, SĐT + OTP, email) | Không port. Ambassador đã có luồng đăng ký, xác thực SĐT/email riêng. Popup xác nhận nhân viên sẵn có giữ nguyên; phòng ban theo mã (FR-005) |
| `employee-registries` (collection mới) | **Mở rộng `manage-codes`**: thêm họ tên, SĐT, phòng ban, trạng thái làm việc, tài khoản đã khớp. Một nơi duy nhất cho "mã hợp lệ", `requireStaffCodeValidation` vẫn đọc chỗ này |
| Admin xác minh tay `pending` → `verified`/`rejected` | Ambassador không có hàng chờ xác minh: mã hợp lệ là thành nhân viên ngay. Giữ nguyên. Admin sửa tay bằng chức năng sửa trạng thái nhân viên sẵn có |
| Trang "Danh sách nhân viên" riêng | Nâng cấp trang **Mã nhân viên** (`/manage-code`) thành danh sách nhân viên: thêm cột, thêm import có xem trước, thêm lịch sử import |

### 2.4 Lỗi của Gen Green — sửa, không port

Kiểm trên `vcreator` `develop` @`2041d524`:

| # | Lỗi | Bằng chứng | Ambassador |
|---|---|---|---|
| 1 | Thông báo gửi **hai lần** khi áp dụng import: hàm xác minh đã gửi, bước áp dụng gửi thêm | `pkg/admin/service/user.go:756,896` và `employee_registry_apply.go:228,249,333` | Gửi một lần cho mỗi thay đổi |
| 2 | Cron dọn bản xem trước lọc theo `createdAt`, nhưng `import-changes` chỉ có `timestamp` → không dọn được gì | `staff_removal_cron.go:95`, `model/mg/import_history.go:64-82` | Lọc theo đúng trường thời gian |
| 3 | Hoàn tác bỏ sót `registry_updated` và bản ghi bị kết thúc ngay; nút Hoàn tác trên UI bị tắt cứng | `employee_registry_rollback.go`, `admin/src/pages/employee-registry/imports/components/table.tsx:149` | Hoàn tác đủ mọi loại thay đổi; bật nút |
| 4 | Đổi mã/tên danh mục không cập nhật tên đã lưu trên người dùng và danh sách nhân viên | `workplace_brand.go:103-214`, `workplace_company.go:178` | Đổi mã/tên phòng ban thì cập nhật cả tên đã lưu (FR-002) |
| 5 | Bộ lọc thương hiệu ở trang danh sách nhân viên **ghi cứng** 6 thương hiệu của Vin | `admin/src/pages/employee-registry/components/filter.tsx:8-17` | Bộ lọc phòng ban đọc từ danh mục của đối tác |
| 6 | Cron gỡ nhân viên chạy song song nếu có nhiều pod | PRD V2 Known Limitations #5 | Khoá Redis cho cron (NFR-003) |

### 2.5 Những gì KHÔNG thêm vào

- **Cấp Thương hiệu, Công ty và cờ `hasLayer2`/`hasLayer3`.** Ambassador chỉ một cấp phòng ban.
- **Giá trị `"other"` ở backend.** Code Gen Green không có. Lựa chọn "Khác" là một bản ghi bình thường do Admin tạo.
- **Cờ bật riêng cho phòng ban.** Phòng ban hiện khi đối tác bật mã nhân viên **và** có ít nhất một phòng ban đang hoạt động. Không thêm cờ.

---

## 3. User Personas

| Persona | Mô tả | Nhu cầu chính |
|---|---|---|
| Nhân viên đối tác | Người dùng tham gia với tư cách nhân viên (CBNV) | Khai phòng ban nhanh khi xác nhận nhân viên; biết mình được xác minh chưa |
| Admin đối tác / Ops | Vận hành chương trình của một đối tác | Quản lý danh mục phòng ban; lọc, xuất số liệu theo phòng ban |
| HR đối tác (qua Ops) | Giữ danh sách nhân sự chính thức | Gửi file định kỳ; hệ thống tự xác minh, tự phát hiện điều chuyển và nghỉ việc |
| Super Admin | Quản trị toàn hệ thống | Cấp quyền, hoàn tác khi import sai |

---

## 4. Functional Requirements

### EPIC-001: Danh mục phòng ban

#### FR-001: Dữ liệu danh mục theo đối tác

**Priority:** Must Have

**Description:** Collection `departments`, mỗi bản ghi là một phòng ban của một đối tác: `partner`, `code`, `name`, `parentName` (đơn vị chủ quản, chỉ tham khảo, có thể trống), `order`, `status` (`active`/`inactive`), `createdAt`, `updatedAt`.

**Business Rules:**
- `code` duy nhất trong một đối tác. Hai đối tác dùng trùng mã được.
- `name` duy nhất trong một đối tác (không phân biệt hoa thường, bỏ khoảng trắng thừa), vì import danh sách nhân viên và import danh mục khớp theo tên.
- `parentName` (ví dụ HDBank: "Chi nhánh An Giang" là đơn vị chủ quản của "Phòng giao dịch Châu Phú") chỉ để hiển thị và tìm kiếm. Không phải cấp phòng ban, không dùng để lọc hay thống kê.
- Sắp xếp hiển thị: `order` giảm dần, rồi `name` (như Gen Green).
- Lựa chọn "Khác" là bản ghi bình thường, Admin tự tạo.

**Acceptance Criteria:**
- [ ] Tạo hai phòng ban cùng `code` ở hai đối tác khác nhau: thành công
- [ ] Tạo trùng `code` trong cùng đối tác: báo lỗi

**Dependencies:** —

---

#### FR-002: Admin quản lý danh mục

**Priority:** Must Have

**Description:** Trang **"Phòng ban"** trên admin: một danh sách phòng ban theo đối tác. Câu chữ form chép tab Cơ sở/Bộ phận của Gen Green (`admin/src/pages/department`), bỏ Thương hiệu, Công ty.

**Business Rules:**
- Bộ lọc đối tác ở đầu trang. Admin chỉ thấy đối tác trong phạm vi của mình.
- Danh sách, tìm theo tên/mã/đơn vị chủ quản, lọc trạng thái, thêm, sửa, bật/ẩn (`PATCH /:id/status`). Không xoá cứng.
- Cột: Mã, Tên phòng ban, Đơn vị chủ quản, Thứ tự, Trạng thái (Hoạt động / Ẩn), Ngày tạo, Thao tác.
- Form: Mã (để trống thì hệ thống tự sinh), Tên phòng ban, Đơn vị chủ quản (không bắt buộc), "Thứ tự (order lớn hơn sẽ hiển thị trước)".
- **Import danh mục từ Excel** (nút "Import phòng ban" + "Tải file mẫu", quyền `department.edit`), cho đối tác có nhiều phòng ban (HDBank 442 đơn vị):
  - File `.xlsx` hoặc `.csv`, tối đa 5MB, 5.000 dòng. Cột nhận theo tên tiêu đề: **Tên phòng ban** (bắt buộc; nhận cả tiêu đề "Đơn vị"), **Mã phòng ban** (không bắt buộc), **Đơn vị chủ quản** (không bắt buộc; nhận cả "Chi nhánh / Đơn vị chủ quản"), **Thứ tự** (không bắt buộc), STT (bỏ qua). File danh sách HDBank chị Huyền gửi import thẳng được.
  - Khớp phòng ban đã có của đối tác: có mã thì theo mã, không có mã thì theo tên (không phân biệt hoa thường).
  - Khớp được → cập nhật tên, đơn vị chủ quản, thứ tự (ô trống thì giữ giá trị cũ); không đổi trạng thái. Đổi tên → cập nhật tên đã lưu như sửa tay.
  - Không khớp → tạo mới, trạng thái Hoạt động. Mã trống → hệ thống tự sinh `PB0001`, `PB0002`… theo đối tác: luôn lấy số PB lớn nhất từng dùng (cả mã còn lưu trên bài nộp) + 1, không lấp chỗ trống, để mã đã đổi đi không bị cấp lại cho phòng khác.
  - Phòng ban có trong hệ thống mà không có trong file: **giữ nguyên, không xoá, không ẩn**.
  - Kiểm cả file trước khi ghi: thiếu tên, trùng tên hoặc trùng mã trong file, mã trong file đang thuộc một phòng ban tên khác mà tên trong file lại trùng một phòng ban khác → báo lỗi theo dòng, **không ghi gì** (cả file hoặc không).
  - Xong hiện tổng kết: số tạo mới, cập nhật, không đổi. Ghi audit.
  - Bước ghi không chạy transaction: lỗi DB giữa chừng thì phần đã ghi giữ nguyên, import lại cùng file sẽ chạy tiếp (dòng đã ghi thành "không đổi").
- **Đổi mã hoặc tên** phòng ban: cập nhật các mã/tên đã lưu trên `user-partners` và danh sách nhân viên (sửa lỗi #4 mục 2.4). Không đổi phòng ban đã lưu trên bài (FR-018).
- Ẩn một phòng ban: không gỡ phòng ban của người đang thuộc phòng đó; chỉ không cho chọn mới (admin sửa tay, import).

**Acceptance Criteria:**
- [ ] Đổi tên phòng ban → tab Creator hiện tên mới cho mọi nhân viên thuộc phòng đó
- [ ] Ẩn một phòng ban → không còn trong ô chọn khi admin sửa tay; người đang thuộc phòng vẫn giữ
- [ ] Admin phạm vi đối tác A không xem, không sửa được danh mục đối tác B (API trả 403)
- [ ] Admin sửa trạng thái nhân viên chọn phòng ban đã ẩn → API báo lỗi; nhân viên đang thuộc phòng đã ẩn lưu lại vẫn giữ được
- [ ] Import file 442 đơn vị HDBank (không có mã) vào đối tác chưa có phòng ban → tạo 442 phòng ban, mã `PB0001`→`PB0442`, đơn vị chủ quản đúng theo file
- [ ] Import lại cùng file → 0 tạo mới, 0 cập nhật, 442 không đổi
- [ ] File có hai dòng trùng tên → báo lỗi hai dòng đó, không ghi dòng nào
- [ ] Phòng ban có trong hệ thống mà vắng trong file → vẫn còn, trạng thái không đổi

---

#### FR-003: (Bỏ ở v1.2) API công khai để chọn phòng ban

Người dùng không tự chọn phòng ban (FR-005), nên không có API công khai đọc danh mục. Admin đọc danh mục qua API admin (FR-002).

---

#### FR-004: Trường phòng ban trên `user-partners`

**Priority:** Must Have

**Description:** Thêm `departmentCode`, `departmentName` vào `user-partners`. Lưu kèm tên để lọc, xuất không phải join.

**Business Rules:**
- Chỉ có giá trị khi `statusStaff = employee`. Nhân viên không có phòng ban → "Chưa phân phòng ban".
- Người dùng chuyển khỏi `employee` (admin sửa, cron gỡ): xoá cả hai trường.

**Acceptance Criteria:**
- [ ] Nhân viên có phòng ban theo danh sách → `user-partners` có đủ mã + tên phòng ban
- [ ] Admin đổi trạng thái sang `not_employee` → hai trường bị xoá

**Dependencies:** FR-001

---

#### FR-005: Phòng ban theo mã nhân viên, người dùng không tự chọn

**Priority:** Must Have

**Description:** Phòng ban của nhân viên lấy theo mã nhân viên trong danh sách nhân viên (FR-008), không do người dùng chọn. Popup xác nhận nhân viên (`ModalStaffCode`) ở `frontend/`, `fecredit/`, `creator-app/` giữ nguyên như hiện nay (chỉ nhập mã).

**Business Rules:**
- Xác nhận nhân viên bằng mã có trong danh sách và bản ghi có phòng ban → `user-partners` nhận phòng ban theo danh sách.
- Mã chưa có phòng ban (mã cũ chỉ có mã, hoặc bản ghi thiếu phòng ban) → nhân viên ở trạng thái **"Chưa phân phòng ban"**. Admin bổ sung bằng import (FR-009) hoặc sửa tay (FR-006).
- `POST /users/confirm-is-staff` không nhận mã phòng ban từ người dùng; gửi kèm cũng bỏ qua.
- **Đã là nhân viên thì không tự đổi sang mã khác** (chặn ở API, câu báo: "Bạn đã xác nhận mã nhân viên. Vui lòng liên hệ quản trị viên nếu cần đổi."). Gửi lại đúng mã đang có vẫn được. Muốn đổi mã → admin sửa ở tab Creator (luồng sửa trạng thái nhân viên sẵn có). Cùng nguyên tắc với luật "đã là nhân viên thì không tự gỡ được" đang có.
- Không có API cho người dùng tự sửa phòng ban.
- **Web riêng `hdbank/`** (Định chốt 24/12, HDBank giữ web riêng): thêm luồng mã nhân viên y như `fecredit/` (popup xác nhận chỉ nhập mã, đã là nhân viên thì không tự đổi mã/gỡ nhãn) và mục "Thông tin công tác" chỉ xem ở trang tài khoản (FR-006). Đối tác chưa bật mã nhân viên → web giữ như hiện nay.
- Cùng đợt, nâng `hdbank/` từ Umi 3.5 + React 16 + Node 14 lên **Umi 4 + React 18** (như `admin/`, `creator-app/` đợt bảo mật), ghim bản vá CVE. Giao diện HDBank phải giữ như cũ; QC lại toàn bộ trang HDBank sau khi nâng.

**Acceptance Criteria:**
- [ ] Nhập mã có phòng ban trong danh sách → tab Creator hiện đúng phòng ban đó
- [ ] Nhập mã không có phòng ban → tab Creator hiện "Chưa phân phòng ban"
- [ ] Đã là nhân viên, gọi API với mã khác → bị từ chối, `user-partners` không đổi
- [ ] Gửi kèm mã phòng ban trong body → bị bỏ qua
- [ ] Đối tác chưa có danh mục: popup và API chạy như trước

**Dependencies:** FR-004, FR-008

---

#### FR-006: Xem phòng ban ở trang tài khoản, admin sửa tay

**Priority:** Should Have

**Description:**
- Trang tài khoản (`fecredit/`, `creator-app/`; `frontend/` không có mục nhân viên ở trang tài khoản) hiện mục **"Thông tin công tác"** chỉ để xem: Phòng ban (tên phòng, hoặc "Chưa phân phòng ban"), Mã nhân viên. Không có nút sửa. Đối tác chưa có phòng ban đang hoạt động → mục này giữ như cũ.
- Admin sửa tay phòng ban của một nhân viên ở tab Creator: hộp "Sửa trạng thái nhân viên" sẵn có (`PUT /user-partners/:id/staff-status`, quyền `user_partner.edit_staff_status`) thêm một ô chọn Phòng ban từ danh mục đối tác, hiện khi trạng thái là `employee`; để trống = Chưa phân phòng ban.

**Business Rules:**
- Admin sửa tay ghi lịch sử chuyển phòng (FR-018) với người đổi là tài khoản admin.
- Lần import sau khớp mã thì phòng ban theo danh sách (danh sách HR là nguồn sự thật).
- Đang trong thời gian chờ gỡ (FR-012): sửa phòng ban không huỷ lịch gỡ.

**Acceptance Criteria:**
- [ ] Trang tài khoản hiện đúng phòng ban, không có nút sửa
- [ ] Admin đổi phòng ban ở tab Creator → cột "Phòng ban" đổi, lịch sử có một dòng ghi tên admin
- [ ] Admin chọn phòng ban của đối tác khác → API báo lỗi, không ghi gì

**Dependencies:** FR-004, FR-017, FR-018

---

#### FR-007: Phòng ban với các chiến dịch, thống kê hiện có

**Priority:** Must Have

**Description:** Phòng ban chỉ là thông tin phân nhóm. Không đổi luật ai được nộp bài: chiến dịch dành cho nhân viên (`ApplyForStaff`) vẫn xét `statusStaff` như cũ.

**Acceptance Criteria:**
- [ ] Nhân viên chưa phân phòng ban (đối tác tạo danh mục sau) vẫn nộp bài chiến dịch nhân viên được

**Dependencies:** —

---

### EPIC-003: Danh sách nhân viên và import

#### FR-008: Mở rộng `manage-codes` thành danh sách nhân viên

**Priority:** Must Have

**Description:** Mỗi bản ghi `manage-codes` có thêm thông tin nhân sự (như `employee-registries` của Gen Green, `employee_registry.go:10-33`):

| Trường | Ý nghĩa |
|---|---|
| `fullName` | Họ tên theo HR |
| `phone` | SĐT, chuẩn hoá `0xxxxxxxxx` |
| `departmentCode`, `departmentName` | Phòng ban theo cột "Phòng ban" trong file |
| `employmentStatus` | `active` (Đang làm việc) / `terminated` (Đã nghỉ việc). Rỗng = mã cũ chỉ có mã, coi như `active` |
| `userPartner` | Tài khoản đã khớp |
| `importId`, `lastSeenImportId`, `importedAt` | Đợt import tạo / thấy lần cuối |

**Business Rules:**
- Mã cũ (chỉ có mã, nhập tay hoặc import 1 cột) vẫn chạy y như hiện nay.
- `requireStaffCodeValidation` bật: mã phải có và `employmentStatus` khác `terminated`.
- **Luật khớp khi người dùng xác nhận nhân viên:** khớp **theo mã trong phạm vi đối tác**, chỉ xét bản ghi `active`. SĐT trong danh sách chỉ để tham khảo: không từ chối, không gỡ nhân viên vì thiếu hoặc lệch SĐT (khác Gen Green: bên đó bắt xác thực SĐT bằng OTP; Ambassador không thu SĐT ở popup mã nhân viên và đăng ký bằng email công ty).

| Danh sách nhân viên | Kết quả |
|---|---|
| Có mã | `employee`, gắn `userPartner`, phòng ban theo danh sách (thiếu thì "Chưa phân phòng ban"), gửi thông báo "Xác minh nhân viên thành công" |
| Có mã nhưng bản ghi đã gắn tài khoản khác trong đối tác | Theo luật mã đã dùng hiện có (từ chối) |
| Không có mã | Theo luật hiện có: `requireStaffCodeValidation` bật → từ chối; tắt → `employee`, "Chưa phân phòng ban" |

**Acceptance Criteria:**
- [ ] Các dòng của bảng ra đúng kết quả
- [ ] Người dùng chưa có SĐT nhập mã có trong danh sách (bản ghi có SĐT) → thành `employee`
- [ ] Mã có trong danh sách nhưng `terminated` + `requireStaffCodeValidation` bật → từ chối
- [ ] Mã cũ không có họ tên/SĐT → xác nhận như trước

**Dependencies:** FR-001

---

#### FR-009: Import danh sách nhân viên

**Priority:** Must Have

**Description:** Trên trang Mã nhân viên, nút **"Import danh sách nhân viên"** mở modal (chép `upload-modal.tsx` Gen Green): tiêu đề "Import danh sách nhân viên", link "Tải file mẫu", công tắc "Rà soát nhân viên nghỉ việc", khối "Phạm vi rà soát (nâng cao)".

**Business Rules:**
- Theo một đối tác (chọn ở bộ lọc trang).
- Chỉ `.xlsx`, tối đa 10MB.
- Cột tính từ cột "STT": STT, Họ tên, SĐT, Phòng ban (tên hoặc mã phòng ban), Mã NV. Tự nhận dòng tiêu đề (có "STT" hoặc "Họ tên"), bỏ tối đa 5 dòng ghi chú phía trên và dòng ví dụ "VD" (chép parser `employee_registry_parser.go:86-154`).
- Kiểm từng ô, gom hết lỗi (không dừng ở lỗi đầu). Mã lỗi: `INVALID_STT`, `INVALID_PHONE`, `EMPTY_FULL_NAME`, `EMPTY_DEPARTMENT`, `INVALID_DEPARTMENT`, `EMPTY_EMPLOYEE_CODE`, `INVALID_EMPLOYEE_CODE`, `DUPLICATE_EMPLOYEE_CODE`; cảnh báo `WARNING_NAME_CASE`.
- Phòng ban phải trùng tên hoặc mã một phòng ban **của đối tác đó** (không phân biệt hoa thường), sửa về đúng tên trong danh mục.
- Mã NV chuẩn hoá bằng `NormalizeStaffCode` sẵn có.
- Trên 1000 dòng thì xử lý nền, app hỏi trạng thái mỗi 3 giây, có thanh tiến độ.
- Đang có một đợt `preview` hoặc `processing` **của cùng đối tác** → từ chối (409): "Đã có 1 đợt import chưa hoàn tất. Vui lòng Apply hoặc Hủy đợt đó trước khi tạo đợt mới." Hai đối tác import song song được.
- File lưu MinIO bucket riêng tư, tên ngẫu nhiên.

**Acceptance Criteria:**
- [ ] File mẫu tải về mở được, upload lại không lỗi
- [ ] File có 4 dòng lỗi định dạng → vẫn sang trang xem trước, 4 dòng ở nhóm "Lỗi định dạng"
- [ ] Phòng ban thuộc danh mục đối tác khác → `INVALID_DEPARTMENT`
- [ ] Upload lần hai khi đợt trước chưa xong (cùng đối tác) → 409 với câu trên

**Dependencies:** FR-001, FR-008, FR-016

---

#### FR-010: Xem trước 9 loại thay đổi

**Priority:** Must Have

**Description:** Sau upload, trang **xem trước** liệt kê từng dòng với hành động hệ thống sẽ làm. Chép trang preview Gen Green: ô đếm theo loại, lọc theo loại + phòng ban + tìm kiếm, bảng 50 dòng/trang, nút **Hủy** và **Apply (N thay đổi)** ở đầu trang.

**Business Rules — luật khớp** (dựa `registry_match.go:290-430`, giới hạn trong một đối tác, **khớp theo mã**, bỏ điều kiện SĐT). Tra danh sách nhân viên theo mã (cả `active` lẫn `terminated`); tra tài khoản theo mã (`user-partners.staffCode`) trong đối tác. SĐT, họ tên trong file chỉ để lưu và tham khảo:

| Danh sách | Tài khoản giữ mã | Điều kiện | Hành động | Nhãn |
|---|---|---|---|---|
| không | không | — | `new_record` | Thêm mới |
| không | có | — | `auto_verified` (tạo bản ghi, gắn tài khoản) | Tự động duyệt |
| có | không | SĐT, họ tên, phòng ban đổi, hoặc đang `terminated` | `registry_updated` | Cập nhật hồ sơ |
| có | không | không đổi | `unchanged` | Không đổi |
| có | có, đúng tài khoản đã gắn (hoặc chưa gắn ai) | phòng ban đổi | `workplace_updated` | Điều chuyển |
| có | có, đúng tài khoản | chưa là `employee` | `auto_verified` | Tự động duyệt |
| có | có, đúng tài khoản | còn lại | `unchanged` | Không đổi |
| có | có, nhưng bản ghi đã gắn tài khoản **khác** | — | `cancelled_mismatch` | Xung đột |

Thêm: `missing_from_file` (Nghi ngờ nghỉ, chỉ khi bật rà soát), `invalid` (Lỗi định dạng), `no_match` (Không khớp; giữ ô đếm cho khớp Gen Green, nhưng khớp theo mã nên luôn bằng 0).

- Thứ tự mặc định theo mức ảnh hưởng: Xung đột → Điều chuyển → Cập nhật hồ sơ → Nghi ngờ nghỉ → Tự động duyệt → Thêm mới → Không khớp → Không đổi → Lỗi định dạng.
- **Rà soát nghỉ việc**: bản ghi `active` của đối tác trong phạm vi rà soát mà vắng trong file. Phạm vi là các phòng ban Admin chọn; để trống thì lấy các phòng ban có mặt trong file. Không dòng nào có phòng ban hợp lệ (phạm vi rỗng) → không đánh dấu ai nghỉ việc (V3 FR-V3-019). Phạm vi đã chốt lưu vào đợt import để bước áp dụng dùng lại.
- Trang xem trước hiện dòng **"Phạm vi rà soát nghỉ việc: {tên các cấp}"** khi bật rà soát, để admin biết phạm vi cuối cùng.
- Có "Nghi ngờ nghỉ" → hiện checkbox **"Xác nhận lên lịch nghỉ việc {n} nhân viên"**. Không tick thì bỏ qua nhóm này khi áp dụng.
- Đợt đã áp dụng / huỷ / hoàn tác: trang vẫn xem được (chế độ chỉ đọc), ẩn Apply, hiện nhãn trạng thái.

**Acceptance Criteria:**
- [ ] Bộ hai file mẫu của Gen Green (đổi đơn vị sang phòng ban của đối tác test) ra đúng số đếm từng loại như `README.md` Gen Green
- [ ] Tài khoản của đối tác khác trùng SĐT → không ảnh hưởng kết quả
- [ ] Rà soát tắt → không có dòng "Nghi ngờ nghỉ"
- [ ] Bật rà soát, không chọn phạm vi, file chỉ có nhân viên phòng A → nhân viên phòng B không bị đánh dấu "Nghi ngờ nghỉ"
- [ ] Bật rà soát, mọi dòng lỗi phòng ban → 0 dòng "Nghi ngờ nghỉ", trang hiện phạm vi rỗng

**Dependencies:** FR-009

---

#### FR-011: Áp dụng, huỷ, hoàn tác

**Priority:** Must Have

**Description:** Ba thao tác trên một đợt import.

**Business Rules — Áp dụng** (`POST .../imports/:id/apply` `{confirmTerminate}`):
- Chuyển trạng thái nguyên tử `preview` → `processing` (bấm hai lần → 409).
- Từng loại:

| Hành động | Ghi gì |
|---|---|
| `auto_verified` | `statusStaff = employee`, `staffCode`, phòng ban theo danh sách, gắn `userPartner`; bản ghi danh sách `active` |
| `cancelled_mismatch` | Không tự gỡ ai. Chỉ đánh dấu để Ops kiểm tay (hai tài khoản cùng một mã); lưu audit |
| `workplace_updated` | Ghi phòng ban mới theo file, ghi lịch sử chuyển phòng (FR-018, nguồn = đợt import) |
| `registry_updated` | Cập nhật SĐT/họ tên/phòng ban, đưa bản ghi về `active`. Không đụng tài khoản |
| `missing_from_file` | Chỉ khi `confirmTerminate`. Bản ghi chưa khớp tài khoản → `terminated` ngay. Đã khớp → hẹn gỡ (FR-012) |
| `new_record` | Thêm bản ghi danh sách |
| `unchanged`, `no_match`, `invalid` | Không làm gì |

- Lỗi ở một dòng không chặn dòng khác. Kết thúc: `completed` hoặc `completed_with_errors`.
- Mỗi thay đổi ghi `import-changes` (giá trị cũ, giá trị mới) và audit.
- Mỗi người nhận **một** thông báo cho mỗi thay đổi (sửa lỗi #1).

**Business Rules — Huỷ** (`.../cancel`): chỉ khi `preview` → `cancelled`, giữ bản ghi để tra cứu.

**Business Rules — Hoàn tác** (`.../rollback`): chỉ khi `completed` / `completed_with_errors`. Đảo **mọi** loại thay đổi theo giá trị cũ đã lưu, gồm `registry_updated` và bản ghi bị `terminated` ngay (sửa lỗi #3). Hộp xác nhận cảnh báo: thay đổi người dùng tự làm sau thời điểm áp dụng có thể bị ghi đè.

**Acceptance Criteria:**
- [ ] Áp dụng đợt có 2 "Tự động duyệt" → 2 tài khoản thành `employee`, mỗi người đúng 1 thông báo
- [ ] Áp dụng không tick xác nhận nghỉ việc → nhóm "Nghi ngờ nghỉ" không đổi gì
- [ ] Hoàn tác → mọi tài khoản và bản ghi về đúng trạng thái trước áp dụng, kể cả "Cập nhật hồ sơ"
- [ ] Bấm Apply hai lần liên tiếp → lần hai nhận 409, dữ liệu chỉ đổi một lần

**Dependencies:** FR-010, FR-013

---

#### FR-012: Thời gian chờ 7 ngày và gỡ tư cách nhân viên

**Priority:** Must Have

**Description:** Nhân viên bị xác nhận nghỉ việc không mất tư cách ngay mà sau 7 ngày.

**Business Rules:**
- `user-partners` thêm `staffRemovalScheduledAt`. Trong thời gian chờ vẫn là `employee` (vẫn nộp bài chiến dịch nhân viên được). Admin thấy nhãn "Đang xử lý nghỉ việc".
- Cron hằng ngày 08:00 (`STAFF_REMOVAL_CRON`, mặc định `0 0 8 * * *`); thời gian chờ `STAFF_REMOVAL_GRACE_PERIOD`, mặc định `168h`. Hai biến chép nguyên tên của Gen Green.
- Tới hạn: `statusStaff = not_verify`, xoá `staffCode`, phòng ban, lịch gỡ; bản ghi danh sách → `terminated`, bỏ `userPartner`.
- Chọn `not_verify` (không phải `not_employee`) để người này khai lại được nếu được tuyển lại. Mã cũ đã `terminated` nên không dùng lại được khi đối tác bật kiểm mã.
- Import sau có lại người này (`workplace_updated`/`auto_verified`) → huỷ lịch gỡ.

**Acceptance Criteria:**
- [ ] Đặt `STAFF_REMOVAL_GRACE_PERIOD=2m` trên dev → sau 2 phút + lượt cron tài khoản về `not_verify`, bản ghi `terminated`
- [ ] Trong thời gian chờ, tài khoản vẫn nộp được bài chiến dịch nhân viên
- [ ] Import lại có tên người đó trước hạn → lịch gỡ bị huỷ

**Dependencies:** FR-011

---

#### FR-013: Thông báo cho người dùng

**Priority:** Should Have

**Description:** Chép bốn loại thông báo của Gen Green (`notification.properties:25-42`), sửa chữ "tập đoàn" thành tên đối tác. Bỏ loại "Xác minh thất bại": khớp theo mã nên không còn trường hợp nào gỡ nhân viên vì lệch thông tin (FR-010, FR-011).

| Loại | Tiêu đề | Nội dung |
|---|---|---|
| Xác minh thành công | Xác minh nhân viên thành công | Thông tin bạn cung cấp đã được xác minh thành công. |
| Đổi nơi làm việc | Cập nhật nơi làm việc | Nơi làm việc của bạn đã được cập nhật theo dữ liệu mới |
| Hẹn gỡ | Mã nhân viên của bạn không còn hợp lệ | Bạn không còn trong danh sách nhân viên của %s, tài khoản của bạn sẽ hoạt động như người tham gia thông thường sau %d ngày. (số ngày lấy từ `STAFF_REMOVAL_GRACE_PERIOD`, mặc định 7) |
| Đã gỡ | Mã nhân viên của bạn không còn hợp lệ | Bạn không còn trong danh sách nhân viên của %s, tài khoản của bạn đã chuyển sang hoạt động như người tham gia thông thường. |

**Business Rules:** Câu đặt trong `notification.properties` vi/en; gửi qua `Notification().Push` sẵn có.

**Acceptance Criteria:**
- [ ] Mỗi loại hiện đúng câu, đúng ngôn ngữ người dùng

**Dependencies:** FR-011, FR-012

---

#### FR-014: Trang Mã nhân viên thành danh sách nhân viên + lịch sử import

**Priority:** Must Have

**Description:** Trang `/manage-code`:
- Thêm cột (chép bảng Gen Green): Mã NV, Họ tên, Số điện thoại, Phòng ban, Trạng thái (Đang làm việc / Đã nghỉ việc), Tài khoản (Đã khớp / Chưa khớp), Ngày import.
- Bộ lọc: phòng ban **đọc từ danh mục đối tác** (sửa lỗi #5), trạng thái, đã khớp/chưa khớp, tìm theo mã/tên/SĐT.
- Nút "Import danh sách nhân viên" (FR-009) và "Lịch sử import".
- Trang **Lịch sử import**: danh sách đợt (thời gian, người upload, tên file, số đếm, trạng thái), lọc trạng thái + khoảng ngày, bấm vào xem trang xem trước, nút Hoàn tác.
- Import 1 cột mã và thêm tay mã như hiện nay vẫn giữ.

**Acceptance Criteria:**
- [ ] Mã cũ hiện trống ở Họ tên/SĐT/Phòng ban, Trạng thái "Đang làm việc"
- [ ] Lọc theo phòng ban chỉ ra nhân viên thuộc phòng ban đó

**Dependencies:** FR-008, FR-009, FR-011

---

### EPIC-004: Lọc, cột, xuất theo phòng ban

#### FR-015: Lọc và cột ở tab Creator, Nội dung, Thống kê nhân viên

**Priority:** Must Have

**Description:** Bộ lọc dùng chung: "Phân loại" (Cán bộ/Nhân viên / Không phải là nhân viên) + một ô "Phòng ban" (có lựa chọn "Chưa phân phòng ban"). Chọn "Không phải là nhân viên" thì ẩn ô phòng ban.

| Màn | Lọc | Cột |
|---|---|---|
| Tab Creator (`/user-partner`) | Phân loại + Phòng ban (cạnh lọc Trạng thái nhân viên sẵn có) | "Phòng ban" |
| Tab Nội dung (`/content`) | Phân loại + Phòng ban | "Phân loại", "Phòng ban" |
| Thống kê nhân viên | Phòng ban | "Phòng ban" |

**Business Rules:**
- Ô Phòng ban chỉ hiện khi đã chọn một đối tác (danh mục theo đối tác).
- Cột "Phòng ban": tên phòng ban; nhân viên chưa có phòng → "Chưa phân phòng ban"; không phải nhân viên → "—".
- "Phân loại" 3 giá trị như V3 (FR-V3-002): `employee` → "Cán bộ/Nhân viên", `not_employee` → "Không phải là nhân viên", `not_verify` hoặc chưa có → "Chưa khai báo" (chữ sẵn có của Ambassador cho trạng thái này, thay "Chưa phân loại" của Gen Green).
- Lọc Phân loại: "Cán bộ/Nhân viên" = `employee`; "Không phải là nhân viên" = `not_employee` (không gồm người chưa khai báo, như V3 FR-V3-006). Tab Creator đã có cột trạng thái nhân viên riêng nên không gộp phân loại vào cột "Phòng ban" như V3 FR-V3-007.
- **Tab Nội dung lọc và hiện theo phòng ban lúc nộp** lưu trên bài (FR-018), không theo phòng hiện tại. Bài nộp trước khi có tính năng → "Chưa phân phòng ban".
- Tab Creator theo phòng ban hiện tại.
- Nhân viên chưa có phòng ban hiện "Chưa phân phòng ban"; bộ lọc có thêm lựa chọn này.
- Thống kê nhân viên lọc theo phòng ban **hiện tại** của nhân viên, cùng nguyên tắc phân loại theo trạng thái hiện tại của màn này (`staff_statistic.go:50`).

**Acceptance Criteria:**
- [ ] Tab Nội dung lọc phòng ban X → chỉ còn bài nộp lúc người đăng thuộc X
- [ ] Thống kê nhân viên lọc phòng ban Y → bộ đếm và bảng chỉ tính nhân viên thuộc Y
- [ ] Chưa chọn đối tác → không hiện ô phòng ban

**Dependencies:** FR-004

---

#### FR-016: Xuất dữ liệu

**Priority:** Must Have

**Description:** Thêm cột vào file xuất (như Gen Green `export_content.go:63-64`, `export_user_partner.go:43-44`):
- Creator: "Phòng ban" (cạnh cột Nhân viên, Mã nhân viên sẵn có).
- Nội dung: "Phân loại" (CBNV / Không phải CBNV / Chưa khai báo), "Phòng ban" (lúc nộp).
- File xuất tôn trọng bộ lọc phòng ban đang chọn.

**Acceptance Criteria:**
- [ ] Xuất Nội dung khi đang lọc phòng ban X → file chỉ có bài của X, cột "Phòng ban" đúng

**Dependencies:** FR-015

---

#### FR-018: Lưu phòng ban lên bài lúc nộp + lịch sử chuyển phòng

**Priority:** Must Have

**Description:** Dữ liệu phòng ban theo thời gian phải có từ đầu, vì sau này không dựng lại được (tính thưởng theo phòng ban làm sau).

**Business Rules:**
- Lúc nộp bài (bài sự kiện và bài nhiệm vụ, mọi đường nộp), ghi lên bài (`staffSnapshot`): `statusStaff` và mã + tên phòng ban của người đăng **trong đối tác của bài** tại thời điểm nộp. Không đổi khi người đăng chuyển phòng sau đó.
- Bài cũ (trước khi lên tính năng) không có dữ liệu này → coi như "Chưa phân phòng ban"; không backfill theo phòng hiện tại.
- Collection mới `department-histories`: mỗi lần phòng ban của một `user-partners` đổi (xác nhận nhân viên, import, admin sửa tay, gỡ nhân viên) ghi một dòng: người dùng, đối tác, phòng trước, phòng sau, thời điểm, nguồn (`confirm` / `import` + importId / `admin` + staffId / `removal` / `rollback`).
- Hoàn tác import cũng ghi lịch sử (đổi ngược lại).

**Acceptance Criteria:**
- [ ] Nhân viên ở phòng X nộp bài, sau đó được chuyển sang Y → bài cũ vẫn lọc ra ở X, bài mới ở Y
- [ ] Mỗi lần đổi phòng có đúng một dòng lịch sử với nguồn đúng

**Dependencies:** FR-004

---

#### FR-019: Bảng thống kê theo phòng ban

**Priority:** Should Have

**Description:** Tab Nhân viên của màn Thống kê thêm bảng theo phòng ban: Phòng ban, Số nhân viên hiện tại, Số người có bài, Số bài, Lượt xem, Tiền thưởng. Có dòng "Chưa phân phòng ban" và "Không phải nhân viên" để tổng khớp với toàn đối tác.

**Business Rules:**
- Số nhân viên hiện tại theo phòng ban hiện tại (`user-partners`); số người có bài, số bài, lượt xem, tiền thưởng theo phòng ban lúc nộp của bài (FR-018).
- Mỗi phòng ban một dòng (gom thẳng theo phòng ban, không phân cấp).
- Cùng khoảng thời gian, chiến dịch với bộ lọc màn Thống kê hiện có; xuất được file.

**Acceptance Criteria:**
- [ ] Tổng các dòng bằng số liệu toàn đối tác cùng bộ lọc
- [ ] Nhân viên chuyển phòng: bài cũ tính ở phòng cũ

**Dependencies:** FR-015, FR-018

---

### EPIC-005: Phân quyền

#### FR-017: Quyền RBAC mới

**Priority:** Must Have

**Description:** Thay `IsRoot` của Gen Green bằng quyền RBAC, theo phạm vi đối tác của tài khoản admin:

| Quyền | Cho phép |
|---|---|
| `department.view` | Xem trang Phòng ban |
| `department.edit` | Thêm, sửa, ẩn phòng ban |
| `code.import` (có sẵn) | Upload file danh sách nhân viên, huỷ đợt import |
| `code.view` (có sẵn) | Xem trạng thái, trang xem trước, lịch sử import |
| `employee_registry.apply` | Áp dụng đợt import (đổi trạng thái nhân viên hàng loạt) |
| `employee_registry.rollback` | Hoàn tác đợt import |

**Business Rules:**
- Khai hằng số trong `constants/permission.go`, gắn route ở `registry_routes.go`, thêm vào `SeedRoles` và một bước `rbac-v9` trong `rbacMigrations` (develop đã dùng `rbac-v8` cho Theo dõi crawl) (test ép hai chỗ khớp).
- `rbac-admin-full` dùng danh sách cố định → thêm 4 quyền mới vào danh sách đó.
- Lọc và cột phòng ban dùng quyền xem sẵn có của từng màn.

**Acceptance Criteria:**
- [ ] Tài khoản có `code.import` nhưng không có `employee_registry.apply` → upload và xem trước được, nút Apply bị ẩn, API trả 403
- [ ] Sau deploy chạy migration RBAC → vai trò admin đầy đủ có 4 quyền mới

**Dependencies:** —

---

## 5. Non-Functional Requirements

### NFR-001: Tương thích ngược
**Priority:** Must Have
**AC:**
- [ ] Đối tác chưa bật mã nhân viên, hoặc chưa tạo danh mục: mọi màn và API chạy y như trước
- [ ] Mã cũ trong `manage-codes` (chỉ có mã) vẫn xác nhận được
**Rationale:** 13+ đối tác đang chạy production.

### NFR-002: Hiệu năng
**Priority:** Should Have
**AC:**
- [ ] Khớp 1000 dòng ≤ 1 giây (2 truy vấn hàng loạt + so trong bộ nhớ, như Gen Green ~200ms)
- [ ] File 10.000 dòng xử lý nền xong ≤ 5 phút
- [ ] Trang xem trước ≤ 300ms/trang
**Rationale:** Theo số đo Gen Green NFR-001.

### NFR-003: Tin cậy
**Priority:** Must Have
**AC:**
- [ ] Áp dụng chuyển trạng thái nguyên tử, không áp dụng hai lần
- [ ] Xử lý nền có khoá Redis theo `importId`, lỗi bất ngờ → đợt sang `failed`
- [ ] Cron gỡ nhân viên có khoá Redis, nhiều pod không xử lý trùng (sửa lỗi #6)
**Rationale:** Thay đổi trạng thái nhân viên hàng loạt, sai là ảnh hưởng quyền nộp bài và tiền thưởng.

### NFR-004: Bảo mật
**Priority:** Must Have
**AC:**
- [ ] Mọi API admin kiểm quyền RBAC và phạm vi đối tác (chống IDOR: `importId`, `id` phòng ban của đối tác khác → 403/404)
- [ ] Upload: chỉ `.xlsx`, ≤10MB, tên file lưu ngẫu nhiên
- [ ] Tìm kiếm escape regex
- [ ] Thông báo lỗi cho client chung chung, chi tiết ghi log máy chủ
**Rationale:** File chứa họ tên + SĐT nhân viên (dữ liệu cá nhân).

### NFR-005: Toàn vẹn dữ liệu
**Priority:** Must Have
**AC:**
- [ ] SĐT chuẩn hoá `0xxxxxxxxx` khi lưu (chỉ tham khảo, không dùng để khớp)
- [ ] Mỗi thay đổi có `import-changes` + audit, truy được ai làm, lúc nào
**Rationale:** Như Gen Green NFR-004, NFR-005.

### NFR-006: Ngôn ngữ
**Priority:** Must Have
**AC:**
- [ ] Câu hiển thị cho người dùng (popup, trang tài khoản, thông báo) có bản vi và en theo hệ i18n hiện có
**Rationale:** Ambassador đã đa ngôn ngữ từ bản 18/12.

---

## 6. Key User Flows

**Luồng 1 — Ops dựng danh mục:** chọn đối tác → trang Phòng ban → thêm các phòng ban (gồm "Khác" nếu cần). Đối tác có ít nhất một phòng ban đang hoạt động thì phòng ban mới hiện trên app và admin.

**Luồng 2 — Nhân viên tự khai:** đăng nhập → popup xác nhận nhân viên → nhập mã → hệ thống khớp danh sách theo mã (FR-008) → thành nhân viên, phòng ban theo danh sách (hoặc "Chưa phân phòng ban"), hoặc báo lỗi.

**Luồng 3 — Import định kỳ:** HR gửi file → Ops chọn đối tác → Import danh sách nhân viên (bật rà soát nếu là danh sách đầy đủ) → xem trước → tick xác nhận nghỉ việc nếu đồng ý → Apply → người dùng nhận thông báo → 7 ngày sau cron gỡ người nghỉ.

**Luồng 4 — Sửa sai:** đợt import sai → Lịch sử import → Hoàn tác.

**Luồng 5 — Báo cáo:** tab Nội dung / Creator / Thống kê nhân viên → chọn đối tác + phòng ban → xem hoặc xuất file.

---

## 7. Epics & Traceability

| Epic | FR | Nguồn Gen Green | Ưu tiên |
|---|---|---|---|
| EPIC-001 Danh mục | FR-001, 002, 003 | V1 FR-010→014, FR-031 | Must |
| EPIC-002 Gắn phòng ban | FR-004, 005, 006, 007, 018 | V1 FR-009, 015, 018a/b | Must / Should |
| EPIC-003 Danh sách nhân viên | FR-008→014 | V2 FR-001→018, V3 FR-018/019 | Must |
| EPIC-004 Lọc, cột, xuất | FR-015, 016 | V1 FR-019→024, 030; V3 FR-001→007 | Must |
| EPIC-005 Phân quyền | FR-017 | V2 NFR-003 (IsRoot) | Must |

---

## 8. Cách làm mặc định (đã chọn, ai muốn khác báo khi review)

| # | Điểm | Đã chọn | Lý do |
|---|---|---|---|
| D1 | Lưu phòng ban ở đâu | `user-partners`, không lưu `users` | Đa đối tác (2.2) |
| D2 | Danh sách nhân viên | Mở rộng `manage-codes`, không tạo `employee-registries` | Một nguồn "mã hợp lệ" (2.3) |
| D3 | Hàng chờ xác minh tay (`pending`) | Không thêm | Ambassador xác nhận ngay theo luật mã hiện có; admin sửa tay bằng chức năng sẵn có |
| D4 | Popup hồ sơ (SĐT + OTP, email) | Không port | Ambassador có luồng riêng; SĐT không dùng để khớp (D13) |
| D5 | Bật tính năng | Không thêm cờ; hiện khi đối tác bật mã nhân viên và có danh mục | Không thêm cấu hình thừa |
| D6 | Trạng thái sau khi bị gỡ / bị từ chối do lệch | `not_verify` | Cho khai lại nếu được tuyển lại |
| D7 | Sửa phòng ban trong thời gian chờ gỡ | Không huỷ lịch gỡ | Lịch gỡ do HR quyết |
| D8 | Phân quyền | 4 quyền RBAC mới + dùng lại `code.import` | Ambassador dùng RBAC, không dùng root |
| D9 | Cột Hashtag cá nhân, ẩn Ngày tạo, Tổng view, chọn cột khi xuất (V3 Gen Green) | Không làm trong PRD này | Không thuộc phòng ban; là nâng cấp dashboard riêng |
| D10 | Phòng ban lấy theo đâu | Chỉ theo mã nhân viên trong danh sách; người dùng không tự chọn (khác Gen Green V1) | Danh sách HR là nguồn sự thật (review chị Huyền 23/12) |
| D11 | Người dùng tự sửa phòng ban / tự đổi mã khi đã là nhân viên | Không cho; admin sửa tay ở tab Creator | Tránh đổi phòng, đổi mã tuỳ ý (review chị Huyền 23/12) |
| D13 | Khớp danh sách | Theo mã trong đối tác, SĐT chỉ tham khảo | Nhiều nhân viên không có SĐT đã xác thực |
| D14 | Số liệu bài theo phòng nào | Phòng lúc nộp (lưu trên bài); tab Creator theo phòng hiện tại | Báo cáo kỳ trước không bị đổi khi chuyển phòng |
| D12 | Câu thông báo gỡ nhân viên | Đổi "CBNV của tập đoàn" thành tên đối tác | Ambassador nhiều đối tác, chữ "tập đoàn" chỉ đúng với Vin |

---

## 9. Dependencies

**Internal:**
- Luồng mã nhân viên (PRD Mã nhân viên v5.1) đã trên release.
- Hệ i18n của `frontend/`, `fecredit/`, `creator-app/`.
- MinIO bucket riêng tư, Redis (khoá), cron admin.

**External:**
- HR đối tác cung cấp file theo mẫu và danh mục phòng ban ban đầu.

---

## 10. Assumptions

- Mỗi người chỉ thuộc một phòng ban trong một đối tác (không kiêm nhiệm).
- HR gửi file 1–2 lần/tháng; số thông báo mỗi đợt chấp nhận được.
- Cột phòng ban trong file trùng tên hoặc mã phòng ban trong danh mục; Ops sửa danh mục trước khi import.

---

## 11. Out of Scope

| Hạng mục | Rủi ro tồn dư | Điều kiện kích hoạt |
|---|---|---|
| Kiêm nhiệm nhiều phòng ban | Người kiêm nhiệm chỉ thống kê ở một nơi | Đối tác yêu cầu báo cáo kiêm nhiệm |
| HR tự upload, đồng bộ API từ hệ thống nhân sự | Ops vẫn phải nhận file thủ công | Đối tác có HRIS và yêu cầu |
| Xuất file kết quả xem trước | Ops không gửi lại HR bản đối chiếu | HR yêu cầu |
| Tính thưởng theo phòng ban | — | Làm sau, dữ liệu đã có từ FR-018 |
| Các mục V3 không thuộc phòng ban (D9) | — | PRD nâng cấp dashboard |

---

## 12. Open Questions

Cần Business / ADV trả lời (theo review chị Huyền 23/12):

| # | Cần hỏi | Ai trả lời | Ảnh hưởng |
|---|---|---|---|
| OQ-1 | ~~Danh sách mã và tên phòng ban của HDBank~~ Đã có 442 đơn vị (`danh-sach-don-vi-hdbank-2026-12-23.csv`), chưa có mã → hệ thống tự sinh. Còn hỏi: "Ban Điều hành", "Khác" thuộc đơn vị chủ quản nào | HDBank | Dựng danh mục (FR-001, FR-002) |
| OQ-2 | File nhân sự mẫu có những cột nào, có mã phòng không, mã nhân viên có bị cấp lại cho người khác không | HDBank | Import (FR-009, FR-010) |
| OQ-3 | Nhân viên đăng nhập bằng email công ty hay mạng xã hội, có bắt buộc nhập mã không | HDBank | Người không có mã sẽ không có phòng |
| OQ-4 | Bao lâu gửi cập nhật một lần, gửi toàn bộ hay chỉ phần thay đổi | HDBank | Rà soát nghỉ việc |
| OQ-5 | ~~HDBank dùng web chung hay giữ web riêng~~ Định chốt 24/12: giữ web riêng `hdbank/`, thêm luồng mã nhân viên + phòng ban và nâng lên Umi 4 (FR-005) | — | — |
| OQ-6 | Đồng ý để bài cũ ở lại phòng cũ khi nhân viên chuyển phòng | AT | FR-018 |
| OQ-7 | Ngày golive và phần nào phải có trong ngày đó | AT | Thứ tự làm |

---

## 13. Risks

| Rủi ro | Mức | Giảm thiểu |
|---|---|---|
| Ops bật rà soát với file chỉ có một phần nhân sự → đánh dấu nghỉ nhầm hàng loạt | Cao | Rà soát mặc định tắt; checkbox xác nhận lần hai; thời gian chờ 7 ngày; hoàn tác |
| Hoàn tác ghi đè thay đổi người dùng tự làm sau áp dụng | Trung bình | Cảnh báo ở hộp xác nhận |
| Đổi tên danh mục khi nhiều nhân viên → cập nhật hàng loạt chậm | Thấp | Cập nhật theo lô, chạy nền nếu vượt ngưỡng |

---

## 14. Prioritization Summary

- **Must:** FR-001→005, 007→012, 014→018, NFR-001, 003→006
- **Should:** FR-006, FR-013, FR-019, NFR-002

---

## 15. Stakeholders

| Vai trò | Người |
|---|---|
| Product / Reviewer | Vinh Nguyễn |
| Dev | Nguyễn Đăng Định |
| QC | Chị Huyền |

---

## 16. Trạng thái triển khai

Đang code trên nhánh `feat/staff-workplace-department` (cắt từ `release`), đang chuyển từ 3 cấp sang 1 cấp theo v1.3.

---

## 17. Lịch sử thay đổi

| Version | Ngày | Nội dung |
|---|---|---|
| 1.0 | 2026-12-22 | Bản đầu: clone đủ V1 + V2 + phần phòng ban của V3 Gen Green, gắn theo đối tác |
| 1.1 | 2026-12-23 | Đối chiếu PRD V3 Gen Green: phạm vi rà soát rỗng thì không đánh dấu ai, trang xem trước hiện phạm vi; "Phân loại" 3 giá trị và luật lọc; thêm link PRD V3 |
| 1.2 | 2026-12-23 | Theo review chị Huyền: lưu phòng ban lên bài lúc nộp + lịch sử chuyển phòng (FR-018); khớp theo mã, bỏ điều kiện SĐT (FR-008, FR-010, FR-011); người dùng không tự chọn/sửa phòng ban, không tự đổi mã khi đã là nhân viên, admin sửa tay (FR-005, FR-006); bảng thống kê theo phòng ban (FR-019); câu hỏi mở cho Business/ADV (mục 12) |
| 1.3 | 2026-12-23 | Anh Vĩnh chốt: phòng ban 1 cấp (tương ứng cấp Cơ sở/Bộ phận của Gen Green), bỏ Thương hiệu, Công ty. Danh mục `departments`, trường `departmentCode/Name`, cột file "Phòng ban", phạm vi rà soát theo phòng ban, một bộ lọc + một cột, bảng thống kê gom theo phòng ban, quyền `department.*` |
| 1.4 | 2026-12-24 | Theo comment chị Huyền 23/12: import danh mục phòng ban từ Excel/CSV (FR-002), mã trống tự sinh, thêm `parentName` (đơn vị chủ quản, chỉ tham khảo), tên phòng ban duy nhất trong đối tác, không xoá phòng ban vắng trong file; cập nhật OQ-1 |
| 1.5 | 2026-12-24 | Đồng bộ với code và tech spec: mã tự sinh lấy số lớn nhất + 1; dấu migration `rbac-v9`; xem import dùng `code.view`; bỏ thông báo "Xác minh thất bại" (4 loại); số ngày chờ gỡ theo env; thêm `INVALID_EMPLOYEE_CODE`; `no_match` luôn 0; import danh mục ghi không transaction; AC chặn gán phòng ban đã ẩn |
| 1.6 | 2026-12-24 | HDBank giữ web riêng `hdbank/` (đóng OQ-5): thêm luồng mã nhân viên + mục phòng ban chỉ xem như fecredit; nâng `hdbank/` lên Umi 4 + React 18, vá CVE |
