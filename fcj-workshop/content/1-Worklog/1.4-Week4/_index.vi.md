---
title: "Nhật ký công việc Tuần 4"
date: 2026-12-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
**Kỳ báo cáo:** 22/10/2026 – 28/10/2026  
**Trạng thái tiến độ:** `Trọng tâm học tập — Yêu cầu cho tình huống lỗi có kiểm soát`

## Mục tiêu Tuần 4

Tôi tập trung biến ví dụ thiếu cấu hình thành một tình huống có thể kiểm thử. Tôi muốn xác định kết quả mong đợi cho cảnh báo hợp lệ, cảnh báo không liên quan và đề xuất vượt quá phạm vi cho phép.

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
<tr><td>Ngày 2</td><td>Đọc demo handler và xác định nơi hàm yêu cầu cấu hình. Mô tả khác biệt giữa thiếu giá trị và lỗi quyền truy cập để hai triệu chứng dẫn đến hướng điều tra khác nhau.</td><td>22/10/2026</td><td>22/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Demo handler</a></td></tr>
<tr><td>Ngày 3</td><td>Lập sơ đồ đầu vào và đầu ra của từng thành phần. Theo dõi alarm event đến Orchestrator và xác định log cần bổ sung ngữ cảnh gì trước khi đề xuất thay đổi.</td><td>23/10/2026</td><td>23/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture</a></td></tr>
<tr><td>Ngày 4</td><td>Nhóm các yêu cầu theo mục đích. Đặt phát hiện và tạo đề xuất bên cạnh giới hạn log, quyền truy cập tài nguyên và số lần gọi model lặp lại.</td><td>26/10/2026</td><td>26/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
<tr><td>Ngày 5</td><td>So sánh ba lý do cần dừng xử lý: bỏ qua alarm không liên quan, từ chối thay đổi ngoài tệp được phép và điều tra khi chưa rõ kết quả từ GitHub.</td><td>27/10/2026</td><td>27/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/security.md">Security</a></td></tr>
<tr><td>Ngày 6</td><td>Viết tiêu chí chấp nhận cho reviewer. Nêu hàm bị ảnh hưởng, lỗi làm bằng chứng, thay đổi đề xuất, tác động mong đợi và cách xác minh hàm sau khi thay đổi được duyệt.</td><td>28/10/2026</td><td>28/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 4

Tôi học cách mô tả riêng kết quả thành công của phát hiện, chẩn đoán và khôi phục. Đề xuất hữu ích cần giải thích vì sao cấu hình quan trọng và cách kiểm tra kết quả. Khôi phục vẫn cần một lần gọi hàm thành công sau thay đổi.

[← Tổng quan Worklog](../) · [← Tuần 3](../1.3-Week3/) · [Tuần 5 →](../1.5-Week5/)
