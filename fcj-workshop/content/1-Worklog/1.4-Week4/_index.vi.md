---
title: "Nhật ký công việc Tuần 4"
date: 2026-12-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Kỳ báo cáo:** 22/10/2026 – 28/10/2026  
**Trạng thái tiến độ:** `Infrastructure design implemented in repository; week allocation reconstructed`


## Mục tiêu Tuần 4

Hiểu cách hai Terraform root của ứng dụng và bootstrap mô tả hạ tầng, cấu hình, ý định IAM và lựa chọn quản lý state.

## Công việc cần thực hiện trong tuần

### Nhật ký công việc hằng ngày

<div class="worklog-table">

**Ghi chú về các mục theo ngày:** Năm mục Day 2–Day 6 dưới đây là nội dung biên tập dựng lại từ tường thuật tuần và artifact dự án được liên kết, không phải timesheet được ghi đồng thời. Không có ngày cụ thể cho từng công việc nên các ô ngày ghi “Chưa được ghi nhận”; kỳ báo cáo ở trên được giữ nguyên. Ngày trong báo cáo là checkpoint của evidence, không nhất thiết là ngày công việc gốc diễn ra.

<table><thead><tr>
<th scope="col">Ngày</th>
<th scope="col">Công việc</th>
<th scope="col">Ngày bắt đầu</th>
<th scope="col">Ngày hoàn tất</th>
<th scope="col">Tài liệu tham khảo</th>
</tr></thead><tbody>
<tr><td>Ngày 2</td><td>Kiểm tra hai thư mục Terraform application và bootstrap, phân biệt tài nguyên khởi tạo state với stack ứng dụng.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform">Terraform</a></td></tr>
<tr><td>Ngày 3</td><td>Rà soát cấu hình hạ tầng của demo Lambda, Orchestrator Lambda và execution role.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform">Terraform</a></td></tr>
<tr><td>Ngày 4</td><td>Theo dõi cấu hình alarm, EventBridge, queue và notification theo vai trò được mô tả trong kiến trúc.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture.vi en.md</a></td></tr>
<tr><td>Ngày 5</td><td>Đọc yêu cầu remote state và điều kiện triển khai; phân biệt cấu hình trong source với bằng chứng apply trên môi trường live.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/deployment.md">Deployment.md</a></td></tr>
<tr><td>Ngày 6</td><td>Ghi nhận phạm vi validation hạ tầng và tuyên bố deployment theo báo cáo có ngày, không suy luận deployment chỉ từ tệp Terraform.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/planning/terraform-state-backend.md">Terraform state backend.md</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 4

**Kết quả dự án — Implemented / partially completed:** Terraform ứng dụng và thiết kế bootstrap riêng hiện có trong repository. Báo cáo readiness phân biệt cấu hình local/tĩnh với hạ tầng đã deploy; các snapshot offline ban đầu chưa xác nhận bootstrap/state đã được thực hiện.

[← Tổng quan Worklog](../) · [Tuần 3](../1.3-week3/) · [Tuần 5 →](../1.5-week5/)
