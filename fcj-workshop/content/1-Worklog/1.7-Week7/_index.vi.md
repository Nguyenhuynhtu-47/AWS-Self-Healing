---
title: "Nhật ký công việc Tuần 7"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Kỳ báo cáo:** 12/11/2026 – 18/11/2026  
**Trạng thái tiến độ:** `Evidence and model controls implemented; deployment state is separately reported`


## Mục tiêu Tuần 7

Tìm hiểu cách giới hạn evidence, redaction heuristic, model adapter và response validation giới hạn đề xuất có AI hỗ trợ.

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
<tr><td>Ngày 2</td><td>Kiểm tra luồng thu thập evidence có giới hạn và xác định giới hạn dự kiến đối với log cùng dữ liệu repository.</td><td>12/11/2026</td><td>12/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/lambda/orchestrator">Orchestrator</a></td></tr>
<tr><td>Ngày 3</td><td>Rà soát allowlist cho tệp GitHub và lý do bảo mật cần giới hạn đường dẫn repository.</td><td>13/11/2026</td><td>13/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/security.md">Security.md</a></td></tr>
<tr><td>Ngày 4</td><td>Đọc redaction và các test liên quan; lưu ý redaction heuristic giảm nguy cơ lộ dữ liệu nhưng không chứng minh đã loại bỏ mọi dữ liệu nhạy cảm.</td><td>16/11/2026</td><td>16/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_redaction.py">Test redaction.py</a></td></tr>
<tr><td>Ngày 5</td><td>Theo dõi các chế độ model client và response validation để câu trả lời không cấu trúc không thể tự động trở thành patch.</td><td>17/11/2026</td><td>17/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_model_response_validation.py">Test model response validation.py</a></td></tr>
<tr><td>Ngày 6</td><td>Ghi rõ khác biệt giữa validation offline/mock và lần chạy Bedrock live được handover báo cáo sau đó.</td><td>18/11/2026</td><td>18/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">HANDOVER REPORT.md</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 7

**Kết quả dự án — Implemented:** code có xử lý evidence giới hạn, redaction theo pattern, mock/Bedrock adapter và response validation. Redaction vẫn là heuristic; test offline không chứng minh chất lượng model, data governance hay quyền AWS live.

[← Tổng quan Worklog](../) · [Tuần 6](../1.6-week6/) · [Tuần 8 →](../1.8-week8/)
