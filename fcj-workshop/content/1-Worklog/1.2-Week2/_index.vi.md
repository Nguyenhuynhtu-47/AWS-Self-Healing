---
title: "Nhật ký công việc Tuần 2"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Kỳ báo cáo:** 08/10/2026 – 14/10/2026  
**Trạng thái tiến độ:** `Architecture documented; weekly allocation reconstructed`


## Mục tiêu Tuần 2

Tìm hiểu thành phần serverless và event-driven của AWS được dùng trong dự án cùng ranh giới bảo mật.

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
<tr><td>Ngày 2</td><td>Tìm hiểu Lambda function, execution role và quan hệ giữa handler code với runtime configuration.</td><td>08/10/2026</td><td>08/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/welcome.html">AWS Lambda documentation</a></td></tr>
<tr><td>Ngày 3</td><td>Rà soát CloudWatch Logs, metrics, alarm và cách quan sát tín hiệu lỗi.</td><td>09/10/2026</td><td>09/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html">CloudWatch documentation</a></td></tr>
<tr><td>Ngày 4</td><td>Tìm hiểu EventBridge rule, target và tích hợp dịch vụ event-driven.</td><td>12/10/2026</td><td>12/10/2026</td><td><a href="https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html">EventBridge documentation</a></td></tr>
<tr><td>Ngày 5</td><td>Rà soát IAM least privilege và quyền service-to-service như ràng buộc thiết kế.</td><td>13/10/2026</td><td>13/10/2026</td><td><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html">IAM documentation</a></td></tr>
<tr><td>Ngày 6</td><td>Phác thảo luồng khái niệm từ tín hiệu lỗi Lambda qua event target đến orchestrator.</td><td>14/10/2026</td><td>14/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 2

Khái niệm serverless/event-driven được sắp xếp theo kiến trúc dự án; tuần nghiên cứu này không khẳng định tích hợp live.

[← Tuần 1](../1.1-week1/) · [Tuần 3 →](../1.3-week3/)
