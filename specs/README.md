# Đặc tả

Mỗi tính năng hoặc thay đổi hành vi có một thư mục riêng, ví dụ `specs/quan-ly-tai-khoan/`. Chọn tên ngắn, dễ hiểu và không trùng với thư mục hiện có.

Sao chép toàn bộ [`_template/`](_template/) vào thư mục mới, sau đó điền:

- `spec.md`: vấn đề, phạm vi, yêu cầu và tiêu chí chấp nhận.
- `plan.md`: giải pháp kỹ thuật và cách kiểm chứng.
- `tasks.md`: các bước thực hiện, liên kết với yêu cầu hoặc tiêu chí chấp nhận.

Giữ các ID yêu cầu (`FR-...`) và tiêu chí chấp nhận (`AC-...`) nhất quán giữa các tệp. Thay thế nội dung mẫu, ghi lại các câu hỏi chưa được giải quyết và cập nhật tài liệu khi quyết định thay đổi. Không đánh dấu task hoàn thành nếu chưa thực hiện và kiểm chứng.
