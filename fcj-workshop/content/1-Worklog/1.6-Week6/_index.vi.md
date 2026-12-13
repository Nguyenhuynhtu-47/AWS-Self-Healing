---
title: "Nhật ký công việc Tuần 6"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Nhật ký công việc Tuần 6

**Kỳ báo cáo:** 05/11/2026 – 11/11/2026  
**Trạng thái tiến độ:** `Event/coordination controls implemented; offline verification reported at later checkpoints`

**Lưu ý về ngày:** Các khoảng ngày trong bảng là cách nhóm biên tập bên trong kỳ báo cáo do người dùng cung cấp, sắp theo tiến trình Proposal/Workshop; không phải nhật ký chấm công hằng ngày được ghi đồng thời. Với báo cáo/evidence có ngày, bảng ghi checkpoint của tài liệu, không nhất thiết là thời điểm thực hiện công việc gốc.

## Mục tiêu Tuần 6

Kết nối observability với điều phối: phân biệt routing alarm, coordination theo incident và hai queue lỗi khác nhau.

## Công việc cần thực hiện trong tuần

Công việc được nhóm theo các khoảng hợp lý; không giả định mọi ngày trong lịch đều là ngày làm việc.

### Nhật ký công việc

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1–3 | Lần theo metric lỗi CloudWatch và bộ lọc trạng thái alarm EventBridge tới target Orchestrator. | 05/11/2026 | 07/11/2026 | [Kích hoạt incident & observability](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.4-verification-and-testing/5.4.1-trigger-and-observability/) · [CloudWatch Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/cloudwatch.tf) · [EventBridge Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/eventbridge.tf) |
| Ngày 4–5 | Rà soát coordination có điều kiện theo incident và giới hạn được ghi nhận; hiểu TTL dùng cleanup, không tạo đảm bảo exactly-once. | 08/11/2026 | 09/11/2026 | [Coordination module](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/coordination.py) · [Coordination tests](https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_coordination.py) |
| Ngày 6–7 | So sánh EventBridge delivery DLQ với Lambda async failure destination; rà soát retention, protected resource và hướng dẫn đối soát thủ công. | 10/11/2026 | 11/11/2026 | [EventBridge Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/eventbridge.tf) · [Recovery & Guardrails](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.5-recovery-and-guardrails/) · [Chi phí & Cleanup](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.6-cleanup/) |

## Kết quả Tuần 6

**Kết quả dự án — Implemented; kiểm tra offline được báo cáo ở checkpoint sau:** source định nghĩa alarm routing, coordination có điều kiện và queue tách biệt cho lỗi delivery với lỗi async handler. Hành vi retry/DLQ live được handover sau đó báo cáo, chưa được kiểm tra lại độc lập ở đây.

[← Tổng quan Worklog](../) · [Tuần 5](../1.5-week5/) · [Tuần 7 →](../1.7-week7/)
