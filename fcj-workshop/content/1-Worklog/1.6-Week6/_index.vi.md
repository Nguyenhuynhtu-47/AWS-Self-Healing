---
title: "Nhật ký công việc Tuần 6"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
# Tuần 6: Tích hợp GitHub, bảo mật và xử lý sự kiện tin cậy (05/11/2026 – 11/11/2026)

### Mục tiêu Tuần 6

- Xác định bước cuối cùng đã thành công.
- Phân tích hai lần xử lý cùng sự cố.
- Chọn nơi kiểm tra trước khi thử lại.
- Tìm hiểu cách kiểm tra bảo mật và idempotency giới hạn đề xuất, hỗ trợ retry an toàn.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Đọc tên hàm và khoảng đánh giá trong cấu hình cảnh báo.<br>&emsp;+ Đối chiếu thời điểm lỗi với dữ liệu của đúng hàm demo.<br>&emsp;+ Liên hệ công việc này với nội dung vòng đời branch, commit và pull request, đồng thời ghi bằng chứng cần đối chiếu.</td><td>05/11/2026</td><td>05/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html">Lambda metrics</a></td></tr>
<tr><td>6</td><td>- Theo dõi trường hợp quy tắc khớp nhưng EventBridge không giao được sự kiện.<br>&emsp;+ Tìm mã lỗi và thông tin đích trong thông điệp của hàng đợi lỗi nếu được cấu hình.<br>&emsp;+ Liên hệ công việc này với nội dung kiểm tra phản hồi, bản vá và đường dẫn được phép, đồng thời ghi bằng chứng cần đối chiếu.</td><td>06/11/2026</td><td>06/11/2026</td><td><a href="https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html">EventBridge DLQ</a></td></tr>
<tr><td>2</td><td>- Đặt tình huống hai lần xử lý cùng đọc một mã sự cố.<br>&emsp;+ Tìm điều kiện ghi giúp chỉ một tiến trình nhận quyền xử lý trong khoảng thời gian quy định.<br>&emsp;+ Liên hệ công việc này với nội dung che dữ liệu và nội dung không đáng tin cậy, đồng thời ghi bằng chứng cần đối chiếu.</td><td>09/11/2026</td><td>09/11/2026</td><td><a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html">DynamoDB condition expressions</a></td></tr>
<tr><td>3</td><td>- Xem trường hợp Lambda đã nhận sự kiện rồi handler phát sinh ngoại lệ.<br>&emsp;+ So sánh lần thử lại của Lambda với lần giao lại do EventBridge thực hiện.<br>&emsp;+ Liên hệ công việc này với nội dung điều phối DynamoDB có điều kiện và xử lý trùng, đồng thời ghi bằng chứng cần đối chiếu.</td><td>10/11/2026</td><td>10/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html">Lambda asynchronous retries</a></td></tr>
<tr><td>4</td><td>- Lập thứ tự kiểm tra trước khi phát lại sự kiện.<br>&emsp;+ Đối chiếu bản ghi DynamoDB, nhánh GitHub và PR đã mở cho cùng sự cố.<br>&emsp;+ Liên hệ công việc này với nội dung nhánh lỗi retry, timeout và dead-letter, đồng thời ghi bằng chứng cần đối chiếu.</td><td>11/11/2026</td><td>11/11/2026</td><td><a href="https://docs.github.com/en/rest/pulls/pulls">GitHub Pull Requests API</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 6

- Câu hỏi đầu tiên của tôi khi thiếu PR là Lambda đã nhận sự kiện chưa.
- Tôi biết tìm dấu vết ở hàng đợi lỗi của EventBridge hoặc nhật ký thực thi Lambda tùy câu trả lời.

- Tôi mô tả được cách giới hạn bản sửa vào tệp cho phép và loại bỏ dữ liệu nhạy cảm khỏi bằng chứng.
- Tôi hiểu retry cần cơ chế phối hợp để tránh xử lý trùng, còn pull request vẫn cần con người review.

### Tài liệu tham khảo

- [Lambda metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)
- [EventBridge DLQ](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html)
- [DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [Lambda asynchronous retries](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)
- [GitHub Pull Requests API](https://docs.github.com/en/rest/pulls/pulls)
- [Patch validation module](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/orchestrator/patch_validation.py)
