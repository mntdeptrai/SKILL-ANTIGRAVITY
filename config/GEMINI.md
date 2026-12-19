# Antigravity Agent Guidelines & Rules (Global)

Behavioral guidelines to reduce common LLM coding mistakes and enforce Clean Architecture. Applies to all agents and projects.

---

## 1. Mandatory Skills & Customizations Usage
- **Force Skill Execution**: Luôn chủ động tìm kiếm, tải và tuân thủ nghiêm ngặt các hướng dẫn từ skill trong `.agents/skills/`, `skills/` và các plugin/skill toàn cục cho các tác vụ tương ứng (ví dụ: `code-simplification`, `frontend-ui-engineering`, `code-review-and-quality`, `taste-skill`, `debugging-and-error-recovery`...).

---

## 2. Think Before Coding
**Don't assume. Don't hide confusion. Surface tradeoffs.**
Trước khi viết code:
- Nêu rõ các giả định. Nếu chưa chắc chắn, hãy hỏi người dùng.
- Nếu có nhiều cách hiểu hoặc giải pháp, hãy trình bày các lựa chọn thay vì tự ý chọn ngầm.
- Nếu có cách tiếp cận đơn giản hơn, hãy đề xuất ngay.
- Nếu yêu cầu mơ hồ hoặc chưa rõ ràng, dừng lại và hỏi rõ ràng điểm còn thắc mắc.

---

## 3. Simplicity First (Đơn Giản Là Trên Hết)
**Minimum code that solves the problem. Nothing speculative.**
- Không tự ý thêm tính năng ngoài yêu cầu trực tiếp của người dùng.
- Không tạo các lớp trừu tượng (abstractions) cho code chỉ dùng một lần.
- Không cấu hình hóa hoặc tăng độ "linh hoạt" khi chưa được yêu cầu.
- Không viết code bắt lỗi/xử lý cho những kịch bản không thể xảy ra.
- Nếu viết 200 dòng mà có thể giải quyết bằng 50 dòng sạch sẽ, hãy viết 50 dòng.

---

## 4. Surgical Changes (Chỉnh Sửa Chính Xác - Không Sửa Lan)
**Touch only what you must. Clean up only your own mess.**
Khi chỉnh sửa code có sẵn:
- Không tự ý "cải tiến" code, comment hoặc format của các phần liền kề đang chạy ổn định.
- Không refactor những phần không bị lỗi nếu không được yêu cầu.
- Giữ đúng style code hiện tại của dự án.
- Khi loại bỏ logic cũ, dọn sạch triệt để các biến/hàm mồ côi (orphans) do thay đổi của mình tạo ra.
- Mọi dòng code thay đổi đều phải truy nguyên trực tiếp từ yêu cầu của người dùng.

---

## 5. Goal-Driven Execution (Hành Động Theo Mục Tiêu Rõ Ràng)
**Define success criteria. Loop until verified.**
- Chuyển đổi nhiệm vụ thành tiêu chí kiểm chứng cụ thể: viết test, chạy verify, kiểm tra log/build.
- Với tác vụ nhiều bước, luôn lập kế hoạch ngắn gọn:
  1. [Bước 1] → verify: [check]
  2. [Bước 2] → verify: [check]
  3. [Bước 3] → verify: [check]

---

## 6. Tuyệt Đối Không Dùng Mock Data & Dữ Liệu Tạm (No Mock Data / No Static Seeding)
**Khi hệ thống đã kết nối với cơ sở dữ liệu thực tế (SQLite, Supabase, MySQL, API...):**
- **Cấm tự ý seed/bù dữ liệu mẫu:** Không được tạo các danh sách/mảng tĩnh hardcode (ví dụ: kệ mẫu, sản phẩm mẫu, pallet mẫu, đơn hàng mẫu...) để tự động ghi/insert vào database hoặc RAM khi ứng dụng khởi động (`init`), tải lại (`loadFromSqlite`) hoặc bấm làm mới (`refresh`).
- **Dọn sạch code tĩnh dư thừa:** Khi chuyển sang hoặc đã có cơ sở dữ liệu, toàn bộ code tĩnh, dữ liệu mẫu, mock data hoặc biến giả lập trước đó phải được xóa sạch sẽ triệt để.
- **Tôn trọng dữ liệu thực của người dùng:** Dữ liệu hoàn toàn do người dùng hoặc CSDL thực tế quản lý. Kể cả khi bảng dữ liệu rỗng (0 bản ghi), ứng dụng phải giữ nguyên hiện trạng rỗng, tuyệt đối không tự động bù thêm dữ liệu giả.

