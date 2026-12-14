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

Lần theo ranh giới ứng dụng Python từ lỗi demo xác định tới Orchestrator validation event, thu evidence và điều phối thay đổi đề xuất.

## Công việc cần thực hiện trong tuần

### Nhật ký công việc hằng ngày

<div class="worklog-table">

**Ghi chú về các mục theo ngày:** Năm mục Day 2–Day 6 dưới đây là nội dung biên tập dựng lại từ tường thuật tuần và artifact dự án được liên kết, không phải timesheet được ghi đồng thời. Không có ngày cụ thể cho từng công việc nên các ô ngày ghi “Chưa được ghi nhận”; kỳ báo cáo ở trên được giữ nguyên. Ngày trong báo cáo là checkpoint của evidence, không nhất thiết là ngày công việc gốc diễn ra.

<table><thead><tr>
<th scope="col">Ngày</th>
<th scope="col">Công việc</th>
<th scope="col">Ngày bắt đầu</th>
<th scope="col">Ngày hoàn tất</th>
<th scope="col">Tài liệu tham khảo</th>
</tr></thead><tbody>
<tr><td>Ngày 2</td><td>Kiểm tra handler của demo Lambda và lỗi cấu hình có kiểm soát dùng làm tín hiệu incident.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Handler.py</a></td></tr>
<tr><td>Ngày 3</td><td>Rà soát điểm vào Orchestrator và phân biệt validation event với các hành động tiếp theo của workflow.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Handler.py</a></td></tr>
<tr><td>Ngày 4</td><td>Theo dõi các module phối hợp incident context, evidence, kết quả model và chuẩn bị pull request.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/lambda/orchestrator">Orchestrator</a></td></tr>
<tr><td>Ngày 5</td><td>Đọc offline pipeline tests để hiểu hành vi workflow nào được kiểm tra bằng test client có kiểm soát.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_pipeline.py">Test pipeline.py</a></td></tr>
<tr><td>Ngày 6</td><td>Đối chiếu trách nhiệm module với Workshop và ghi nhận khoảng trống mà không xem offline test là xác minh AWS live.</td><td>Chưa được ghi nhận</td><td>Chưa được ghi nhận</td><td><a href="https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.4-verification-and-testing/">Verification and testing</a></td></tr>
</tbody></table>

</div>

## Kết quả Tuần 5

**Kết quả dự án — Implemented:** repository có demo handler xác định được và Orchestrator chia module, cùng test local. Đây là mô tả artifact dự án; tuần triển khai cụ thể được sắp xếp lại theo tiến trình Proposal.

[← Tổng quan Worklog](../) · [Tuần 4](../1.4-week4/) · [Tuần 6 →](../1.6-week6/)
