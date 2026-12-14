---
title: "Nhật ký công việc Tuần 5"
date: 2026-12-13
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Kỳ báo cáo:** 29/10/2026 – 04/11/2026  
**Trạng thái tiến độ:** `Core application source implemented; exact week allocation reconstructed`


## Mục tiêu Tuần 5

Phát triển luồng Python Lambda cốt lõi và liên hệ trách nhiệm module với yêu cầu đã xác định.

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
<tr><td>Ngày 2</td><td>Kiểm tra demo handler và lỗi cấu hình có kiểm soát dùng tạo tín hiệu incident.</td><td>29/10/2026</td><td>29/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Demo Lambda handler</a></td></tr>
<tr><td>Ngày 3</td><td>Theo dõi bước parse và validation event của Orchestrator trước khi xử lý workflow.</td><td>30/10/2026</td><td>30/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Orchestrator source</a></td></tr>
<tr><td>Ngày 4</td><td>Rà soát module điều phối, thu evidence, tương tác model và tạo đề xuất.</td><td>02/11/2026</td><td>02/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Orchestrator source</a></td></tr>
<tr><td>Ngày 5</td><td>Đọc pipeline test để hiểu hành vi được chạy bằng client có kiểm soát và fake.</td><td>03/11/2026</td><td>03/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/tests/test_pipeline.py">Pipeline tests</a></td></tr>
<tr><td>Ngày 6</td><td>Đối chiếu module với yêu cầu, không diễn giải offline test thành xác minh AWS live.</td><td>04/11/2026</td><td>04/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/tests/">Offline tests</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 5

Module ứng dụng cốt lõi và offline pipeline test có trong repository; thời điểm được dựng lại, không quy kết cá nhân.

[← Tuần 4](../1.4-week4/) · [Tuần 6 →](../1.6-week6/)
