---
title: "Nhật ký công việc Tuần 6"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
**Kỳ báo cáo:** 05/11/2026 – 11/11/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Sự kiện trùng lặp và lỗi phân phối`

## Mục tiêu Tuần 6

Tôi muốn hiểu điều gì xảy ra khi cùng một cảnh báo được gửi hai lần và cách xác định nguyên nhân khi quy trình dừng trước khi tạo pull request.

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
<tr><td>Ngày 2</td><td>Kiểm tra định nghĩa alarm gồm metric, function dimension, threshold và thiết lập evaluation. Giải thích vì sao chọn sai function dimension có thể khiến lỗi demo không được phát hiện.</td><td>05/11/2026</td><td>05/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/">Terraform</a></td></tr>
<tr><td>Ngày 3</td><td>Đối chiếu rule pattern, target và quyền gọi với các bài kiểm tra hạ tầng. Theo dõi event khớp và event từ alarm không liên quan qua các bước này.</td><td>06/11/2026</td><td>06/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/tests/test_infrastructure_contract.py">Infrastructure tests</a></td></tr>
<tr><td>Ngày 4</td><td>Đọc logic điều phối khi hai worker xử lý cùng một sự cố. Xác định thao tác DynamoDB quyết định worker nào được tiếp tục và thông tin lần retry sau cần có.</td><td>09/11/2026</td><td>09/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/orchestrator/coordination.py">Coordination</a></td></tr>
<tr><td>Ngày 5</td><td>So sánh lỗi khi phân phối event đến Lambda với lỗi bên trong một lần gọi bất đồng bộ mà Lambda đã nhận. Xác định khi nào cần kiểm tra dead-letter queue của EventBridge và khi nào cần kiểm tra failure destination của Lambda.</td><td>10/11/2026</td><td>10/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/troubleshooting.md">Troubleshooting</a></td></tr>
<tr><td>Ngày 6</td><td>Sắp xếp việc xử lý sự cố theo hành động cuối cùng đã xác nhận. Kiểm tra lịch sử alarm, phân phối, lần gọi và incident record trước khi quyết định phát lại event có thể gây xử lý trùng hay không.</td><td>11/11/2026</td><td>11/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">Handover</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 6

Tôi học cách kiểm tra Lambda đã nhận event hay chưa trước khi tìm exception Python. Tôi cũng hiểu vì sao retry phải tra incident record. Lần thử trước có thể đã đến GitHub dù bên gọi không nhận được phản hồi.

[← Tổng quan Worklog](../) · [← Tuần 5](../1.5-Week5/) · [Tuần 7 →](../1.7-Week7/)
