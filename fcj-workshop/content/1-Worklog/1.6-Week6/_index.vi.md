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

Hoàn thiện kiểm soát event và điều phối, sau đó chạy kiểm tra offline.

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
<tr><td>Ngày 2</td><td>Rà soát CloudWatch alarm và tín hiệu lỗi có kiểm soát của demo function.</td><td>05/11/2026</td><td>05/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform/">Terraform configuration</a></td></tr>
<tr><td>Ngày 3</td><td>Theo dõi EventBridge rule, target, quyền invocation và contract test.</td><td>06/11/2026</td><td>06/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/tests/test_infrastructure_contract.py">Infrastructure contract tests</a></td></tr>
<tr><td>Ngày 4</td><td>Rà soát điều phối dựa trên DynamoDB và xử lý event trùng trong Orchestrator.</td><td>09/11/2026</td><td>09/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/coordination.py">Coordination module</a></td></tr>
<tr><td>Ngày 5</td><td>So sánh EventBridge DLQ với asynchronous failure destination của Lambda.</td><td>10/11/2026</td><td>10/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/troubleshooting.md">Troubleshooting guide</a></td></tr>
<tr><td>Ngày 6</td><td>Tổng hợp giả định retry/routing, phân biệt offline coverage với hành vi live được báo cáo sau.</td><td>11/11/2026</td><td>11/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">Handover report</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 6

Kiểm soát event/điều phối có trong source và contract test. Checkpoint offline sau này không ghi lùi về các ngày này.

[← Tuần 5](../1.5-week5/) · [Tuần 7 →](../1.7-week7/)
