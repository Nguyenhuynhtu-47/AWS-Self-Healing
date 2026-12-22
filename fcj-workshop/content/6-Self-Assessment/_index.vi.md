---
title: "Tự đánh giá"
aliases:
  - /vi/6-self-evaluation/
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Đây là phần nhìn lại của tôi về những kỹ năng đã phát triển trong kỳ thực tập AWS. Tôi dùng các công việc học tập và dự án làm ví dụ, đồng thời xác định những phần mình cần tiếp tục rèn luyện.

## Giới thiệu về bản tự đánh giá

Thời gian thực tập của tôi là **01/10/2026 – 20/12/2026**. Tôi dùng dự án AWS Self-Healing để kết nối kỹ thuật phần mềm với vận hành cloud: lỗi Lambda có kiểm soát tạo tín hiệu, Orchestrator thu thập evidence giới hạn, validation kiểm tra thay đổi đề xuất và con người review pull request trên GitHub. Quá trình này giúp tôi hiểu cách triển khai, quyền truy cập, kiểm thử và quyết định vận hành liên hệ với nhau.

## Tiêu chí tự đánh giá

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
|---:|---|---|:---:|:---:|:---:|
| 1 | Chuyên cần và Quản lý thời gian | Tôi sắp xếp công việc theo mốc tuần và học cách gắn ngày, evidence với trạng thái hoàn thành. Tôi cần duy trì ghi chép tiến độ đều đặn hơn. |  | X |  |
| 2 | Thái độ học tập và Tính chủ động | Tôi theo câu hỏi từ nền tảng AWS đến kiến trúc, mã nguồn, kiểm thử và handover, đồng thời dùng tài liệu để lấp khoảng trống kiến thức. | X |  |  |
| 3 | Hiểu biết về AWS | Tôi giải thích được vai trò Lambda, CloudWatch, EventBridge, IAM, SSM, DynamoDB và Bedrock trong dự án; tôi cần thực hành thêm với hành vi dịch vụ live. |  | X |  |
| 4 | Phát triển và Triển khai phần mềm | Tôi tiến bộ trong việc đọc ranh giới module Python, tài nguyên Terraform và liên hệ thay đổi với yêu cầu, kiểm thử. Tôi muốn thực hành thêm việc phụ trách một thành phần từ đầu đến cuối. |  | X |  |
| 5 | Kiểm thử và Xác minh | Tôi học cách dùng test và báo cáo để kiểm tra hành vi mong đợi, đồng thời nêu rõ khi kết quả là offline thay vì live. | X |  |  |
| 6 | Nhận thức về Bảo mật và An toàn | Tôi vận dụng tư duy least privilege, evidence có giới hạn, redaction, patch validation và human review khi phân tích workflow dự án. | X |  |  |
| 7 | Giải quyết vấn đề và Tư duy độ tin cậy | Tôi tìm hiểu event không hợp lệ, gửi trùng, retry, kết quả GitHub chưa rõ và failure queue; tôi muốn đào sâu bằng các bài thực hành dịch vụ thật. |  | X |  |
| 8 | Tài liệu hóa và Giao tiếp kỹ thuật | Tôi sắp xếp nội dung kỹ thuật thành kiến trúc, runbook và báo cáo song ngữ, có nêu giới hạn và bước xác minh. | X |  |  |
| 9 | Sử dụng Công cụ phát triển và Quản lý phiên bản | Tôi sử dụng GitHub, Python test và Terraform để theo dõi, giải thích thay đổi; tôi tiếp tục cải thiện quy trình review và troubleshooting. |  | X |  |
| 10 | Hợp tác và Giao tiếp | Tôi luyện chia sẻ ý tưởng kỹ thuật qua trao đổi dự án và hoạt động cộng đồng. Tôi muốn tự tin đóng góp hơn trong design review và làm việc cặp. |  | X |  |
| 11 | Trách nhiệm nghề nghiệp và Xử lý evidence | Tôi học cách phân biệt việc đã triển khai, test offline, hoạt động live được handover báo cáo và kết quả còn cần xác minh. | X |  |  |
| 12 | Tiến độ tổng thể và Sẵn sàng cải thiện | Tôi xây nền tảng hữu ích về hệ thống AWS event-driven và xác định bước tiếp theo trong vận hành live, kiểm thử reliability và ghi chép đồng thời. |  | X |  |

## Tự phản ánh

Dự án giúp tôi hiểu kỹ thuật cloud không chỉ là viết handler hay khai báo tài nguyên AWS. Tôi lần theo incident qua Lambda, CloudWatch, EventBridge và Orchestrator, sau đó xem xét IAM, evidence giới hạn, retry, state và bước review GitHub. Khi nhìn các phần này cùng nhau, tôi thấy reliability và security là một phần của triển khai.

Kiểm thử là một bài học quan trọng khác. Bộ test offline giúp tôi suy luận về validation, retry và nhánh lỗi; handover ghi riêng một lần chạy live Bedrock-to-GitHub pull request. Pull request chưa được merge, nên tôi học cách mô tả chính xác lần chạy đó và xem recovery của ứng dụng là kết quả riêng chưa được xác minh.

Tôi cũng học cách đặt giới hạn cho kỹ thuật có AI hỗ trợ. Hệ thống giới hạn evidence gửi tới model, kiểm tra response và patch, rồi dừng ở pull request cần con người review. Bước tiếp theo của tôi là thực hành thêm triển khai live được cấp quyền và kiểm tra recovery, đồng thời ghi lại công việc cá nhân theo ngày.

## Cần cải thiện

- **Kinh nghiệm vận hành AWS thực tế:** Tăng kinh nghiệm triển khai được cấp quyền, rà soát IAM, giám sát CloudWatch, cleanup và health check sau thay đổi; lưu evidence có ngày cho từng tuyên bố vận hành.
- **Kiểm thử hệ thống phân tán:** Mở rộng kiểm thử concurrency, retry, hết hạn lease, gửi trùng và kết quả API bên ngoài chưa rõ; sau đó đối chiếu hành vi test local với semantics thực tế của dịch vụ.
- **Observability và trao đổi incident:** Cải thiện liên kết giữa correlation ID, structured log, alarm, kết quả pull request và hướng dẫn khôi phục thủ công rõ ràng.
- **Xác minh bảo mật và xử lý evidence:** Xem redaction là một lớp bảo vệ; kiểm thử tình huống dữ liệu nhạy cảm thực tế và rà soát retention, quyền truy cập cùng ranh giới dịch vụ model.
- **Ghi chép công việc đồng thời:** Duy trì ghi chép hằng ngày hoặc hằng tuần khi công việc diễn ra để ngày thực hiện, đóng góp cá nhân, evidence và trạng thái dự án không phải dựng lại về sau.

## Thang đánh giá

- **Tốt:** Có thể hỗ trợ mức đánh giá bằng ví dụ nhất quán từ chính công việc của mình và giải thích giới hạn của evidence.
- **Khá:** Kinh nghiệm đang phát triển hoặc evidence mới chứng minh một phần; cần thực hành thêm để thể hiện tiêu chí một cách nhất quán.
- **Trung bình:** Cần thực hành đáng kể hoặc bổ sung evidence đáng tin cậy trước khi kết luận tiêu chí đã được thể hiện.

Các mức trên là tự đánh giá của tôi về quá trình học hiện tại, không phải đánh giá của mentor hoặc người hướng dẫn.
