---
title: "Nhật ký công việc Tuần 6"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Kỳ báo cáo:** 05/11/2026 – 11/11/2026  
**Trạng thái tiến độ:** `Event/coordination controls implemented; offline verification reported at later checkpoints`


## Mục tiêu Tuần 6

Kết nối observability với điều phối: phân biệt routing alarm, coordination theo incident và hai queue lỗi khác nhau.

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
<tr><td>Ngày 2</td><td>Rà soát định nghĩa CloudWatch alarm và tín hiệu lỗi của demo function có kiểm soát.</td><td>05/11/2026</td><td>05/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform">Terraform</a></td></tr>
<tr><td>Ngày 3</td><td>Theo dõi contract của EventBridge rule và target, bao gồm cách gọi Orchestrator.</td><td>06/11/2026</td><td>06/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_infrastructure_contract.py">Test infrastructure contract.py</a></td></tr>
<tr><td>Ngày 4</td><td>Tìm hiểu điều phối incident và xử lý event trùng trong workflow Orchestrator.</td><td>09/11/2026</td><td>09/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/lambda/orchestrator">Orchestrator</a></td></tr>
<tr><td>Ngày 5</td><td>Phân biệt dead-letter path của EventBridge với đích lỗi bất đồng bộ của Lambda trong tài liệu vận hành.</td><td>10/11/2026</td><td>10/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/troubleshooting.md">Troubleshooting.md</a></td></tr>
<tr><td>Ngày 6</td><td>Ghi riêng hành vi retry/routing được test offline với kết quả live được báo cáo sau đó trong handover.</td><td>11/11/2026</td><td>11/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">HANDOVER REPORT.md</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 6

**Kết quả dự án — Implemented; kiểm tra offline được báo cáo ở checkpoint sau:** source định nghĩa alarm routing, coordination có điều kiện và queue tách biệt cho lỗi delivery với lỗi async handler. Hành vi retry/DLQ live được handover sau đó báo cáo, chưa được kiểm tra lại độc lập ở đây.

[← Tổng quan Worklog](../) · [Tuần 5](../1.5-week5/) · [Tuần 7 →](../1.7-week7/)
