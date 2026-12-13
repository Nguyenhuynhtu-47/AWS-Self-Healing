---
title: "Nhật ký công việc Tuần 7"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Nhật ký công việc Tuần 7

**Kỳ báo cáo:** 12/11/2026 – 18/11/2026  
**Trạng thái tiến độ:** `Evidence and model controls implemented; deployment state is separately reported`

**Lưu ý về ngày:** Các khoảng ngày trong bảng là cách nhóm biên tập bên trong kỳ báo cáo do người dùng cung cấp, sắp theo tiến trình Proposal/Workshop; không phải nhật ký chấm công hằng ngày được ghi đồng thời. Với báo cáo/evidence có ngày, bảng ghi checkpoint của tài liệu, không nhất thiết là thời điểm thực hiện công việc gốc.

## Mục tiêu Tuần 7

Tìm hiểu cách giới hạn evidence, redaction heuristic, model adapter và response validation giới hạn đề xuất có AI hỗ trợ.

## Công việc cần thực hiện trong tuần

Công việc được nhóm theo các khoảng hợp lý; không giả định mọi ngày trong lịch đều là ngày làm việc.

### Nhật ký công việc

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1–3 | Rà soát giới hạn thu thập evidence và allowlist file GitHub; xác định lý do logs/văn bản repository được coi là input không đáng tin. | 12/11/2026 | 14/11/2026 | [Evidence collector](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/evidence.py) · [Prompt builder](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/prompt.py) |
| Ngày 4–5 | So sánh mock adapter xác định với Bedrock Converse adapter và lần theo kiểm tra schema trước GitHub write. | 15/11/2026 | 16/11/2026 | [Model client](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/model_client.py) · [Response validation](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/response_validation.py) |
| Ngày 6–7 | Tìm hiểu phạm vi redaction và rủi ro còn lại; tách kết quả mock/offline khỏi evidence Bedrock live phát sinh sau đó. | 17/11/2026 | 18/11/2026 | [Redaction utilities](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/redaction.py) · [Recovery & Guardrails](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.5-recovery-and-guardrails/) · [Phase L report](https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/reports/phase-l-completion-report.md) |

## Kết quả Tuần 7

**Kết quả dự án — Implemented:** code có xử lý evidence giới hạn, redaction theo pattern, mock/Bedrock adapter và response validation. Redaction vẫn là heuristic; test offline không chứng minh chất lượng model, data governance hay quyền AWS live.

[← Tổng quan Worklog](../) · [Tuần 6](../1.6-week6/) · [Tuần 8 →](../1.8-week8/)
