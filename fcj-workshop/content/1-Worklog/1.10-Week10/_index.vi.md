---
title: "Nhật ký công việc Tuần 10"
date: 2026-12-13
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---
**Kỳ báo cáo:** 03/12/2026 – 09/12/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Lập kế hoạch xác minh AWS có kiểm soát`

## Mục tiêu Tuần 10

Tôi muốn chuyển các câu hỏi của những tuần trước thành quy trình xác minh ngắn để thành viên khác có thể làm theo và dừng an toàn khi bằng chứng chưa rõ.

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
<tr><td>Ngày 2</td><td>Sắp xếp kiểm tra trước khi chạy theo danh tính, backend, quyền thực thi, phê duyệt và phương án khôi phục. Xác định sai lệch nào phải khiến bài thực hành dừng trước khi thay đổi tài nguyên.</td><td>03/12/2026</td><td>03/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">Readiness</a></td></tr>
<tr><td>Ngày 3</td><td>Đọc báo cáo readiness Phase A–G. Nhóm các kiểm tra theo hành vi Python và cấu hình Terraform, sau đó liệt kê tương tác dịch vụ vẫn cần môi trường AWS.</td><td>04/12/2026</td><td>04/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-a-g-readiness-report.md">Phase A–G</a></td></tr>
<tr><td>Ngày 4</td><td>So sánh điều kiện tiên quyết trong repository với câu hỏi riêng của môi trường. Tìm nơi xác nhận model Bedrock được chọn, repository GitHub đích và quyền tạo proposal.</td><td>07/12/2026</td><td>07/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">Readiness</a></td></tr>
<tr><td>Ngày 5</td><td>Rà soát các nguồn chi phí có thể phát sinh trong buổi demo, gồm các lần gọi model lặp và log được lưu giữ. Gắn mỗi nguồn với điều kiện dừng hoặc bước dọn dẹp.</td><td>08/12/2026</td><td>08/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/deployment.md">Deployment</a></td></tr>
<tr><td>Ngày 6</td><td>Phác thảo một lượt kiểm thử có kiểm soát. Ghi trạng thái alarm ban đầu, thời điểm kích hoạt, request ID của Lambda, kết quả xử lý model và kết quả GitHub, rồi kiểm tra proposal trùng.</td><td>09/12/2026</td><td>09/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/testing.md">Verification</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 10

Tôi học cách xác định bằng chứng cần thu thập trước khi bắt đầu demo. Timestamp và request ID giúp liên kết alarm với đúng lần gọi. Nếu quyền hoặc state chưa được giải quyết, lượt chạy sẽ tiếp tục ở trạng thái chờ.

[← Tổng quan Worklog](../) · [← Tuần 9](../1.9-Week9/) · [Tuần 11 →](../1.11-Week11/)
