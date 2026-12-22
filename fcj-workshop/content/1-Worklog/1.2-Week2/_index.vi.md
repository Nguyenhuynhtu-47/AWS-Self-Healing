---
title: "Nhật ký công việc Tuần 2"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
# Tuần 2: Mạng AWS, Amazon EC2 và triển khai máy chủ web (08/10/2026 – 14/10/2026)

### Mục tiêu Tuần 2

- Lập sơ đồ mạng cho ứng dụng web.
- Tìm hiểu cách khởi tạo EC2 và cài máy chủ web.
- Xác định cách kiểm tra dịch vụ từ bên trong máy chủ.

- Áp dụng kiến thức VPC và EC2 để phân tích đường đi của yêu cầu web, rồi so sánh vận hành máy chủ với cách xử lý theo sự kiện của dự án.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Chia dải địa chỉ mẫu 10.0.0.0&#47;16 thành các subnet không chồng lấn trong hai Availability Zone.<br>&emsp;+ Đặt bộ cân bằng tải ở subnet công khai và máy chủ ứng dụng ở subnet riêng.<br>&emsp;+ Liên hệ công việc này với nội dung Quy hoạch CIDR và route subnet public, private, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>08/10/2026</td><td>08/10/2026</td><td><a href="https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html">Amazon VPC</a></td></tr>
<tr><td>6</td><td>- Lần theo đường đi của yêu cầu từ Internet Gateway đến bộ cân bằng tải và EC2.<br>&emsp;+ So sánh Security Group có trạng thái với Network ACL cần xét cả chiều đi và về.<br>&emsp;+ Liên hệ công việc này với nội dung Security Group, network ACL và kiểm tra kết nối, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>09/10/2026</td><td>09/10/2026</td><td><a href="https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html">Security groups</a></td></tr>
<tr><td>2</td><td>- Đọc quy trình khởi tạo EC2 với Amazon Linux, loại máy, dung lượng EBS và IAM role.<br>&emsp;+ Xem cách chọn subnet và giới hạn cổng web chỉ nhận lưu lượng từ nhóm bảo mật của bộ cân bằng tải.<br>&emsp;+ Liên hệ công việc này với nội dung Instance type, AMI, EBS và user data của EC2, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>12/10/2026</td><td>12/10/2026</td><td><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html">Amazon EC2</a></td></tr>
<tr><td>3</td><td>- Phân tích kịch bản User Data cài Nginx, tạo trang thử và bật dịch vụ khi khởi động.<br>&emsp;+ Kiểm tra điều kiện để máy trong subnet riêng tải được gói cài đặt, chẳng hạn đường ra qua NAT.<br>&emsp;+ Liên hệ công việc này với nội dung Kết nối Nginx và truy cập bằng Session Manager, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>13/10/2026</td><td>13/10/2026</td><td><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html">EC2 user data</a></td></tr>
<tr><td>4</td><td>- Tìm hiểu điều kiện kết nối Session Manager gồm SSM Agent, quyền IAM và kết nối tới dịch vụ.<br>&emsp;+ Đọc cách dùng systemctl status nginx và curl localhost để kiểm tra trước khi thử từ bên ngoài.<br>&emsp;+ Liên hệ công việc này với nội dung Vòng đời EC2 so với tác vụ serverless ngắn, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>14/10/2026</td><td>14/10/2026</td><td><a href="https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html">Session Manager</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 2

- Tôi phân biệt được trạng thái EC2 đang chạy với trạng thái Nginx có thể trả nội dung.
- Khi trang web không phản hồi, tôi biết kiểm tra tiến trình, cổng lắng nghe và đường mạng theo thứ tự.

- Tôi mô tả được đường đi yêu cầu trong VPC và so sánh trách nhiệm vận hành của EC2 với Lambda.
- So sánh EC2 với Lambda giúp tôi hiểu điểm đánh đổi bảo trì đằng sau thiết kế xử lý theo sự kiện của dự án.

### Tài liệu tham khảo

- [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
