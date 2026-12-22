---
title: "Chia sẻ và đóng góp ý kiến"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Đánh giá tổng thể

| Khía cạnh | Cảm nhận |
|---|---|
| **1. Môi trường làm việc** | Kỳ thực tập AWS cho tôi bối cảnh thực tế để kết nối phát triển phần mềm với vận hành cloud. Tìm hiểu dự án Self-Healing giúp tôi thấy hạ tầng, định tuyến event, mã nguồn, test và evidence vận hành liên hệ với nhau. |
| **2. Sự hỗ trợ từ Mentor / Team Admin** | Tôi học hiệu quả hơn khi mục tiêu, mốc review và evidence cần có được nêu rõ. Các buổi trao đổi ngắn, đều đặn về kiến trúc và tiến độ sẽ giúp tôi phát hiện thiếu sót sớm và đặt câu hỏi tập trung hơn. |
| **3. Mức độ liên quan của công việc với chuyên ngành** | Là sinh viên Kỹ thuật phần mềm, tôi thấy dự án phù hợp với chuyên ngành. Dự án kết nối yêu cầu và kiến trúc với Python, Terraform, tích hợp API, validation, kiểm thử, kiểm soát bảo mật và viết tài liệu kỹ thuật. |
| **4. Cơ hội học tập và phát triển kỹ năng** | Tôi học cách Lambda, CloudWatch, EventBridge, IAM, Terraform state và Amazon Bedrock phối hợp trong hệ thống event-driven. Dự án cũng giúp tôi tách kết quả test offline, evidence triển khai và hành vi live. |
| **5. Văn hóa công ty và tinh thần đội nhóm** | Sự kiện cộng đồng và công việc dự án cho tôi thấy giá trị của việc chia sẻ kiến thức kỹ thuật và thảo luận quyết định thiết kế. Tôi muốn có thêm cơ hội trình bày tiến độ và học hỏi từ bạn học trong các buổi review. |
| **6. Chính sách / quyền lợi thực tập** | Tôi học cách lập kế hoạch theo phạm vi công việc, quyền truy cập và giới hạn chi phí khi dùng tài nguyên cloud. Một hướng dẫn ngắn về deliverable, mốc review và quy tắc sử dụng account sẽ giúp sinh viên chuẩn bị tốt ngay từ đầu. |

## Câu hỏi bổ sung

### 1. Điều gì khiến bạn hài lòng nhất trong kỳ thực tập/dự án?

Điều làm tôi hài lòng nhất là theo dõi một incident từ lỗi Lambda có kiểm soát đến pull request trên GitHub để con người review. Tôi hiểu rõ hơn cách monitoring, định tuyến event, validation mã nguồn và quyết định của con người kết hợp trong workflow cloud.

### 2. Điều gì khó khăn nhất và đã được xử lý ra sao?

Chủ đề khó nhất là suy luận về công việc bất đồng bộ và thao tác nằm ngoài một transaction. Event trùng, Lambda retry, điều phối DynamoDB và tạo pull request có thể tạo kết quả chưa rõ. Tôi xử lý bằng cách lần theo mã nguồn, test và ghi chú recovery, rồi tách hành vi còn cần xác minh live.

### 3. Bạn sẽ thay đổi hoặc đề xuất điều gì? Bạn có giới thiệu chương trình này cho bạn bè không?

Tôi sẽ xác định milestone và yêu cầu evidence từ đầu, sau đó dành thời gian cho một lần chạy end-to-end được cấp quyền và kiểm tra health sau thay đổi. Tôi sẽ giới thiệu chương trình cho bạn bè muốn học cloud thực hành vì dự án kết nối thiết kế, triển khai, kiểm thử và tư duy vận hành.

## Đề xuất và kỳ vọng

1. **Cung cấp mẫu evidence theo milestone.** Một biểu mẫu thống nhất ghi mục tiêu, thay đổi source/cấu hình, lệnh kiểm thử, timestamp, môi trường và giới hạn còn lại sẽ giúp học viên viết Worklog và handover chính xác hơn.
2. **Phân biệt rõ trạng thái công việc.** Gắn nhãn planned, implemented, offline-tested, deployed, live-observed hoặc independently verified để tránh nhầm kết quả test local hay PR đang mở với bản sửa production.
3. **Tổ chức lab AWS end-to-end có kiểm soát.** Sandbox giới hạn quyền, guardrail chi phí và hướng dẫn teardown giúp học viên thực hành triển khai, observability, human review và kiểm tra health sau thay đổi mà không để sót tài nguyên.
4. **Bổ sung bài tập lỗi và recovery.** Các tình huống retry, event trùng, lỗi một phần, dead-letter queue và kết quả API bên ngoài chưa rõ sẽ giúp học viên hiểu những hành vi mà demo happy-path chưa thể hiện.
5. **Liên kết bài Workshop với phần triển khai và evidence.** Sơ đồ truy vết từ bài học tới kiến trúc, source file, test, đầu ra kỳ vọng và runbook sẽ giúp chuyển từ khái niệm sang xác minh dễ dàng hơn.
6. **Sắp xếp checkpoint review có cấu trúc.** Các buổi review ngắn về tiến độ kỹ thuật và evidence báo cáo giúp học viên phát hiện thiếu sót sớm, cải thiện cả chất lượng triển khai lẫn cách trình bày kết quả.

