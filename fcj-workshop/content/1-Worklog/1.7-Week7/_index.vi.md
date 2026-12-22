---
title: "Nhật ký công việc Tuần 7"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
# Tuần 7: Hạ tầng Terraform, state và bảo mật AWS (12/11/2026 – 18/11/2026)

### Mục tiêu Tuần 7

- Phân biệt hạ tầng lưu trạng thái với ứng dụng.
- Nhận biết rủi ro chọn nhầm backend.
- Đối chiếu quyền với thao tác thực tế.
- Liên hệ định nghĩa hạ tầng và quyền với kiến trúc cùng điều kiện triển khai trong tài liệu.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Đọc riêng phần bootstrap và cấu hình ứng dụng.<br>&emsp;+ Tìm tên bucket, khóa đối tượng và Region mà backend S3 cần sử dụng.<br>&emsp;+ Liên hệ công việc này với nội dung cấu trúc bootstrap và application stack, đồng thời ghi bằng chứng cần đối chiếu.</td><td>12/11/2026</td><td>12/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/language/backend/s3">Terraform S3 backend</a></td></tr>
<tr><td>6</td><td>- So sánh hai rủi ro ghi đồng thời và ghi nhầm phiên bản.<br>&emsp;+ Tìm hiểu vai trò của use_lockfile và khả năng khôi phục phiên bản đối tượng trên S3.<br>&emsp;+ Liên hệ công việc này với nội dung biến HCL, tài nguyên và phụ thuộc, đồng thời ghi bằng chứng cần đối chiếu.</td><td>13/11/2026</td><td>13/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/language/backend/s3">Terraform S3 backend</a></td></tr>
<tr><td>2</td><td>- Theo dõi đường dẫn tham số từ cấu hình đến nơi cần đọc thông tin xác thực GitHub.<br>&emsp;+ Phân biệt tên tham số với giá trị SecureString cần bảo vệ.<br>&emsp;+ Liên hệ công việc này với nội dung Terraform state và giả định backend, đồng thời ghi bằng chứng cần đối chiếu.</td><td>16/11/2026</td><td>16/11/2026</td><td><a href="https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html">SSM Parameter Store</a></td></tr>
<tr><td>3</td><td>- Lập danh sách quyền theo người triển khai, Lambda demo và Orchestrator.<br>&emsp;+ Đối chiếu thao tác đọc log, truy cập tham số và ghi trạng thái với từng vai trò.<br>&emsp;+ Liên hệ công việc này với nội dung role Lambda và quyền tối thiểu, đồng thời ghi bằng chứng cần đối chiếu.</td><td>17/11/2026</td><td>17/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html">Lambda execution roles</a></td></tr>
<tr><td>4</td><td>- Đọc tình huống Terraform đề xuất tạo lại nhiều tài nguyên đã tồn tại.<br>&emsp;+ Kiểm tra tài khoản, Region và khóa trạng thái trước khi cân nhắc áp dụng.<br>&emsp;+ Liên hệ công việc này với nội dung điều kiện triển khai và tính nhất quán cấu hình, đồng thời ghi bằng chứng cần đối chiếu.</td><td>18/11/2026</td><td>18/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/plan">Terraform plan</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 7

- Tôi hiểu khóa ghi và lưu phiên bản giải quyết hai rủi ro khác nhau.
- Tôi có thể giải thích vì sao cấp quyền triển khai hạ tầng cho hàm demo là vượt nhu cầu của hàm.

- Tôi đối chiếu biến và tài nguyên Terraform với kiến trúc cùng điều kiện triển khai của dự án.
- Tôi giải thích được vì sao cần kiểm tra riêng execution role, state và cách lấy bí mật khi chạy.

### Tài liệu tham khảo

- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Project Terraform variables](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/terraform/variables.tf)
