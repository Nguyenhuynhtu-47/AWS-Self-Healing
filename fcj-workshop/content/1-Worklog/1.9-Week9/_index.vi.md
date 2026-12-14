---
title: "Nhật ký công việc Tuần 9"
date: 2026-12-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Kỳ báo cáo:** 26/11/2026 – 02/12/2026  
**Trạng thái tiến độ:** `Reliability/security improvements implemented and tested offline at later checkpoints`


## Mục tiêu Tuần 9

Rà soát tiêu chí verification cho deployment, độ tin cậy và giới hạn vận hành trước khi xem live evidence là đã được xác lập.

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
<tr><td>Ngày 2</td><td>Rà soát test event sai định dạng và input bị từ chối cho nhánh validation lỗi.</td><td>26/11/2026</td><td>26/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/tests/">Offline tests</a></td></tr>
<tr><td>Ngày 3</td><td>Kiểm tra test retry, event trùng, recovery; phân biệt mô phỏng với cam kết cloud.</td><td>27/11/2026</td><td>27/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/tests/test_pr_lifecycle_recovery.py">PR lifecycle recovery tests</a></td></tr>
<tr><td>Ngày 4</td><td>Rà soát ghi chú vận hành về kết quả GitHub chưa rõ, retry và failure destination.</td><td>30/11/2026</td><td>30/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/troubleshooting.md">Troubleshooting guide</a></td></tr>
<tr><td>Ngày 5</td><td>Đối chiếu infrastructure-contract test với cấu hình AWS và xác định điều mỗi loại không chứng minh.</td><td>01/12/2026</td><td>01/12/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/tests/test_infrastructure_contract.py">Infrastructure contract tests</a></td></tr>
<tr><td>Ngày 6</td><td>Liệt kê câu hỏi live verification và chỉ dùng evidence có ngày cho checkpoint được ghi nhận.</td><td>02/12/2026</td><td>02/12/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/reports/phase-m-o-completion-report.md">Phase M/O completion report</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 9

Artifact reliability/bảo mật có trong dự án; báo cáo offline sau này không ghi lùi thành live verification.

[← Tuần 8](../1.8-week8/) · [Tuần 10 →](../1.10-week10/)