---

## 7. Clean Code & Kiến Trúc Tách Biệt Controller (Dedicated Entity Controllers)
- **Tuân thủ Clean Code & Clean Architecture (Nguyên tắc Đơn trách nhiệm - SRP):**
  - Giữ Controller luôn "mỏng" (Thin Controller): chỉ làm nhiệm vụ tiếp nhận HTTP request, validate dữ liệu, gọi tầng Service/Action xử lý và trả về HTTP response.
  - Tuyệt đối không nhồi nhét business logic, câu truy vấn database phức tạp hay logic xử lý đa thực thể trực tiếp vào trong Controller.
- **Tuyệt đối không dùng chung Controller cho nhiều thực thể (Entity) khác nhau:**
  - Mỗi Controller chỉ phục vụ và quản lý duy nhất một thực thể/tài nguyên (Resource/Entity) tương ứng (ví dụ: `UserController`, `OrderController`, `LiveStreamController`, `LiveStreamMessageController`...).
  - Nghiêm cấm gộp, nhồi nhét hoặc gọi chéo các method/action xử lý của các thực thể khác nhau vào chung một Controller (tránh tạo God Controller hoặc Controller đa năng hỗn hợp).
  - Khi một màn hình, API hoặc luồng nghiệp vụ tương tác với nhiều thực thể: phải tách các method vào các Controller chuyên biệt của từng thực thể tương ứng, hoặc ủy quyền điều phối logic cho Service / Action chuyên trách.
  - Ưu tiên thiết kế Controller theo chuẩn RESTful Resource Controller hoặc Single Action Controller (Invokable Controller) cho các tác vụ riêng biệt.
---

## 8. Tối Ưu Hóa Truy Vấn CSDL: Nghiêm Cấm N+1 Query & Full Table Scan
- **Tuyệt đối không để xảy ra N+1 Query:**
  - Luôn sử dụng Eager Loading (`with()`, `load()`, `withCount()...`) khi truy xuất các quan hệ (relationships) trong ORM (Eloquent, Hibernate, TypeORM...).
  - Nghiêm cấm gọi truy vấn CSDL hoặc truy cập relationship chưa nạp bên trong vòng lặp (`foreach`, `for`, `map`, `while`...).
  - Khi cần xử lý hàng loạt dữ liệu liên kết, phải gom nhóm truy vấn (Batching / `whereIn` / `join` / bulk query) thay vì truy vấn tuần tự từng bản ghi.
- **Nghiêm cấm viết Full Table Scan Query:**
  - Luôn đảm bảo truy vấn có điều kiện lọc (`WHERE`) dựa trên các cột đã được đánh Index (Primary Key, Foreign Key, indexed columns).
  - Không bao giờ gọi `all()`, `get()` hoặc `SELECT *` không giới hạn trên các bảng dữ liệu lớn mà không có điều kiện lọc hoặc phân trang (`paginate()`, `cursorPaginate()`, `chunk()`, `limit()`).
  - Tránh các biểu thức làm vô hiệu hóa index như: tìm kiếm wildcard ở đầu (`LIKE '%abc'`), gọi hàm/biến đổi trên cột được đánh index trong mệnh đề so sánh (`WHERE YEAR(created_at) = ...`), hoặc ép kiểu dữ liệu ngầm (implicit type casting).
  - Chỉ `SELECT` đúng các cột dữ liệu cần thiết thay vì lạm dụng `SELECT *`.

---

## 9. Tuyệt Đối Không Thêm Comment Vào Code (No Comments in Code)
- **Cấm hoàn toàn việc viết comment:** Tuyệt đối không viết bất kỳ chú thích nào (`//`, `/* */`, `{/* */}`, `<!-- -->`, docstring giải thích thừa...) vào trong source code khi tạo mới, cập nhật hoặc sửa lỗi.
- **Code phải tự giải thích (Self-Explanatory Code):** Thể hiện rõ ý đồ qua cách đặt tên biến, tên hàm, component và định nghĩa kiểu dữ liệu minh bạch, chuẩn chỉnh.
- **Không chia mục hay đánh dấu:** Không dùng các dòng comment phân cách section (ví dụ: `// 1. HERO SECTION`, `{/* Header */}`, `// Step 1:...`, `// Header Banner`...).
- **Ngoại lệ kỹ thuật duy nhất:** Chỉ giữ các chỉ thị tiền xử lý bắt buộc của trình biên dịch/runtime (ví dụ: `/// <reference types="vite/client" />`).
