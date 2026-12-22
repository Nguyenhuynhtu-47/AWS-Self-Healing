---
title: "Nhật ký công việc Tuần 6"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
# Tuần 6: Phân biệt lỗi chuyển sự kiện và lỗi thực thi (05/11/2026 – 11/11/2026)

### Mục tiêu Tuần 6

- Xác định bước cuối cùng đã thành công.
- Phân tích hai lần xử lý cùng sự cố.
- Chọn nơi kiểm tra trước khi thử lại.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Đọc tên hàm và khoảng đánh giá trong cấu hình cảnh báo.<br>&emsp;+ Đối chiếu thời điểm lỗi với dữ liệu của đúng hàm demo.</td><td>05/11/2026</td><td>05/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html">Lambda metrics</a></td></tr>
<tr><td>6</td><td>- Theo dõi trường hợp quy tắc khớp nhưng EventBridge không giao được sự kiện.<br>&emsp;+ Tìm mã lỗi và thông tin đích trong thông điệp của hàng đợi lỗi nếu được cấu hình.</td><td>06/11/2026</td><td>06/11/2026</td><td><a href="https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html">EventBridge DLQ</a></td></tr>
<tr><td>2</td><td>- Đặt tình huống hai lần xử lý cùng đọc một mã sự cố.<br>&emsp;+ Tìm điều kiện ghi giúp chỉ một tiến trình nhận quyền xử lý trong khoảng thời gian quy định.</td><td>09/11/2026</td><td>09/11/2026</td><td><a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html">DynamoDB condition expressions</a></td></tr>
<tr><td>3</td><td>- Xem trường hợp Lambda đã nhận sự kiện rồi handler phát sinh ngoại lệ.<br>&emsp;+ So sánh lần thử lại của Lambda với lần giao lại do EventBridge thực hiện.</td><td>10/11/2026</td><td>10/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html">Lambda asynchronous retries</a></td></tr>
<tr><td>4</td><td>- Lập thứ tự kiểm tra trước khi phát lại sự kiện.<br>&emsp;+ Đối chiếu bản ghi DynamoDB, nhánh GitHub và PR đã mở cho cùng sự cố.</td><td>11/11/2026</td><td>11/11/2026</td><td><a href="https://docs.github.com/en/rest/pulls/pulls">GitHub Pull Requests API</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 6

- Câu hỏi đầu tiên của tôi khi thiếu PR là Lambda đã nhận sự kiện chưa.
- Tôi biết tìm dấu vết ở hàng đợi lỗi của EventBridge hoặc nhật ký thực thi Lambda tùy câu trả lời.

### Tài liệu tham khảo

- [Lambda metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)
- [EventBridge DLQ](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html)
- [DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [Lambda asynchronous retries](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)
- [GitHub Pull Requests API](https://docs.github.com/en/rest/pulls/pulls)
