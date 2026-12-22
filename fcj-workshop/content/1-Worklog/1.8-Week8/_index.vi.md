---
title: "Nhật ký công việc Tuần 8"
date: 2026-12-13
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---
# Tuần 8: Quy trình triển khai và kiểm tra tích hợp dịch vụ (19/11/2026 – 25/11/2026)

### Mục tiêu Tuần 8

- Phân biệt validate, plan và apply.
- Xác định dấu hiệu kết nối giữa các dịch vụ.
- Khoanh vùng tài nguyên cần dọn dẹp.
- Tìm hiểu trình tự triển khai trong tài liệu và bằng chứng cần kiểm tra.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Đọc cách đóng gói riêng Demo Lambda và Orchestrator cùng các thư viện Python.<br>&emsp;+ Kiểm tra vị trí tệp handler trong ZIP, sau đó sắp xếp các bước terraform init, fmt và validate.<br>&emsp;+ Liên hệ công việc này với nội dung điều kiện AWS identity, Region và runtime, đồng thời ghi bằng chứng cần đối chiếu.</td><td>19/11/2026</td><td>19/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/python-package.html">Lambda ZIP deployment</a></td></tr>
<tr><td>6</td><td>- Đọc ký hiệu tạo mới, cập nhật, thay thế và xóa trong kế hoạch mẫu.<br>&emsp;+ Ưu tiên xem tài nguyên lưu dữ liệu và những quyền IAM bị thay đổi.<br>&emsp;+ Liên hệ công việc này với nội dung đóng gói mã nguồn Lambda và dependency, đồng thời ghi bằng chứng cần đối chiếu.</td><td>20/11/2026</td><td>20/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/plan">Terraform plan</a></td></tr>
<tr><td>2</td><td>- Tìm hiểu cách lưu kế hoạch bằng terraform plan -out=tfplan và triển khai bản đã duyệt bằng terraform apply tfplan.<br>&emsp;+ Đối chiếu tên hàm, vai trò IAM và biến môi trường với kết quả mong đợi.<br>&emsp;+ Liên hệ công việc này với nội dung Terraform fmt, validate, plan và review, đồng thời ghi bằng chứng cần đối chiếu.</td><td>23/11/2026</td><td>23/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/apply">Terraform apply</a></td></tr>
<tr><td>3</td><td>- Theo dõi mối liên hệ giữa tên hàm, cảnh báo và đích của quy tắc.<br>&emsp;+ Chọn bằng chứng cần xem để biết Orchestrator đã được gọi.<br>&emsp;+ Liên hệ công việc này với nội dung kiểm tra Lambda, alarm, rule và tài nguyên dữ liệu, đồng thời ghi bằng chứng cần đối chiếu.</td><td>24/11/2026</td><td>24/11/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html">CloudWatch alarm events</a></td></tr>
<tr><td>4</td><td>- Phân loại tài nguyên ứng dụng và bucket trạng thái dùng chung.<br>&emsp;+ Đối chiếu phạm vi dự kiến xóa với danh sách tài nguyên cần giữ.<br>&emsp;+ Liên hệ công việc này với nội dung phụ thuộc cleanup và vòng đời tài nguyên, đồng thời ghi bằng chứng cần đối chiếu.</td><td>25/11/2026</td><td>25/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/destroy">Terraform destroy</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 8

- Tôi biết cách đọc thay đổi từng tài nguyên trước khi nhìn vào tổng số.
- Để đánh giá kết nối giữa các dịch vụ, tôi cần đối chiếu thời điểm chuyển cảnh báo với lần gọi hàm đích.

- Tôi trình bày được trình tự đóng gói, xác thực Terraform, review plan và kiểm tra sau triển khai trong tài liệu.
- Tôi phân biệt việc tìm hiểu quy trình với bằng chứng trực tiếp triển khai trên tài khoản AWS.

### Tài liệu tham khảo

- [Lambda ZIP deployment](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
- [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply)
- [CloudWatch alarm events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html)
- [Terraform destroy](https://developer.hashicorp.com/terraform/cli/commands/destroy)
- [Project deployment guide](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/deployment.md)
