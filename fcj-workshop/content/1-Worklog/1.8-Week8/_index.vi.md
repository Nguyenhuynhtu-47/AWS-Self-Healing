---
title: "Nhật ký công việc Tuần 8"
date: 2026-12-13
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---
**Kỳ báo cáo:** 19/11/2026 – 25/11/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Đọc kế hoạch triển khai và kiểm tra tài nguyên`

## Mục tiêu Tuần 8

Tôi muốn hiểu trình tự triển khai workshop từ bước kiểm tra danh tính đầu tiên đến dọn dẹp, đồng thời xác định bằng chứng cần lưu ở mỗi bước.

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
<tr><td>Ngày 2</td><td>Rà soát điều kiện bắt đầu triển khai. Đối chiếu tài khoản, Region và phạm vi dự kiến đã được duyệt với thao tác đề xuất, đồng thời xác định ai có quyền cho phép thay đổi.</td><td>19/11/2026</td><td>19/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">Readiness</a></td></tr>
<tr><td>Ngày 3</td><td>Đi qua hướng dẫn bootstrap theo đúng thứ tự. Xác định các giá trị backend ứng dụng cần và cách xử lý khi state store đã tồn tại.</td><td>20/11/2026</td><td>20/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/bootstrap/">Bootstrap</a></td></tr>
<tr><td>Ngày 4</td><td>So sánh Terraform plan với phần tóm tắt apply tương ứng trong tài liệu bàn giao. Tìm số lượng tài nguyên, thao tác thay thế bất ngờ hoặc thao tác kết thúc bằng lỗi.</td><td>23/11/2026</td><td>23/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">Handover</a></td></tr>
<tr><td>Ngày 5</td><td>Chuẩn bị kiểm tra cho demo Lambda, alarm, rule target, queue và DynamoDB table. Với mỗi mục, phân biệt việc tài nguyên tồn tại với bằng chứng cho thấy nó xử lý được event.</td><td>24/11/2026</td><td>24/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/testing.md">Verification</a></td></tr>
<tr><td>Ngày 6</td><td>Tìm hiểu trình tự dọn dẹp. Phân biệt tài nguyên workshop với nơi lưu state dùng chung và xác định bản ghi cần kiểm tra để tìm tài nguyên còn sót sau teardown.</td><td>25/11/2026</td><td>25/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/cleanup.md">Cleanup</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 8

Tôi học cách đọc một lượt triển khai theo từng giai đoạn. Plan mô tả thay đổi dự kiến, output apply ghi lại Terraform đã thử làm gì, còn event có kiểm soát cho thấy các thành phần có phối hợp hay không. Tôi sẽ lưu riêng các bản ghi này để xử lý sự cố.

[← Tổng quan Worklog](../) · [← Tuần 7](../1.7-Week7/) · [Tuần 9 →](../1.9-Week9/)
