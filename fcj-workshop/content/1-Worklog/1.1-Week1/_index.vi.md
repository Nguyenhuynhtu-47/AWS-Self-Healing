---
title: "Nhật ký công việc Tuần 1"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
# Tuần 1: Nền tảng AWS, điện toán đám mây và định hướng dự án (01/10/2026 – 07/10/2026)

### Mục tiêu Tuần 1

- Xác định tài khoản và Region.
- Tìm hiểu MFA và nguyên tắc quyền tối thiểu.
- So sánh cách vận hành EC2 và Lambda.

- Liên hệ kiến thức AWS nền tảng với proposal và xác định dịch vụ cần tìm hiểu sâu hơn.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Đặt tình huống hai người cùng tìm một hàm nhưng thấy danh sách khác nhau.<br>&emsp;+ Đối chiếu Region trên Console và phân biệt Region với Availability Zone.<br>&emsp;+ Liên hệ công việc này với nội dung Ranh giới trách nhiệm IaaS, PaaS và SaaS, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>01/10/2026</td><td>01/10/2026</td><td><a href="https://aws.amazon.com/about-aws/global-infrastructure/">AWS Global Infrastructure</a></td></tr>
<tr><td>6</td><td>- Đọc kết quả mẫu của aws sts get-caller-identity.<br>&emsp;+ Tìm trường Account và Arn để đối chiếu danh tính CLI với phiên Console.<br>&emsp;+ Liên hệ công việc này với nội dung Region, Availability Zone và khả năng thấy tài nguyên, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>02/10/2026</td><td>02/10/2026</td><td><a href="https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html">STS GetCallerIdentity</a></td></tr>
<tr><td>2</td><td>- Tìm hiểu MFA cho tài khoản và cách giới hạn quyền theo công việc.<br>&emsp;+ So sánh quyền của người triển khai với quyền đọc nhật ký của ứng dụng.<br>&emsp;+ Liên hệ công việc này với nội dung Nhóm dịch vụ AWS và bản đồ công nghệ dự án, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>05/10/2026</td><td>05/10/2026</td><td><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html">IAM best practices</a></td></tr>
<tr><td>3</td><td>- Theo dõi một lần gọi hàm từ người gửi đến mã Python.<br>&emsp;+ Xác định khi nào Lambda sử dụng vai trò thực thi để truy cập dịch vụ khác.<br>&emsp;+ Liên hệ công việc này với nội dung Bài toán proposal và khác biệt giữa phát hiện với thay đổi, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>06/10/2026</td><td>06/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html">Lambda execution roles</a></td></tr>
<tr><td>4</td><td>- So sánh máy chủ EC2 chạy ứng dụng web với Lambda xử lý sự kiện.<br>&emsp;+ Xác định bên chịu trách nhiệm cập nhật hệ điều hành, cấu hình ứng dụng và theo dõi chi phí.<br>&emsp;+ Liên hệ công việc này với nội dung MFA, quyền tối thiểu, danh tính CLI và ngân sách, đồng thời ghi câu hỏi thiết kế hoặc kiểm tra liên quan.</td><td>07/10/2026</td><td>07/10/2026</td><td><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html">Amazon EC2</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 1

- Khi thiếu một hàm trong danh sách, tôi kiểm tra tài khoản và Region trước khi xem chính sách IAM.
- Tôi phân biệt được ba nguồn gây nhầm lẫn khi đọc mã là dữ liệu đầu vào, cấu hình hàm và quyền thực thi.

- Tôi giải thích được ảnh hưởng của tài khoản, Region và danh tính IAM đến quyền truy cập, đồng thời xác định lộ trình học cho dự án.
- Tôi liên hệ kiến thức AWS nền tảng với các dịch vụ của dự án cần tìm hiểu tiếp.

### Tài liệu tham khảo

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [STS GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Project Proposal](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md)
