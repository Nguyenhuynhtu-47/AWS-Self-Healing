---
title: "Nhật ký công việc Tuần 1"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Kỳ báo cáo:** 01/10/2026 – 07/10/2026  
**Trạng thái tiến độ:** `Project scope documented; week placement reconstructed`


## Mục tiêu Tuần 1

Nắm mục tiêu dự án thực tập, cấu trúc Workshop, bài toán incident và ranh giới giữa đề xuất tự động với việc khôi phục production.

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
<tr><td>Ngày 2</td><td>Đọc Proposal và tổng quan Workshop; xác định lỗi cấu hình Lambda có kiểm soát và tình huống incident mà dự án mô phỏng.</td><td>01/10/2026</td><td>01/10/2026</td><td><a href="https://mzanh289.github.io/AWS-Self-Healing/2-proposal/">Proposal</a></td></tr>
<tr><td>Ngày 3</td><td>Xem handler của demo Lambda và ghi nhận cách thiếu cấu hình tạo ra lỗi có phạm vi kiểm soát, có thể tái hiện.</td><td>02/10/2026</td><td>02/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Handler.py</a></td></tr>
<tr><td>Ngày 4</td><td>Lập luồng từ CloudWatch alarm qua thu thập evidence đến đề xuất remediation; phân biệt chẩn đoán với khôi phục dịch vụ.</td><td>05/10/2026</td><td>05/10/2026</td><td><a href="https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.1-workshop-overview/">Workshop overview</a></td></tr>
<tr><td>Ngày 5</td><td>Rà soát loại tệp repository có thể dùng làm evidence và lý do cần giới hạn phạm vi, dùng allowlist khi thu thập.</td><td>06/10/2026</td><td>06/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/summary.md">Summary.md</a></td></tr>
<tr><td>Ngày 6</td><td>Ghi rõ ranh giới phê duyệt: workflow có thể chuẩn bị pull request nhưng không tự merge hay áp dụng thay đổi production.</td><td>07/10/2026</td><td>07/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/summary.md">Summary.md</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 1

**Kết quả dự án — Implemented trong tài liệu dự án:** phạm vi được xác định là chẩn đoán incident và đề xuất GitHub PR có giới hạn, cần con người phê duyệt. Đây là kết quả cấp dự án; việc gắn vào tuần cụ thể được sắp xếp lại theo tiến trình Proposal/Workshop, không phải nhật ký ngày.

[← Tổng quan Worklog](../) · [Tuần 2 →](../1.2-week2/)
