---
title: "Nhật ký công việc Tuần 1"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
**Kỳ báo cáo:** 01/10/2026 – 07/10/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Nền tảng AWS và quyền truy cập tài khoản`

## Mục tiêu Tuần 1

Câu hỏi đầu tiên của tôi là cần kiểm tra ở đâu khi không tìm thấy một hàm Lambda. Tôi muốn hiểu danh tính tài khoản, Region và quyền truy cập ảnh hưởng thế nào đến những gì tôi nhìn thấy.

## Công việc cần thực hiện trong tuần

### Nhật ký công việc hằng ngày

<div class="worklog-table">

**Ghi chú:** Các mục hằng ngày sắp xếp hồi cứu chủ đề tôi học theo lịch thực tập. Báo cáo mô tả kết quả của nhóm. Tuần 12 giữ lại các hoạt động dự kiến từ bản cập nhật gần nhất.

<table><thead><tr>
<th scope="col">Ngày</th>
<th scope="col">Công việc</th>
<th scope="col">Ngày bắt đầu</th>
<th scope="col">Ngày hoàn tất</th>
<th scope="col">Tài liệu tham khảo</th>
</tr></thead><tbody>
<tr><td>Ngày 2</td><td>So sánh Region, Availability Zone và edge location. Dùng ví dụ hai đồng đội cùng tìm một hàm nhưng không thấy, rồi xác định vị trí nào họ nên so sánh trước.</td><td>01/10/2026</td><td>01/10/2026</td><td><a href="https://aws.amazon.com/about-aws/global-infrastructure/">AWS infrastructure</a></td></tr>
<tr><td>Ngày 3</td><td>Ôn mô hình trách nhiệm chung qua một hàm Python. Phân biệt hạ tầng AWS vận hành với mã nguồn, cấu hình và quyền truy cập do nhóm quản lý.</td><td>02/10/2026</td><td>02/10/2026</td><td><a href="https://aws.amazon.com/compliance/shared-responsibility-model/">Shared responsibility</a></td></tr>
<tr><td>Ngày 4</td><td>So sánh IAM user, role và policy. Theo dõi cách nhà phát triển chọn AWS CLI profile và cách Lambda nhận quyền qua execution role.</td><td>05/10/2026</td><td>05/10/2026</td><td><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html">AWS IAM</a></td></tr>
<tr><td>Ngày 5</td><td>Đọc ví dụ gọi Lambda. Xác định event đầu vào, handler xử lý event và các giá trị cấu hình được cung cấp riêng với mã nguồn Python.</td><td>06/10/2026</td><td>06/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/welcome.html">AWS Lambda</a></td></tr>
<tr><td>Ngày 6</td><td>Đọc đề xuất dự án từ góc nhìn người vận hành nhận cảnh báo. Liệt kê các câu hỏi cần trả lời về hàm bị ảnh hưởng, lỗi và người phê duyệt thay đổi.</td><td>07/10/2026</td><td>07/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 1

Tôi học được cần kiểm tra tài khoản và Region trước khi kết luận tài nguyên bị thiếu. Tôi cũng phân biệt quyền cần để kiểm tra một hàm với quyền hàm cần khi chạy. Nhờ vậy, tôi xác định được chủ đề tiếp theo là cách lỗi trở nên quan sát được.

[← Tổng quan Worklog](../) · [Tuần 2 →](../1.2-Week2/)
