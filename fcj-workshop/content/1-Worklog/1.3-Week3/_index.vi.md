---
title: "Nhật ký công việc Tuần 3"
date: 2026-12-13
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
**Kỳ báo cáo:** 15/10/2026 – 21/10/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Chọn dịch vụ để phân tích sự cố`

## Mục tiêu Tuần 3

Tôi muốn hiểu phần nào của quy trình xử lý sự cố cần hàng đợi, bản ghi lưu lâu dài hoặc thông báo, và đề xuất do AI tạo ra nên nằm ở đâu.

## Công việc cần thực hiện trong tuần

### Nhật ký công việc hằng ngày

<div class="worklog-table">

**Ghi chú:** Các mục hằng ngày sắp xếp hồi cứu chủ đề tôi học theo lịch thực tập. Báo cáo mô tả kết quả của nhóm. Tuần 12 giữ lại các hoạt động dự kiến từ bản cập nhật gần nhất.

<table><thead><tr>
<th scope="col">Ngày</th>
<th scope="col">Công việc</th>
<th scope="col">Ngày bắt đầu</th>
<th scope="col">Ngày hoàn tất</th>
<th scope="col">Tài liệu tham khảo</th>
</tr></thead><tbody>
<tr><td>Ngày 2</td><td>So sánh ba nhu cầu trong cùng một sự cố: dùng SQS cho thông điệp đang chờ, SNS để thông báo subscriber và DynamoDB để ghi nhận worker đã xử lý sự cố hay chưa.</td><td>15/10/2026</td><td>15/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
<tr><td>Ngày 3</td><td>Theo dõi thông tin mà hàm Python cần để đề xuất thay đổi trên GitHub. Xác định repository, revision gốc, tệp bị ảnh hưởng và phần mô tả reviewer cần đọc.</td><td>16/10/2026</td><td>16/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture</a></td></tr>
<tr><td>Ngày 4</td><td>Phác thảo một yêu cầu Amazon Bedrock nhỏ với trích đoạn lỗi liên quan và ngữ cảnh cấu hình. Xác định thông tin cần loại bỏ và cách xử lý phản hồi không có thay đổi sử dụng được.</td><td>19/10/2026</td><td>19/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
<tr><td>Ngày 5</td><td>So sánh các tệp Terraform tạo nơi lưu state với các tệp mô tả ứng dụng. Tìm hiểu vì sao ứng dụng cần backend hoạt động trước khi dùng remote state.</td><td>20/10/2026</td><td>20/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/">Terraform</a></td></tr>
<tr><td>Ngày 6</td><td>Xác định tình huống demo xoay quanh một giá trị cấu hình bị thiếu. Mô tả lỗi mong đợi, bằng chứng hỗ trợ chẩn đoán và quyết định dành cho reviewer pull request.</td><td>21/10/2026</td><td>21/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 3

Lựa chọn thiết kế hữu ích nhất là tách incident record khỏi bản sửa được đề xuất. Worker có thể ghi nhận đã thấy event trong khi nguyên nhân chưa rõ. Reviewer cần cả bằng chứng lẫn thay đổi đề xuất trước khi quyết định.

[← Tổng quan Worklog](../) · [← Tuần 2](../1.2-Week2/) · [Tuần 4 →](../1.4-Week4/)
