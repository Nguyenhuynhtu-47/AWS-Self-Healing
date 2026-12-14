---
title: "Nhật ký công việc Tuần 4"
date: 2026-12-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Kỳ báo cáo:** 22/10/2026 – 28/10/2026  
**Trạng thái tiến độ:** `Infrastructure design implemented in repository; week allocation reconstructed`


## Mục tiêu Tuần 4

Chuyển bài toán dự án thành yêu cầu và kiến trúc cấp thành phần trước khi triển khai.

## Công việc cần thực hiện trong tuần

### Nhật ký công việc hằng ngày

<div class="worklog-table">

**Ghi chú về ngày và nội dung dựng lại:** Ngày bắt đầu và ngày hoàn tất được tính theo các ngày trong tuần (Thứ Hai–Thứ Sáu) nằm trong kỳ báo cáo hiện có ở trên. Với công việc trong một ngày, hai ngày này giống nhau. “Ngày 2”–“Ngày 6” là nhãn dòng, không phải tên thứ. Mô tả công việc hằng ngày được biên tập dựng lại từ nội dung tường thuật tuần và artifact dự án đã liên kết; đây không phải timesheet được ghi đồng thời. Kỳ báo cáo rút gọn 17–20/12 chỉ có Thứ Năm 17/12 và Thứ Sáu 18/12 là ngày trong tuần trước khi kết thúc kỳ thực tập; hai ngày cuối tuần không được tính thành dòng công việc.

<table><thead><tr>
<th scope="col">Ngày</th>
<th scope="col">Công việc</th>
<th scope="col">Ngày bắt đầu</th>
<th scope="col">Ngày hoàn tất</th>
<th scope="col">Tài liệu tham khảo</th>
</tr></thead><tbody>
<tr><td>Ngày 2</td><td>Đặc tả lỗi thiếu cấu hình có kiểm soát và dấu hiệu quan sát dự kiến ở demo Lambda.</td><td>22/10/2026</td><td>22/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Demo Lambda handler</a></td></tr>
<tr><td>Ngày 3</td><td>Lập sơ đồ alarm, EventBridge rule, Orchestrator, nguồn evidence và đầu ra đề xuất như thành phần hệ thống.</td><td>23/10/2026</td><td>23/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture</a></td></tr>
<tr><td>Ngày 4</td><td>Phân biệt yêu cầu chức năng với yêu cầu least privilege, evidence có giới hạn và kiểm soát chi phí.</td><td>26/10/2026</td><td>26/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project Proposal</a></td></tr>
<tr><td>Ngày 5</td><td>Xác định điều kiện từ chối/escalation cho event không hợp lệ, patch không an toàn và kết quả ngoài chưa rõ.</td><td>27/10/2026</td><td>27/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/security.md">Security documentation</a></td></tr>
<tr><td>Ngày 6</td><td>Ghi nhận ranh giới acceptance: PR đề xuất cần người review, không chứng minh remediation hay recovery.</td><td>28/10/2026</td><td>28/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project Proposal</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 4

Yêu cầu và ranh giới kiến trúc có trong artifact dự án; việc phân bổ tuần được dựng lại.

[← Tuần 3](../1.3-week3/) · [Tuần 5 →](../1.5-week5/)
