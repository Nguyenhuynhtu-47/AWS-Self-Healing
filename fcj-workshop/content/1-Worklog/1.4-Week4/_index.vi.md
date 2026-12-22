---
title: "Nhật ký công việc Tuần 4"
date: 2026-12-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
# Tuần 4: Project Proposal, kiến trúc serverless và thiết kế hệ thống (22/10/2026 – 28/10/2026)

### Mục tiêu Tuần 4

- Khoanh vùng nguyên nhân KeyError.
- Theo dõi chỉ số Errors và trạng thái cảnh báo.
- Đặt tiêu chí chấp nhận bản sửa.
- Liên hệ luồng sự kiện trong tài liệu với MVP và điểm cần con người review.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Đối chiếu REQUIRED_BUCKET trong Python với REQUIRED_BUKET trong ví dụ Terraform.<br>&emsp;+ Xác định chữ C bị thiếu và vị trí mã cần tra cứu khóa.<br>&emsp;+ Liên hệ công việc này với nội dung yêu cầu và phạm vi MVP, đồng thời ghi bằng chứng cần đối chiếu.</td><td>22/10/2026</td><td>22/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html">Lambda environment variables</a></td></tr>
<tr><td>6</td><td>- So sánh KeyError khi đọc cấu hình với AccessDenied khi gọi dịch vụ.<br>&emsp;+ Xác định dấu vết cho biết chương trình đã đến bước truy cập S3 hay chưa.<br>&emsp;+ Liên hệ công việc này với nội dung Demo Lambda, CloudWatch alarm và định tuyến EventBridge, đồng thời ghi bằng chứng cần đối chiếu.</td><td>23/10/2026</td><td>23/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html">CloudWatch Logs</a></td></tr>
<tr><td>2</td><td>- Giữ nguyên sự kiện và so sánh hai trường hợp đúng hoặc sai tên biến.<br>&emsp;+ Đối chiếu mã yêu cầu trong log với chỉ số Errors của đúng hàm và khoảng thời gian.<br>&emsp;+ Liên hệ công việc này với nội dung sai khác cấu hình REQUIRED_BUCKET, đồng thời ghi bằng chứng cần đối chiếu.</td><td>26/10/2026</td><td>26/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html">Lambda metrics</a></td></tr>
<tr><td>3</td><td>- Theo dõi chuỗi OK → ALARM → ALARM → OK và đánh dấu lần đổi trạng thái.<br>&emsp;+ Chọn tên cảnh báo và trạng thái ALARM để EventBridge chỉ chuyển sự kiện phù hợp đến Orchestrator.<br>&emsp;+ Liên hệ công việc này với nội dung Bedrock, đề xuất GitHub và bước con người review, đồng thời ghi bằng chứng cần đối chiếu.</td><td>27/10/2026</td><td>27/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html">CloudWatch alarm events</a></td></tr>
<tr><td>4</td><td>- Đặt tiêu chí duyệt gồm đúng tệp, đúng khóa và không lộ giá trị.<br>&emsp;+ Đề xuất gọi lại hàm với sự kiện ban đầu và kiểm tra lỗi mới.<br>&emsp;+ Liên hệ công việc này với nội dung giả định kiến trúc, chi phí và giới hạn lỗi, đồng thời ghi bằng chứng cần đối chiếu.</td><td>28/10/2026</td><td>28/10/2026</td><td><a href="https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews">GitHub PR reviews</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 4

- Tôi nhận ra rằng tên biến chứa từ BUCKET chưa đủ để kết luận S3 gặp lỗi.
- Việc đọc được biến chỉ xác nhận một bước. Tôi cần theo dõi phần còn lại của lần gọi để đánh giá kết quả.

- Tôi giải thích được luồng trong tài liệu từ tín hiệu sự cố demo đến thay đổi đề xuất để con người review.
- Ví dụ sai tên cấu hình cho thấy cần đối chiếu thiết lập ứng dụng với đầu vào Terraform.

### Tài liệu tham khảo

- [Lambda environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Lambda metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)
- [CloudWatch alarm events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html)
- [GitHub PR reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
- [Project Proposal](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md)
