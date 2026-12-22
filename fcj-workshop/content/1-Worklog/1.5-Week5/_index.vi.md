---
title: "Nhật ký công việc Tuần 5"
date: 2026-12-13
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
**Kỳ báo cáo:** 29/10/2026 – 04/11/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Đọc quy trình xử lý bằng Python`

## Mục tiêu Tuần 5

Mục tiêu của tôi là hiểu mã Python đủ để dự đoán thành phần nào chạy tiếp với sự kiện hợp lệ và sự kiện không hợp lệ cần dừng ở đâu.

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
<tr><td>Ngày 2</td><td>Theo dõi demo handler với hai đầu vào mẫu, giữ nguyên event và chỉ thay đổi cấu hình bắt buộc. Xác định điểm đầu tiên khiến kết quả khác nhau.</td><td>29/10/2026</td><td>29/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Demo handler</a></td></tr>
<tr><td>Ngày 3</td><td>Theo dõi điểm vào của Orchestrator. So sánh alarm event hợp lệ với event thiếu phần detail và xác định các bước kiểm tra cần thực hiện trước khi gọi dịch vụ bên ngoài.</td><td>30/10/2026</td><td>30/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Orchestrator</a></td></tr>
<tr><td>Ngày 4</td><td>Theo dõi một sự cố qua bước điều phối, thu thập bằng chứng, Bedrock và chuẩn bị đề xuất. Ghi lại kết quả nào đến từ AWS và quyết định nào do mã Python đưa ra tại chỗ.</td><td>02/11/2026</td><td>02/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Orchestrator</a></td></tr>
<tr><td>Ngày 5</td><td>Đọc một pipeline test từ bước chuẩn bị đến assertion. Xác định phản hồi dịch vụ được mô phỏng và tìm assertion đảm bảo đầu vào bị từ chối không tạo yêu cầu ghi lên GitHub.</td><td>03/11/2026</td><td>03/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/tests/test_pipeline.py">Pipeline tests</a></td></tr>
<tr><td>Ngày 6</td><td>Đối chiếu yêu cầu của Tuần 4 với các test hiện có. Phân biệt hành vi fake client có thể kiểm tra với các câu hỏi về role đã triển khai và event thực sự được phân phối.</td><td>04/11/2026</td><td>04/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/tests/">Offline tests</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 5

Tôi thấy dễ đọc handler hơn khi lần theo dữ liệu truyền giữa các module. Với event bị từ chối, dấu hiệu hữu ích nhất thường là những lời gọi dịch vụ ngoài nào đã được bỏ qua. Điều này giúp tôi đọc các bài kiểm tra điều phối ở tuần sau.

[← Tổng quan Worklog](../) · [← Tuần 4](../1.4-Week4/) · [Tuần 6 →](../1.6-Week6/)
