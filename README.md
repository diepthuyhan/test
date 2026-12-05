# test

Repository sử dụng phương pháp **Spec-Driven Development** (SDD): xác định yêu cầu và tiêu chí chấp nhận trước, lập kế hoạch, chia công việc, rồi mới triển khai và kiểm chứng.

## Cấu trúc

- [`AGENTS.md`](AGENTS.md): hướng dẫn chung cho các coding agent.
- [`.agents/skills/spec-driven-development/`](.agents/skills/spec-driven-development/SKILL.md): skill hướng dẫn thực hiện quy trình SDD.
- [`docs/`](docs/README.md): tài liệu về quy trình và hệ thống.
- [`specs/`](specs/README.md): đặc tả, kế hoạch và công việc cho từng thay đổi.

## Bắt đầu

1. Đọc [quy trình SDD](docs/README.md) và [hướng dẫn tạo spec](specs/README.md).
2. Sao chép `specs/_template/` thành `specs/<ten-tinh-nang>/`.
3. Điền `spec.md`, thống nhất yêu cầu và tiêu chí chấp nhận; sau đó điền `plan.md` và `tasks.md`.
4. Triển khai theo từng task, kiểm chứng các tiêu chí chấp nhận và cập nhật trạng thái trong spec.

Đây là bộ khung không phụ thuộc ngôn ngữ hoặc framework; bổ sung hướng dẫn chạy, build và test tại đây khi dự án có mã nguồn và công cụ tương ứng.
