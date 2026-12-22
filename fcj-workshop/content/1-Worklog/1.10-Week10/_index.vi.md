---
title: "Nhật ký công việc Tuần 10"
date: 2026-12-13
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---
# Tuần 10: Kiểm tra sau deploy, khôi phục phiên bản và chi phí AWS (03/12/2026 – 09/12/2026)

### Mục tiêu Tuần 10

- Xác nhận môi trường kiểm thử.
- Tìm hiểu cách quay lại phiên bản Lambda trước.
- Ước lượng chi phí và chọn thông tin cần lưu.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Sắp xếp các bước xác nhận tài khoản, Region, backend và phạm vi đã duyệt.<br>&emsp;+ Đánh dấu trường hợp sai tài khoản là lý do dừng trước khi thay đổi tài nguyên.</td><td>03/12/2026</td><td>03/12/2026</td><td><a href="https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html">STS GetCallerIdentity</a></td></tr>
<tr><td>6</td><td>- Tìm hiểu cách phát hành phiên bản Lambda và trỏ alias thử nghiệm đến phiên bản mới.<br>&emsp;+ Nếu kiểm thử thất bại, xem cách chuyển alias về phiên bản trước và xác nhận bên gọi dùng alias đó.</td><td>04/12/2026</td><td>04/12/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/configuration-aliases.html">Lambda aliases</a></td></tr>
<tr><td>2</td><td>- Đối chiếu mô hình dự kiến sử dụng, Region và quyền gọi mô hình.<br>&emsp;+ Xác định kho GitHub đích và quyền tạo PR cần kiểm tra trước buổi thử.</td><td>07/12/2026</td><td>07/12/2026</td><td><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html">Bedrock Converse API</a></td></tr>
<tr><td>3</td><td>- So sánh chi phí EC2, EBS, NAT Gateway, ALB và RDS với số lần gọi Lambda và Bedrock.<br>&emsp;+ Tìm hiểu cảnh báo AWS Budgets và cách rà soát tài nguyên còn tính phí sau khi dừng thử nghiệm.</td><td>08/12/2026</td><td>08/12/2026</td><td><a href="https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html">AWS Budgets</a></td></tr>
<tr><td>4</td><td>- Phác thảo phiếu theo dõi một lần thử gồm thời điểm, trạng thái ban đầu và mã yêu cầu.<br>&emsp;+ Chừa chỗ ghi kết quả Bedrock, đường dẫn PR và dấu hiệu xử lý trùng.</td><td>09/12/2026</td><td>09/12/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html">CloudWatch alarm events</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 10

- Tôi biết cần ghi trạng thái ban đầu để giải thích vì sao cảnh báo có hoặc không đổi trạng thái.
- Tôi có thể nối các bước của một lần thử bằng thời gian, mã sự cố và mã yêu cầu tương ứng.

### Tài liệu tham khảo

- [STS GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)
- [Lambda aliases](https://docs.aws.amazon.com/lambda/latest/dg/configuration-aliases.html)
- [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [CloudWatch alarm events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html)
