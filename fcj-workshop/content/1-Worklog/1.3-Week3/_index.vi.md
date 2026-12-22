---
title: "Nhật ký công việc Tuần 3"
date: 2026-12-13
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
# Tuần 3: Cân bằng tải, lưu trữ, cơ sở dữ liệu và giám sát (15/10/2026 – 21/10/2026)

### Mục tiêu Tuần 3

- Theo dõi HTTP qua Application Load Balancer (ALB).
- Chọn nơi lưu tệp và dữ liệu quan hệ.
- Đọc chỉ số để khoanh vùng lỗi ứng dụng.

- So sánh các lựa chọn lưu trữ, cơ sở dữ liệu được quản lý và liên hệ tín hiệu giám sát với việc điều tra sự cố.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Tìm hiểu listener, quy tắc chuyển tiếp và target group chứa EC2.<br>&emsp;+ So sánh đường dẫn kiểm tra sức khỏe, cổng đích và mã HTTP mong đợi với phản hồi của máy chủ.<br>&emsp;+ Liên hệ công việc này với nội dung Listener, target group và health check ALB, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>15/10/2026</td><td>15/10/2026</td><td><a href="https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html">ALB health checks</a></td></tr>
<tr><td>6</td><td>- Phân tích hai tình huống ALB trả 502 khi nhận phản hồi không hợp lệ và 504 khi chờ quá lâu.<br>&emsp;+ Đối chiếu log ứng dụng và thời gian phản hồi trước khi đề xuất chỉnh timeout.<br>&emsp;+ Liên hệ công việc này với nội dung Dấu hiệu HTTP 502/504 và bằng chứng chẩn đoán, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>16/10/2026</td><td>16/10/2026</td><td><a href="https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html">ALB troubleshooting</a></td></tr>
<tr><td>2</td><td>- Dùng ví dụ ứng dụng lưu ảnh để so sánh đối tượng S3 với ổ EBS gắn vào EC2.<br>&emsp;+ Tìm hiểu Block Public Access, mã hóa và lưu phiên bản khi ghi đè nhầm tệp.<br>&emsp;+ Liên hệ công việc này với nội dung Policy, mã hóa, versioning và quyền công khai S3, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>19/10/2026</td><td>19/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html">Amazon S3</a></td></tr>
<tr><td>3</td><td>- Phác thảo cách ứng dụng trên EC2 kết nối RDS for MySQL qua endpoint và cổng 3306.<br>&emsp;+ Xem cách giới hạn nguồn kết nối bằng Security Group và tách lỗi mạng khỏi lỗi đăng nhập.<br>&emsp;+ Liên hệ công việc này với nội dung Dữ liệu quan hệ RDS và kiểu truy cập DynamoDB, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>20/10/2026</td><td>20/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html">RDS for MySQL</a></td></tr>
<tr><td>4</td><td>- So sánh yêu cầu web cần trả kết quả ngay với tác vụ xử lý ảnh có thể chờ.<br>&emsp;+ Phân biệt hàng đợi SQS, thông báo SNS và vai trò của Lambda khi chuyển sang xử lý sự kiện.<br>&emsp;+ Liên hệ công việc này với nội dung CloudWatch alarm, SNS, SQS và vai trò Parameter Store, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>21/10/2026</td><td>21/10/2026</td><td><a href="https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html">Amazon SNS and SQS</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 3

- Tôi giải thích được cách một yêu cầu đi qua ALB đến EC2, cách ứng dụng đọc dữ liệu từ RDS và lấy tệp từ S3.
- Tôi biết chọn điểm kiểm tra đầu tiên dựa trên mã HTTP và tình trạng của từng máy đích.

- Tôi liên hệ được health check ALB và tín hiệu CloudWatch với bước điều tra, đồng thời so sánh các kiểu dịch vụ dữ liệu phổ biến.
- Tôi chọn cách tiếp cận S3, RDS hoặc DynamoDB theo loại dữ liệu và kiểu truy cập thay vì chỉ dựa vào mức độ quen thuộc.

### Tài liệu tham khảo

- [ALB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [ALB troubleshooting](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [RDS for MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html)
- [Amazon SNS and SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)
- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
