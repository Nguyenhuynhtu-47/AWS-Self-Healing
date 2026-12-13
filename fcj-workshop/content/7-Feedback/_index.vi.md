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
| **1. Môi trường làm việc** | Tài liệu dự án cho tôi một bối cảnh kỹ thuật thực tế để tìm hiểu quy trình cloud hoàn chỉnh: hạ tầng, định tuyến sự kiện, logic ứng dụng, validation và evidence vận hành. Tài liệu không ghi nhận môi trường làm việc hằng ngày nên tôi không dùng chúng để nhận xét điều kiện tại nơi làm việc. |
| **2. Sự hỗ trợ từ Mentor / Team Admin** | Repository không ghi lại tương tác với mentor hoặc team admin. Vì vậy, chỉ dựa trên các artifact này thì tôi chưa thể đánh giá công bằng tần suất hay chất lượng hỗ trợ; phần trải nghiệm cá nhân này cần được tôi xác nhận. |
| **3. Mức độ liên quan của công việc với chuyên ngành** | Là sinh viên Kỹ thuật phần mềm, tôi thấy dự án liên quan trực tiếp đến chuyên ngành. Dự án kết nối yêu cầu và kiến trúc với dịch vụ Python, Terraform, tích hợp API, kiểm tra đầu vào, kiểm thử, kiểm soát bảo mật và tài liệu kỹ thuật. |
| **4. Cơ hội học tập và phát triển kỹ năng** | Công việc giúp tôi nhìn Lambda, CloudWatch, EventBridge, IAM, Terraform remote state và Amazon Bedrock như các thành phần của một hệ thống hướng sự kiện, thay vì các dịch vụ tách rời. Dự án cũng làm rõ ranh giới giữa test offline, evidence triển khai và chạy live: test local đạt hoặc PR được mở chưa đủ chứng minh dịch vụ đã phục hồi. |
| **5. Văn hóa công ty và tinh thần đội nhóm** | Các file dự án ghi lại quyết định kỹ thuật và deliverable, không mô tả văn hóa nơi làm việc hoặc cách đồng nghiệp phối hợp. Tôi không suy luận trải nghiệm nhóm tích cực hay tiêu cực từ các tài liệu đó; phần này cần tôi xác nhận trực tiếp. |
| **6. Chính sách / quyền lợi thực tập** | Tài liệu dự án không xác nhận chính sách thực tập, phụ cấp, quyền lợi hay điều khoản làm việc. Tôi không đưa ra nhận định về những nội dung này thay vì suy ra từ việc tham gia chương trình. |

## Câu hỏi bổ sung

### 1. Điều gì khiến bạn hài lòng nhất trong kỳ thực tập/dự án?

Điều tôi thấy hài lòng nhất là được nhìn các thành phần trong quy trình xử lý incident kết nối với nhau như thế nào — từ lỗi Lambda có kiểm soát và tín hiệu CloudWatch, qua EventBridge và Orchestrator, đến đề xuất thay đổi đã được validation trong GitHub pull request. Bài học hữu ích nhất là điểm dừng của automation: hệ thống có thể chuẩn bị một đề xuất để review, nhưng con người vẫn chịu trách nhiệm phê duyệt và các bước triển khai, kiểm tra health sau đó.

### 2. Điều gì khó khăn nhất và đã được xử lý ra sao?

Phần khó nhất đối với tôi là suy luận hành vi giữa các dịch vụ bất đồng bộ và side effect bên ngoài. Event bị gửi trùng, Lambda retry, điều phối bằng DynamoDB và tạo GitHub PR không nằm trong cùng một transaction; vì thế kết quả chưa rõ cần được quản lý trạng thái cẩn thận và đôi khi phải đối soát thủ công. Tôi tìm hiểu thiết kế bằng cách lần theo source module, test và hướng dẫn recovery cùng nhau, đồng thời tách kết quả kiểm thử offline khỏi nhận định về hành vi AWS live. Đây là phần mô tả ở cấp dự án, không khẳng định tôi đã tự xử lý một incident production cụ thể.

### 3. Bạn sẽ thay đổi hoặc đề xuất điều gì? Bạn có giới thiệu chương trình này cho bạn bè không?

Tôi sẽ làm rõ các checkpoint và yêu cầu evidence ngay từ đầu, đồng thời dành thời gian cho một lần chạy end-to-end được cấp quyền và xác minh health sau thay đổi. Tôi sẽ giới thiệu chương trình cho một người bạn quan tâm đến kỹ thuật cloud thực hành, nhất là khi mỗi dự án kết hợp triển khai thực tế với review gate và báo cáo dựa trên evidence. Nhận định này dựa trên giá trị tôi thấy ở dự án và cần được đối chiếu với trải nghiệm tổng thể thực tế của tôi.

## Đề xuất và kỳ vọng

1. **Cung cấp mẫu evidence theo milestone.** Một biểu mẫu thống nhất ghi mục tiêu, thay đổi source/cấu hình, lệnh kiểm thử, timestamp, môi trường và giới hạn còn lại sẽ giúp học viên viết Worklog và handover chính xác hơn.
2. **Phân biệt rõ trạng thái công việc.** Gắn nhãn planned, implemented, offline-tested, deployed, live-observed hoặc independently verified để tránh nhầm kết quả test local hay PR đang mở với bản sửa production.
3. **Tổ chức lab AWS end-to-end có kiểm soát.** Sandbox giới hạn quyền, guardrail chi phí và hướng dẫn teardown giúp học viên thực hành triển khai, observability, human review và kiểm tra health sau thay đổi mà không để sót tài nguyên.
4. **Bổ sung bài tập lỗi và recovery.** Các tình huống retry, event trùng, lỗi một phần, dead-letter queue và kết quả API bên ngoài chưa rõ sẽ giúp học viên hiểu những hành vi mà demo happy-path chưa thể hiện.
5. **Liên kết bài Workshop với phần triển khai và evidence.** Sơ đồ truy vết từ bài học tới kiến trúc, source file, test, đầu ra kỳ vọng và runbook sẽ giúp chuyển từ khái niệm sang xác minh dễ dàng hơn.
6. **Sắp xếp checkpoint review có cấu trúc.** Các buổi review ngắn về tiến độ kỹ thuật và evidence báo cáo giúp học viên phát hiện thiếu sót sớm, cải thiện cả chất lượng triển khai lẫn cách trình bày kết quả.

> **Xác nhận của tác giả:** Nội dung trên dựa trên tài liệu dự án. Trước khi nộp, tôi cần xác nhận các ý về mức độ hài lòng, khó khăn và việc giới thiệu chương trình có đúng trải nghiệm của mình không; chỉ bổ sung chi tiết trực tiếp về môi trường làm việc, hỗ trợ từ mentor/nhóm, văn hóa đội ngũ hoặc quyền lợi thực tập nếu tôi muốn chia sẻ.
