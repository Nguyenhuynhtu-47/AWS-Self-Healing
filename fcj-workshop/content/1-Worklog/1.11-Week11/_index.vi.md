---
title: "Nhật ký công việc Tuần 11"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---
# Tuần 11: Đối chiếu báo cáo kiểm thử với PR số 2 (10/12/2026 – 16/12/2026)

### Mục tiêu Tuần 11

- Đọc kết quả theo từng mốc của nhóm.
- Xác định bước cuối của lần chạy trên AWS.
- Nêu cách kiểm chứng sau khi sửa.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- So sánh phạm vi của báo cáo A–G, L và M&#47;O.<br>&emsp;+ Phân nhóm nội dung theo mức độ sẵn sàng, kiểm thử ngoại tuyến và bằng chứng tích hợp.</td><td>10/12/2026</td><td>10/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-a-g-readiness-report.md">Phase A–G</a></td></tr>
<tr><td>6</td><td>- Đọc mốc 224 kiểm thử đạt trong báo cáo L.<br>&emsp;+ Xác định phần sử dụng phản hồi mô phỏng và những quyền AWS cần kiểm tra riêng.</td><td>11/12/2026</td><td>11/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-l-completion-report.md">Phase L</a></td></tr>
<tr><td>2</td><td>- Đối chiếu mốc 225 kiểm thử đạt trên 19 mô-đun trong báo cáo M&#47;O.<br>&emsp;+ Giữ riêng số liệu của hai lần đánh giá vì các ca kiểm thử có thể trùng nhau.</td><td>14/12/2026</td><td>14/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-m-o-completion-report.md">Phase M/O</a></td></tr>
<tr><td>3</td><td>- Đọc diễn biến lỗi và thử lại trong báo cáo bàn giao.<br>&emsp;+ Lần theo kết quả phân tích của Bedrock đến đề xuất được ghi nhận là PR số 2.</td><td>15/12/2026</td><td>15/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">Handover</a></td></tr>
<tr><td>4</td><td>- Xác định trạng thái PR tại thời điểm bàn giao.<br>&emsp;+ Liệt kê bằng chứng còn cần sau phê duyệt gồm thay đổi đã áp dụng, kết quả gọi lại hàm và diễn biến cảnh báo.</td><td>16/12/2026</td><td>16/12/2026</td><td><a href="https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews">GitHub PR reviews</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 11

- Tôi đọc được hai mốc kiểm thử của nhóm mà không cộng dồn kết quả.
- Báo cáo ghi nhận PR số 2 chưa hợp nhất tại thời điểm bàn giao. Tôi chưa có căn cứ xác nhận dịch vụ đã phục hồi.

### Tài liệu tham khảo

- [Phase A–G](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-a-g-readiness-report.md)
- [Phase L](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-l-completion-report.md)
- [Phase M/O](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-m-o-completion-report.md)
- [Handover](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md)
- [GitHub PR reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
