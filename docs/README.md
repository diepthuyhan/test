# Tài liệu dự án

## Quy trình Spec-Driven Development

1. **Đặc tả:** mô tả vấn đề, phạm vi, yêu cầu và tiêu chí chấp nhận trong `spec.md`. Giải quyết các câu hỏi còn mở ảnh hưởng tới hành vi trước khi triển khai.
2. **Lập kế hoạch:** mô tả giải pháp, các quyết định, rủi ro và cách kiểm chứng trong `plan.md`.
3. **Chia công việc:** tạo các task có thể thực hiện và kiểm chứng trong `tasks.md`, liên kết với yêu cầu hoặc tiêu chí chấp nhận.
4. **Triển khai:** thực hiện theo task, cập nhật spec và kế hoạch nếu có thay đổi.
5. **Kiểm chứng:** chạy kiểm tra phù hợp, đối chiếu từng tiêu chí chấp nhận và ghi kết quả, kể cả những kiểm tra chưa chạy.

Mỗi thay đổi về hành vi nên có một thư mục riêng trong [`specs/`](../specs/README.md). Với thay đổi nhỏ không ảnh hưởng hành vi, có thể bỏ qua spec riêng. Tài liệu về kiến trúc, vận hành và quyết định kỹ thuật có thể được bổ sung vào thư mục này khi dự án phát triển.
