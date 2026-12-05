# Hướng dẫn cho coding agent

## Quy trình

1. Đọc `README.md`, `docs/README.md` và hướng dẫn tại `specs/README.md` trước khi bắt đầu.
2. Với thay đổi về hành vi, tạo hoặc cập nhật spec liên quan trong `specs/`. Làm rõ yêu cầu chưa xác định trước khi đưa ra quyết định có ảnh hưởng đáng kể.
3. Viết tiêu chí chấp nhận có thể kiểm chứng trong `spec.md`; xác định cách triển khai và kiểm thử trong `plan.md`; chia công việc có thể theo dõi trong `tasks.md`.
4. Triển khai theo kế hoạch, giữ thay đổi tập trung và tương thích với hành vi hiện có. Cập nhật spec và kế hoạch nếu phạm vi hoặc quyết định thay đổi.
5. Chạy các kiểm tra phù hợp với dự án và đối chiếu kết quả với tiêu chí chấp nhận. Ghi rõ các kiểm tra chưa chạy và lý do; chỉ đánh dấu task hoàn thành khi đã thực hiện và kiểm chứng.

Thay đổi nhỏ không ảnh hưởng hành vi (ví dụ sửa lỗi chính tả) không bắt buộc tạo spec riêng. Không tự suy đoán lệnh build hoặc test khi dự án chưa định nghĩa.

## Tài liệu và an toàn

- Dùng skill tại `.agents/skills/spec-driven-development/SKILL.md` khi thực hiện công việc theo SDD.
- Cập nhật tài liệu liên quan khi thay đổi cách sử dụng hoặc hành vi.
- Không đưa secrets, dữ liệu nhạy cảm hoặc hiện vật build vào repository.
