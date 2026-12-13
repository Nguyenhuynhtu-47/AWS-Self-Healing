---
title: "Nhật ký công việc Tuần 2"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Nhật ký công việc Tuần 2

**Kỳ báo cáo:** 08/10/2026 – 14/10/2026  
**Trạng thái tiến độ:** `Architecture documented; weekly allocation reconstructed`

**Lưu ý về ngày:** Các khoảng ngày trong bảng là cách nhóm biên tập bên trong kỳ báo cáo do người dùng cung cấp, sắp theo tiến trình Proposal/Workshop; không phải nhật ký chấm công hằng ngày được ghi đồng thời. Với báo cáo/evidence có ngày, bảng ghi checkpoint của tài liệu, không nhất thiết là thời điểm thực hiện công việc gốc.

## Mục tiêu Tuần 2

Xây dựng mô hình rõ ràng về luồng serverless, event-driven và phân biệt ranh giới AWS, ứng dụng, GitHub và người review.

## Công việc cần thực hiện trong tuần

Công việc được nhóm theo các khoảng hợp lý; không giả định mọi ngày trong lịch đều là ngày làm việc.

### Nhật ký công việc

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1–3 | Lần theo luồng khái niệm từ lỗi Demo Lambda qua CloudWatch Alarm và EventBridge tới Orchestrator. | 08/10/2026 | 10/10/2026 | [Tổng quan Workshop](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.1-workshop-overview/) · [CloudWatch Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/cloudwatch.tf) · [EventBridge Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/eventbridge.tf) |
| Ngày 4–5 | Phân biệt thành phần ứng dụng (validation, thu thập evidence, model adapter) với tài nguyên AWS và GitHub API bên ngoài. | 11/10/2026 | 12/10/2026 | [Orchestrator source](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py) · [Project summary](https://github.com/mzanh289/AWS-Self-Healing/blob/main/summary.md) |
| Ngày 6–7 | Rà soát điểm dừng của luồng tự động và lý do vẫn cần reviewer trước khi chấp nhận thay đổi. | 13/10/2026 | 14/10/2026 | [Proposal](https://mzanh289.github.io/AWS-Self-Healing/2-proposal/) · [Tổng quan Workshop](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.1-workshop-overview/) |

## Kết quả Tuần 2

**Kết quả dự án — Implemented:** Proposal và Workshop mô tả luồng event cùng trust boundary dựa trên source. Kiến trúc không gồm auto-merge, Terraform apply hoặc xác nhận health sau sửa lỗi. Việc gắn ngày/tuần là sắp xếp biên tập lại.

[← Tổng quan Worklog](../) · [Tuần 1](../1.1-week1/) · [Tuần 3 →](../1.3-week3/)
