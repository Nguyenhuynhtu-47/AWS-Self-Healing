---
title: "Nhật ký công việc Tuần 9"
date: 2026-12-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---
**Kỳ báo cáo:** 26/11/2026 – 02/12/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Kiểm thử lỗi và xử lý phản hồi GitHub chưa rõ kết quả`

## Mục tiêu Tuần 9

Tôi tập trung vào các tình huống gửi lại yêu cầu có thể tạo ra thay đổi thứ hai. Ví dụ chính là kết nối bị timeout ngay sau khi gửi yêu cầu tạo pull request lên GitHub.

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
<tr><td>Ngày 2</td><td>So sánh đầu vào không hợp lệ như thiếu event detail, source bất thường và alarm không liên quan. Xác định điểm cần dừng và các lời gọi phía sau không nên xảy ra.</td><td>26/11/2026</td><td>26/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/tests/">Offline tests</a></td></tr>
<tr><td>Ngày 3</td><td>Đọc các bài kiểm tra vòng đời pull request. Theo dõi cách lần xử lý sau tìm thấy proposal đã có và so sánh với sự cố chưa có proposal tương ứng.</td><td>27/11/2026</td><td>27/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/tests/test_pr_lifecycle_recovery.py">PR lifecycle</a></td></tr>
<tr><td>Ngày 4</td><td>Xem xét tình huống GitHub timeout. Kiểm tra branch, pull request hiện có và coordination record trước khi chọn retry, chờ hoặc nhờ maintainer điều tra.</td><td>30/11/2026</td><td>30/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/troubleshooting.md">Troubleshooting</a></td></tr>
<tr><td>Ngày 5</td><td>So sánh assertion Terraform với các kiểm tra cần môi trường đã triển khai. Dùng rule target và quyền gọi làm ví dụ về cấu hình chưa đủ để xác nhận phân phối event.</td><td>01/12/2026</td><td>01/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/tests/test_infrastructure_contract.py">Infrastructure tests</a></td></tr>
<tr><td>Ngày 6</td><td>Chuẩn bị câu hỏi cho buổi trình diễn trực tiếp. Xác định cách liên kết alarm đầu tiên với một lần gọi cụ thể, nhận biết phân phối lặp và đếm số proposal được tạo.</td><td>02/12/2026</td><td>02/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-m-o-completion-report.md">Phase M/O</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 9

Timeout khiến kết quả của thao tác ghi chưa rõ ràng. Tôi học cách tìm branch hoặc pull request đã tồn tại trước khi đề xuất retry. Đây trở thành điểm chính trong checklist đánh giá buổi trình diễn.

[← Tổng quan Worklog](../) · [← Tuần 8](../1.8-Week8/) · [Tuần 10 →](../1.10-Week10/)
