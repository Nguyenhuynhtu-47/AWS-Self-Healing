---
title: "Nhật ký công việc Tuần 5"
date: 2026-12-13
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
# Tuần 5: Python, phân tích sự cố và Amazon Bedrock (29/10/2026 – 04/11/2026)

### Mục tiêu Tuần 5

- Theo dõi dữ liệu qua từng mô-đun.
- Tìm điểm dừng khi thiếu dữ liệu.
- Đọc kiểm thử cho phản hồi Bedrock.
- Theo dõi cách bằng chứng sự cố có giới hạn được xác thực trước khi dùng cho đề xuất sửa lỗi.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- So sánh hàm demo và hàm điều phối theo đầu vào và kết quả mong đợi.<br>&emsp;+ Đánh dấu nơi phát sinh lỗi và nơi bắt đầu phân tích sự cố.<br>&emsp;+ Liên hệ công việc này với nội dung phân tích EventBridge và ngữ cảnh sự cố, đồng thời ghi bằng chứng cần đối chiếu.</td><td>29/10/2026</td><td>29/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html">Lambda environment variables</a></td></tr>
<tr><td>6</td><td>- Đọc handler với một sự kiện đủ trường và một sự kiện thiếu detail.<br>&emsp;+ Xác định dữ liệu cần kiểm tra trước khi truy vấn nhật ký.<br>&emsp;+ Liên hệ công việc này với nội dung giới hạn bằng chứng CloudWatch và ngữ cảnh repository, đồng thời ghi bằng chứng cần đối chiếu.</td><td>30/10/2026</td><td>30/10/2026</td><td><a href="https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html">EventBridge event patterns</a></td></tr>
<tr><td>2</td><td>- Chọn khoảng thời gian tìm log quanh lúc cảnh báo đổi trạng thái.<br>&emsp;+ Xem cách giới hạn số dòng và giữ phần ngoại lệ liên quan đến hàm demo.<br>&emsp;+ Liên hệ công việc này với nội dung yêu cầu Bedrock Converse và prompt có trọng tâm, đồng thời ghi bằng chứng cần đối chiếu.</td><td>02/11/2026</td><td>02/11/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html">CloudWatch Logs</a></td></tr>
<tr><td>3</td><td>- Đọc mẫu phản hồi JSON và tách phần giải thích, bằng chứng, bản sửa và cách thử.<br>&emsp;+ Xét trường hợp JSON hợp lệ nhưng thiếu tệp cần sửa.<br>&emsp;+ Liên hệ công việc này với nội dung phân tích phản hồi có cấu trúc và đầu ra không hợp lệ, đồng thời ghi bằng chứng cần đối chiếu.</td><td>03/11/2026</td><td>03/11/2026</td><td><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html">Bedrock Converse API</a></td></tr>
<tr><td>4</td><td>- Đọc kiểm thử luồng xử lý với phản hồi mô phỏng.<br>&emsp;+ Tìm điều kiện xác nhận GitHub chưa nhận yêu cầu ghi khi bản sửa bị từ chối.<br>&emsp;+ Liên hệ công việc này với nội dung chuyển từ gợi ý mô hình sang xác thực bản vá, đồng thời ghi bằng chứng cần đối chiếu.</td><td>04/11/2026</td><td>04/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html">Testing Lambda functions</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 5

- Tôi biết cách lần ngược từ một PR chưa được tạo về bước kiểm tra đầu vào hoặc phản hồi mô hình.
- Tôi hiểu vì sao kiểm thử cần xác nhận cả những lời gọi dịch vụ phải được bỏ qua.

- Tôi lần theo cách Orchestrator xác thực sự kiện và thu thập bằng chứng có giới hạn trước khi phân tích bằng mô hình.
- Tôi phân biệt được giải thích do mô hình đề xuất với khuyến nghị đã xác thực để chuyển sang bước tiếp theo.

### Tài liệu tham khảo

- [Lambda environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html)
- [EventBridge event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [Testing Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html)
- [Orchestrator handler](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py)
