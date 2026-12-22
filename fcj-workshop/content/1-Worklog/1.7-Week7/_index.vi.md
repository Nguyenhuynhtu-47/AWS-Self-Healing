---
title: "Nhật ký công việc Tuần 7"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
**Kỳ báo cáo:** 12/11/2026 – 18/11/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Chuẩn bị Terraform state và quyền truy cập`

## Mục tiêu Tuần 7

Tôi tập trung vào các điều kiện cần có để triển khai lặp lại được. Tôi muốn biết Terraform lưu trạng thái tài nguyên ở đâu và nhận ra kế hoạch đang nhắm sai môi trường như thế nào.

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
<tr><td>Ngày 2</td><td>Đọc riêng thư mục bootstrap với cấu hình ứng dụng. Xác định tài nguyên dự kiến dùng để lưu state và giải thích vì sao chúng có thể cần tồn tại lâu hơn một lần chạy workshop.</td><td>12/11/2026</td><td>12/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/bootstrap/">Bootstrap</a></td></tr>
<tr><td>Ngày 3</td><td>Rà soát vị trí backend, state key, versioning và cơ chế locking. So sánh rủi ro khi hai người cùng ghi state với rủi ro chọn nhầm tệp state.</td><td>13/11/2026</td><td>13/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/deployment.md">Deployment</a></td></tr>
<tr><td>Ngày 4</td><td>Nhóm quyền theo vai trò. So sánh quyền deployment identity cần để tạo tài nguyên với quyền Orchestrator cần để đọc bằng chứng và điều phối sự cố.</td><td>16/11/2026</td><td>16/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/">Terraform</a></td></tr>
<tr><td>Ngày 5</td><td>Theo dõi tham chiếu Terraform giữa function, IAM role, alarm, rule, queue và coordination table. Đánh dấu tài nguyên nào cần ID của tài nguyên khác trước khi hoàn tất cấu hình.</td><td>17/11/2026</td><td>17/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/">Terraform</a></td></tr>
<tr><td>Ngày 6</td><td>Rà soát tài khoản đích, Region, chi phí dự kiến và người phụ trách dọn dẹp. Xác định các thao tác thay thế hoặc xóa bất ngờ cần khiến việc rà soát triển khai tạm dừng.</td><td>18/11/2026</td><td>18/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">Readiness</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 7

Tôi hiểu vì sao vị trí backend cần nằm cùng checklist với tài khoản và Region. Nếu plan cho thấy mọi tài nguyên hiện có đều cần tạo lại, tôi sẽ kiểm tra state đang được chọn trước khi tiếp tục.

[← Tổng quan Worklog](../) · [← Tuần 6](../1.6-Week6/) · [Tuần 8 →](../1.8-Week8/)
