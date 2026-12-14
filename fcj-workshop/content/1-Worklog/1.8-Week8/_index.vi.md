---
title: "Nhật ký công việc Tuần 8"
date: 2026-12-13
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Kỳ báo cáo:** 19/11/2026 – 25/11/2026  
**Trạng thái tiến độ:** `Patch and GitHub safeguards implemented; review remains human-owned`


## Mục tiêu Tuần 8

Rà soát trình tự deployment được cấp quyền và checkpoint evidence state, không mặc định AWS đã apply vào các ngày dựng lại này.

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
<tr><td>Ngày 2</td><td>Rà soát gate deployment được phê duyệt trước thao tác Terraform.</td><td>19/11/2026</td><td>19/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">AWS deployment readiness</a></td></tr>
<tr><td>Ngày 3</td><td>Tìm hiểu trình tự bootstrap state và prerequisite account/region được tài liệu hóa.</td><td>20/11/2026</td><td>20/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform/bootstrap/">Terraform bootstrap</a></td></tr>
<tr><td>Ngày 4</td><td>Rà soát evidence plan/apply của application stack riêng với cấu hình source.</td><td>23/11/2026</td><td>23/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">Handover report</a></td></tr>
<tr><td>Ngày 5</td><td>Kiểm tra điểm verification cho Lambda, alarm, event routing, queue và tài nguyên điều phối.</td><td>24/11/2026</td><td>24/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/testing.md">Verification and testing</a></td></tr>
<tr><td>Ngày 6</td><td>Rà soát teardown và an toàn state; không xem tài nguyên có thể xóa tùy ý khi chưa được cấp quyền.</td><td>25/11/2026</td><td>25/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/cleanup.md">Cleanup guide</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 8

Bước deployment và evidence được phân biệt; phân bổ này không khẳng định thao tác Terraform diễn ra đúng ngày.

[← Tuần 7](../1.7-week7/) · [Tuần 9 →](../1.9-week9/)
