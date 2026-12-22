---
title: "Nhật ký công việc Tuần 2"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
**Kỳ báo cáo:** 08/10/2026 – 14/10/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Từ lỗi Lambda đến cảnh báo`

## Mục tiêu Tuần 2

Tôi muốn theo dõi một lần gọi hàm thất bại qua hệ thống giám sát và lý giải vì sao lỗi xuất hiện trong log nhưng có thể không đến được Orchestrator.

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
<tr><td>Ngày 2</td><td>Theo dõi Python handler từ điểm bắt đầu đến exception. So sánh giá trị cấu hình bị thiếu trong lúc chạy với cấu hình handler sai khiến đoạn mã dự kiến không được thực thi.</td><td>08/10/2026</td><td>08/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/welcome.html">AWS Lambda</a></td></tr>
<tr><td>Ngày 3</td><td>So sánh thông tin mà một dòng log, metric Errors và alarm cung cấp. Xem xét evaluation period và threshold ảnh hưởng thế nào đến một lần gọi hàm thất bại.</td><td>09/10/2026</td><td>09/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html">CloudWatch</a></td></tr>
<tr><td>Ngày 4</td><td>Kiểm tra event đổi trạng thái alarm. Tìm source, loại event, định danh alarm và trạng thái mới, rồi xác định các trường rule cần khớp để chọn alarm demo.</td><td>12/10/2026</td><td>12/10/2026</td><td><a href="https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html">EventBridge</a></td></tr>
<tr><td>Ngày 5</td><td>Phân biệt quyền cho EventBridge gọi target với quyền của target để đọc log. Dự đoán phần nào của workflow sẽ dừng nếu thiếu một trong hai quyền.</td><td>13/10/2026</td><td>13/10/2026</td><td><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html">AWS IAM</a></td></tr>
<tr><td>Ngày 6</td><td>Phác thảo luồng từ hàm demo đến Orchestrator. Đánh dấu lúc metric trở thành thay đổi trạng thái alarm và lúc rule chuyển event đến target.</td><td>14/10/2026</td><td>14/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 2

Tôi có thể giải thích vì sao số exception và số lần chuyển trạng thái alarm có thể khác nhau. Nếu lỗi tiếp tục nhưng alarm vẫn ở trạng thái ALARM, tôi sẽ kiểm tra lịch sử trạng thái trước khi điều tra thông báo bị thiếu.

[← Tổng quan Worklog](../) · [← Tuần 1](../1.1-Week1/) · [Tuần 3 →](../1.3-Week3/)
