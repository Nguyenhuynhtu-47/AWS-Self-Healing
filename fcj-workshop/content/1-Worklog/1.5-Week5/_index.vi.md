---
title: "Nhật ký công việc Tuần 5"
date: 2026-12-13
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Nhật ký công việc Tuần 5

**Kỳ báo cáo:** 29/10/2026 – 04/11/2026  
**Trạng thái tiến độ:** `Core application source implemented; exact week allocation reconstructed`

**Lưu ý về ngày:** Các khoảng ngày trong bảng là cách nhóm biên tập bên trong kỳ báo cáo do người dùng cung cấp, sắp theo tiến trình Proposal/Workshop; không phải nhật ký chấm công hằng ngày được ghi đồng thời. Với báo cáo/evidence có ngày, bảng ghi checkpoint của tài liệu, không nhất thiết là thời điểm thực hiện công việc gốc.

## Mục tiêu Tuần 5

Lần theo ranh giới ứng dụng Python từ lỗi demo xác định tới Orchestrator validation event, thu evidence và điều phối thay đổi đề xuất.

## Công việc cần thực hiện trong tuần

Công việc được nhóm theo các khoảng hợp lý; không giả định mọi ngày trong lịch đều là ngày làm việc.

### Nhật ký công việc

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1–3 | Rà soát biến môi trường bắt buộc của Demo Lambda và lỗi gõ Terraform có chủ ý tạo tình huống incident lặp lại được. | 29/10/2026 | 31/10/2026 | [Demo handler](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/demo/handler.py) · [Demo Lambda Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/demo_lambda.tf) |
| Ngày 4–5 | Lần theo validation event, incident context, logging có cấu trúc và ranh giới giữa xử lý event với side effect của Orchestrator. | 01/11/2026 | 02/11/2026 | [Orchestrator handler](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py) · [Incident model](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/incident.py) |
| Ngày 6–7 | Rà soát test theo module và fake client để kiểm tra pipeline mà không gọi AWS, Bedrock hoặc GitHub. | 03/11/2026 | 04/11/2026 | [Pipeline tests](https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_pipeline.py) · [Test suite](https://github.com/mzanh289/AWS-Self-Healing/tree/main/tests) |

## Kết quả Tuần 5

**Kết quả dự án — Implemented:** repository có demo handler xác định được và Orchestrator chia module, cùng test local. Đây là mô tả artifact dự án; tuần triển khai cụ thể được sắp xếp lại theo tiến trình Proposal.

[← Tổng quan Worklog](../) · [Tuần 4](../1.4-week4/) · [Tuần 6 →](../1.6-week6/)
