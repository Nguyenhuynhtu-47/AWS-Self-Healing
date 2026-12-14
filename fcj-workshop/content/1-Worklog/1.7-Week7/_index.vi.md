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

Chuẩn bị nền tảng AWS deployment qua bootstrap state, IAM, dependency Terraform và guardrail.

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
<tr><td>Ngày 2</td><td>Kiểm tra Terraform bootstrap root riêng và xác định tài nguyên state dự kiến.</td><td>12/11/2026</td><td>12/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform/bootstrap/">Terraform bootstrap</a></td></tr>
<tr><td>Ngày 3</td><td>Rà soát remote-state, locking/versioning và prerequisite cho lần chạy được cấp quyền.</td><td>13/11/2026</td><td>13/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/deployment.md">Deployment guide</a></td></tr>
<tr><td>Ngày 4</td><td>Rà soát IAM policy và quyền dịch vụ cần cho application stack.</td><td>16/11/2026</td><td>16/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform/">Terraform configuration</a></td></tr>
<tr><td>Ngày 5</td><td>Theo dõi dependency giữa Lambda, alarm, EventBridge, queue, DynamoDB và tài nguyên hỗ trợ.</td><td>17/11/2026</td><td>17/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform/">Terraform configuration</a></td></tr>
<tr><td>Ngày 6</td><td>Kiểm tra readiness và guardrail cost/cleanup trước khi xem deployment là hoàn tất.</td><td>18/11/2026</td><td>18/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">AWS deployment readiness</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 7

Artifact Terraform/bootstrap và hướng dẫn deployment hỗ trợ giai đoạn này. Chỉ có source không chứng minh AWS đã apply.

[← Tuần 6](../1.6-week6/) · [Tuần 8 →](../1.8-week8/)
