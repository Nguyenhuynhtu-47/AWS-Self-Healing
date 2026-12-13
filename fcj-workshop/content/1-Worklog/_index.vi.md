---
title: "Nhật ký công việc"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

# Nhật ký thực tập — AWS Self-Healing Agent

Worklog này theo kỳ thực tập được cung cấp **01/10–20/12/2026**. Nội dung sắp xếp tiến trình dự án AWS Self-Healing và Workshop vào 12 kỳ báo cáo bên dưới. Các khoảng ngày công việc trong từng tuần là **cách nhóm biên tập** dựa trên timeline Proposal, lộ trình Workshop, artifact repository, báo cáo và handover hiện có; không phải timesheet ghi đồng thời hoặc bằng chứng rằng nhiệm vụ cụ thể diễn ra đúng từng ngày được liệt kê.

Tiến trình đi từ phạm vi dự án và kiến trúc serverless (Tuần 1–3), qua Terraform và phát triển ứng dụng (Tuần 4–6), guardrails, luồng model/PR và reliability (Tuần 7–9), rà soát repository/readiness (Tuần 10), các báo cáo offline có ngày và evidence live được handover báo cáo sau đó (Tuần 11), rồi tới kế hoạch review/bàn giao cuối kỳ (Tuần 12). Trạng thái dự án được tách khỏi ngày làm việc theo tuần. Tuần 12 là kỳ cuối bốn ngày và vẫn ở trạng thái kế hoạch cho tới khi kỳ này diễn ra.

## Cách đọc các mục tuần

Mỗi trang có mục tiêu, công việc/nhóm ngày, liên kết tài liệu và kết quả. `Implemented` mô tả artifact dự án, không khẳng định tác giả cá nhân hay vận hành live. `Offline Verified` mô tả test/check cục bộ được báo cáo tại checkpoint, không phải tích hợp AWS. `Reported as deployed / live` phản ánh handover; không phải kiểm tra độc lập môi trường AWS hiện tại. PR cần review là đề xuất, không chứng minh đã merge hoặc dịch vụ đã phục hồi.

## Các tuần báo cáo

- [Tuần 1 — 01/10/2026 – 07/10/2026](1.1-Week1/) — `Project scope documented; week placement reconstructed`.
- [Tuần 2 — 08/10/2026 – 14/10/2026](1.2-Week2/) — `Architecture documented; weekly allocation reconstructed`.
- [Tuần 3 — 15/10/2026 – 21/10/2026](1.3-Week3/) — `Design artifacts present; weekly allocation reconstructed`.
- [Tuần 4 — 22/10/2026 – 28/10/2026](1.4-Week4/) — `Infrastructure design implemented in repository; week allocation reconstructed`.
- [Tuần 5 — 29/10/2026 – 04/11/2026](1.5-Week5/) — `Core application source implemented; exact week allocation reconstructed`.
- [Tuần 6 — 05/11/2026 – 11/11/2026](1.6-Week6/) — `Event/coordination controls implemented; offline verification reported at later checkpoints`.
- [Tuần 7 — 12/11/2026 – 18/11/2026](1.7-Week7/) — `Evidence and model controls implemented; deployment state is separately reported`.
- [Tuần 8 — 19/11/2026 – 25/11/2026](1.8-Week8/) — `Patch and GitHub safeguards implemented; review remains human-owned`.
- [Tuần 9 — 26/11/2026 – 02/12/2026](1.9-Week9/) — `Reliability/security improvements implemented and tested offline at later checkpoints`.
- [Tuần 10 — 03/12/2026 – 09/12/2026](1.10-Week10/) — `Partially completed; readiness work and exact task timing require distinction`.
- [Tuần 11 — 10/12/2026 – 16/12/2026](1.11-Week11/) — `Partially completed; offline checks reported and live outcome reported in handover`.
- [Tuần 12 — 17/12/2026 – 20/12/2026](1.12-Week12/) — `Planned — final period has not started as of 13 Dec 2026`.

## Tóm tắt tiến trình dự án

- **Phạm vi và kiến trúc:** xác định tình huống lỗi Lambda, lần theo CloudWatch/EventBridge/Orchestrator và xác định human-review/trust boundary.
- **Triển khai:** rà soát Terraform và các thành phần Python Lambda, xử lý event, thu evidence có giới hạn, validation response model, patch và vòng đời GitHub PR.
- **Reliability và bảo mật:** xem xét giới hạn redaction, điều phối incident, failure queue, đối soát thủ công và regression coverage.
- **Xác minh và bàn giao:** tách các kiểm tra offline có ngày khỏi lần chạy AWS/Bedrock-to-PR được handover báo cáo sau đó; không khẳng định merge hoặc recovery sau remediation.
- **Kỳ cuối:** chỉ hoàn tất review sau ngày 17–20/12 và cập nhật thành tựu theo kết quả thực tế.

> [!NOTE]
> Đây là tường thuật tiến trình dự án/learning được sắp xếp lại, không phải nhật ký chấm công từng ngày. Proposal đưa ra các mốc cấp giai đoạn; nhiệm vụ riêng được nhóm vào tuần để dễ đọc. Hãy xác nhận hoặc điều chỉnh nếu có nhật ký cá nhân ghi đồng thời.
