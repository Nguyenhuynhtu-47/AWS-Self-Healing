---
title: "Nhật ký công việc Tuần 2"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Kỳ báo cáo:** 08/10/2026 – 14/10/2026  
**Trạng thái tiến độ:** `Architecture documented; weekly allocation reconstructed`


## Mục tiêu Tuần 2

Xây dựng mô hình rõ ràng về luồng serverless, event-driven và phân biệt ranh giới AWS, ứng dụng, GitHub và người review.

## Công việc cần thực hiện trong tuần

### Nhật ký công việc hằng ngày

<div class="worklog-table">

**Ghi chú về ngày và nội dung dựng lại:** Ngày bắt đầu và ngày hoàn tất được tính theo các ngày trong tuần (Thứ Hai–Thứ Sáu) nằm trong kỳ báo cáo hiện có ở trên. Với công việc trong một ngày, hai ngày này giống nhau. “Ngày 2”–“Ngày 6” là nhãn dòng, không phải tên thứ. Mô tả công việc hằng ngày được biên tập dựng lại từ nội dung tường thuật tuần và artifact dự án đã liên kết; đây không phải timesheet được ghi đồng thời. Kỳ báo cáo rút gọn 17–20/12 chỉ có Thứ Năm 17/12 và Thứ Sáu 18/12 là ngày trong tuần trước khi kết thúc kỳ thực tập; hai ngày cuối tuần không được tính thành dòng công việc.

<table><thead><tr>
<th scope="col">Ngày</th>
<th scope="col">Công việc</th>
<th scope="col">Ngày bắt đầu</th>
<th scope="col">Ngày hoàn tất</th>
<th scope="col">Tài liệu tham khảo</th>
</tr></thead><tbody>
<tr><td>Ngày 2</td><td>Theo dõi tín hiệu incident từ demo Lambda và CloudWatch alarm đến EventBridge, dựa trên điều kiện kích hoạt được mô tả trong kiến trúc.</td><td>08/10/2026</td><td>08/10/2026</td><td><a href="https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.1-workshop-overview/">Workshop overview</a></td></tr>
<tr><td>Ngày 3</td><td>Tìm hiểu bước bàn giao từ EventBridge sang Orchestrator và xác định các trường event cần validation trước khi xử lý.</td><td>09/10/2026</td><td>09/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Handler.py</a></td></tr>
<tr><td>Ngày 4</td><td>Lập các giai đoạn và trạng thái của orchestration theo vòng đời xử lý incident đã tài liệu hóa.</td><td>12/10/2026</td><td>12/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/summary.md">Summary.md</a></td></tr>
<tr><td>Ngày 5</td><td>Rà soát trust boundary của danh tính AWS, cấu hình runtime và quyền GitHub trước thao tác evidence hoặc patch.</td><td>13/10/2026</td><td>13/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/security.md">Security.md</a></td></tr>
<tr><td>Ngày 6</td><td>Ghi riêng câu hỏi kiến trúc và giả định chưa giải quyết, không đánh đồng với hành vi đã triển khai hoặc xác minh.</td><td>14/10/2026</td><td>14/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture.vi en.md</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 2

**Kết quả dự án — Implemented:** Proposal và Workshop mô tả luồng event cùng trust boundary dựa trên source. Kiến trúc không gồm auto-merge, Terraform apply hoặc xác nhận health sau sửa lỗi. Việc gắn ngày/tuần là sắp xếp biên tập lại.

[← Tổng quan Worklog](../) · [Tuần 1](../1.1-week1/) · [Tuần 3 →](../1.3-week3/)
