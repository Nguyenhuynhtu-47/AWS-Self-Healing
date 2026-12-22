---
title: "Nhật ký công việc"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1. </b> "
---
# Nhật ký thực tập — AWS Self-Healing Agent

**Nguyễn Huỳnh Tự** · 01/10/2026 – 20/12/2026

Điều gì xảy ra giữa lúc Lambda gặp lỗi và lúc một bản sửa được đề xuất trên GitHub? Tôi dùng câu hỏi này để định hướng kỳ thực tập AWS. Tôi theo dõi một hàm demo bị thiếu cấu hình qua các bước giám sát, chuyển sự kiện, phân tích sự cố và con người rà soát. Tôi tập trung tìm hiểu cách xác định workflow đã dừng ở đâu khi không thấy kết quả mong đợi.

## Cách đọc các mục tuần

Các mục hằng ngày sắp xếp hồi cứu chủ đề tôi học theo lịch thực tập. Báo cáo mô tả kết quả của nhóm. Tuần 12 giữ lại các hoạt động dự kiến từ bản cập nhật gần nhất.

## Các tuần báo cáo

- [Tuần 1 — 01/10/2026 – 07/10/2026](1.1-Week1/) — Nền tảng AWS và quyền truy cập tài khoản
- [Tuần 2 — 08/10/2026 – 14/10/2026](1.2-Week2/) — Từ lỗi Lambda đến cảnh báo
- [Tuần 3 — 15/10/2026 – 21/10/2026](1.3-Week3/) — Chọn dịch vụ để phân tích sự cố
- [Tuần 4 — 22/10/2026 – 28/10/2026](1.4-Week4/) — Yêu cầu cho tình huống lỗi có kiểm soát
- [Tuần 5 — 29/10/2026 – 04/11/2026](1.5-Week5/) — Đọc quy trình xử lý bằng Python
- [Tuần 6 — 05/11/2026 – 11/11/2026](1.6-Week6/) — Sự kiện trùng lặp và lỗi phân phối
- [Tuần 7 — 12/11/2026 – 18/11/2026](1.7-Week7/) — Chuẩn bị Terraform state và quyền truy cập
- [Tuần 8 — 19/11/2026 – 25/11/2026](1.8-Week8/) — Đọc kế hoạch triển khai và kiểm tra tài nguyên
- [Tuần 9 — 26/11/2026 – 02/12/2026](1.9-Week9/) — Kiểm thử lỗi và xử lý phản hồi GitHub chưa rõ kết quả
- [Tuần 10 — 03/12/2026 – 09/12/2026](1.10-Week10/) — Lập kế hoạch xác minh AWS có kiểm soát
- [Tuần 11 — 10/12/2026 – 16/12/2026](1.11-Week11/) — Diễn giải báo cáo kiểm thử và buổi trình diễn thực tế
- [Tuần 12 — 17/12/2026 – 20/12/2026](1.12-Week12/) — Hướng dẫn workshop và bàn giao

## Tóm tắt tiến trình dự án

- **Tuần 1–3** — Theo dõi lỗi từ Python handler đến AWS alarm và chọn dịch vụ cho workflow xử lý sự cố.
- **Tuần 4–6** — Xác định kết quả mong đợi, đọc mã nguồn và theo dõi sự kiện trùng lặp.
- **Tuần 7–9** — Rà soát Terraform state, kiểm tra triển khai và cách xử lý phản hồi GitHub chưa rõ kết quả.
- **Tuần 10–11** — Lập kế hoạch trình diễn có kiểm soát và đối chiếu báo cáo kiểm thử với lần chạy AWS được ghi nhận.
- **Tuần 12** — Chuẩn bị hướng dẫn workshop và tài liệu bàn giao cho người tham gia tiếp theo.
