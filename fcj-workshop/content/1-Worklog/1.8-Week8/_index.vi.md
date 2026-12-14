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

Lần theo cách response của model được giới hạn thành patch nhỏ và đưa ra PR để review thay vì tự áp dụng.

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
<tr><td>Ngày 2</td><td>Rà soát quy tắc patch validation và các đường dẫn hoặc thay đổi ứng dụng sẽ từ chối.</td><td>19/11/2026</td><td>19/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_patch_validation.py">Test patch validation.py</a></td></tr>
<tr><td>Ngày 3</td><td>Theo dõi cách đề xuất đã validation được chuyển thành yêu cầu tạo branch và commit trên GitHub.</td><td>20/11/2026</td><td>20/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/lambda/orchestrator">Orchestrator</a></td></tr>
<tr><td>Ngày 4</td><td>Rà soát bước tạo pull request và điều kiện cần con người review trước khi thay đổi được tiếp tục.</td><td>23/11/2026</td><td>23/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/security.md">Security.md</a></td></tr>
<tr><td>Ngày 5</td><td>Kiểm tra GitHub payload tests về nội dung PR dự kiến, đồng thời ghi rõ phạm vi offline khi phù hợp.</td><td>24/11/2026</td><td>24/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_github_payload.py">Test github payload.py</a></td></tr>
<tr><td>Ngày 6</td><td>Ghi lại ranh giới tự động hóa: tạo PR không đồng nghĩa merge, triển khai bản sửa hoặc khôi phục dịch vụ.</td><td>25/11/2026</td><td>25/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">HANDOVER REPORT.md</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 8

**Kết quả dự án — Implemented và kiểm thử offline:** patch validation và safeguard vòng đời PR có trong source/tests. Đầu ra hệ thống là đề xuất thay đổi cần con người review; hệ thống không có API merge/apply/deploy. Hành vi GitHub live và branch protection được handover báo cáo riêng.

[← Tổng quan Worklog](../) · [Tuần 7](../1.7-week7/) · [Tuần 9 →](../1.9-week9/)
