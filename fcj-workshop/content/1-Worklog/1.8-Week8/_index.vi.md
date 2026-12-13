---
title: "Nhật ký công việc Tuần 8"
date: 2026-12-13
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Nhật ký công việc Tuần 8

**Kỳ báo cáo:** 19/11/2026 – 25/11/2026  
**Trạng thái tiến độ:** `Patch and GitHub safeguards implemented; review remains human-owned`

**Lưu ý về ngày:** Các khoảng ngày trong bảng là cách nhóm biên tập bên trong kỳ báo cáo do người dùng cung cấp, sắp theo tiến trình Proposal/Workshop; không phải nhật ký chấm công hằng ngày được ghi đồng thời. Với báo cáo/evidence có ngày, bảng ghi checkpoint của tài liệu, không nhất thiết là thời điểm thực hiện công việc gốc.

## Mục tiêu Tuần 8

Lần theo cách response của model được giới hạn thành patch nhỏ và đưa ra PR để review thay vì tự áp dụng.

## Công việc cần thực hiện trong tuần

Công việc được nhóm theo các khoảng hợp lý; không giả định mọi ngày trong lịch đều là ngày làm việc.

### Nhật ký công việc

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1–3 | Kiểm tra giới hạn path/syntax của patch: file Terraform trong allowlist, assignment literal, giới hạn kích thước và từ chối cấu trúc không an toàn. | 19/11/2026 | 21/11/2026 | [Patch validator](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/patch_validation.py) · [Patch validation tests](https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_patch_validation.py) |
| Ngày 4–5 | Rà soát vòng đời branch/commit/PR của GitHub và phân biệt nội dung đề xuất do model tạo với thay đổi file đã validation. | 22/11/2026 | 23/11/2026 | [GitHub client](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/github_client.py) · [Orchestrator pipeline](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py) |
| Ngày 6–7 | Ghi nhận human review bắt buộc và xử lý lỗi khi tạo PR chưa rõ kết quả; không gọi tạo PR là merge, deploy hoặc recovery. | 24/11/2026 | 25/11/2026 | [Recovery & Guardrails](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.5-recovery-and-guardrails/) · [PR lifecycle recovery tests](https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_pr_lifecycle_recovery.py) |

## Kết quả Tuần 8

**Kết quả dự án — Implemented và kiểm thử offline:** patch validation và safeguard vòng đời PR có trong source/tests. Đầu ra hệ thống là đề xuất thay đổi cần con người review; hệ thống không có API merge/apply/deploy. Hành vi GitHub live và branch protection được handover báo cáo riêng.

[← Tổng quan Worklog](../) · [Tuần 7](../1.7-week7/) · [Tuần 9 →](../1.9-week9/)
