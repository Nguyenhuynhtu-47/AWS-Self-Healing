---
title: "AWS re:Invent 2026 Watch & Build Party — Ho Chi Minh City"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Tổng quan sự kiện

**Ngày và giờ:** 05/12/2026, 09:00–12:00  
**Địa điểm:** Tầng 26, Bitexco Financial Tower, Thành phố Hồ Chí Minh, Việt Nam  
**Đơn vị tổ chức:** IT An và Danh Hoàng Hiếu Nghị

Tôi tham dự phần xem nội dung nổi bật từ re:Invent và giới thiệu Kiro / AI-SDLC, sau đó tham gia thử thách cửa hàng thiết bị tân trang trong 90 phút. Bài tập giúp tôi luyện cách chuyển yêu cầu thành kế hoạch nhỏ và chọn phần cần kiểm tra trước.

## Mục tiêu sự kiện

- Chia sẻ một số session Kiro chọn lọc từ AWS re:Invent 2026.
- Giới thiệu Kiro và cách tiếp cận AI-SDLC.
- Tạo cơ hội thực hành qua thử thách xây dựng ứng dụng full-stack trong thời gian giới hạn.
- Khuyến khích thử nghiệm thực tế và học hỏi lẫn nhau.

## Diễn giả

Tài liệu sự kiện hiện có ghi nhận IT An và Danh Hoàng Hiếu Nghị là ban tổ chức. Tài liệu không cung cấp tên đã xác minh của diễn giả kỹ thuật hoặc người dẫn từng session; vì vậy không gán vai trò diễn giả cho ban tổ chức.

## Điểm nổi bật

Chương trình kết hợp nội dung Kiro/re:Invent chọn lọc với thử thách xây dựng cửa hàng thiết bị tân trang full-stack trong 90 phút, sau đó là Lucky Spin, trao giải và bế mạc.

<figure>
  <img src="/images/4-events/event2-1.jpg" alt="Photo from sự kiện AWS re:Invent Watch & Build Party ở Thành phố Hồ Chí Minh." loading="lazy" style="max-width:100%;height:auto;">
  <figcaption>Ảnh tại sự kiện AWS re:Invent Watch & Build Party ở Thành phố Hồ Chí Minh.</figcaption>
</figure>

## Đề bài và evidence từ repository

Đề bài của ban tổ chức yêu cầu xây dựng cửa hàng trực tuyến bán laptop, điện thoại và máy tính bảng đã qua tân trang. Phạm vi bắt buộc gồm duyệt và lọc sản phẩm, trang chi tiết, giỏ hàng và checkout, cùng chức năng quản trị cơ bản cho sản phẩm và đơn hàng. README và tài liệu requirements của repository cũng nêu stack, dữ liệu sản phẩm mẫu, persistence và quy trình Kiro/AgentWorks được yêu cầu.

Repository công khai có tài liệu hướng dẫn dự án, backend, frontend và kiểm thử end-to-end. `SUBMISSION.md` tự báo cáo URL chạy local và các số liệu 25 pytest, 6 Vitest, 1 Playwright test đạt; tài liệu cũng liệt kê một số phần mở rộng chưa được triển khai. Các số test này là nội dung do submission báo cáo, chưa được chạy lại độc lập; URL localhost không chứng minh sản phẩm đã được deploy công khai. Repository không xác nhận vai trò cá nhân của tôi, nên tôi không nhận là tác giả toàn bộ sản phẩm hoặc tự gán mình phụ trách frontend/backend.

## Bài học và cảm nhận cá nhân

Tôi học cách dùng Kiro như một công cụ hỗ trợ trong quy trình phát triển: hiểu yêu cầu, chia thành tính năng vừa sức, rồi kiểm tra và thử nghiệm kết quả do công cụ tạo ra. Khi thời gian ngắn, yêu cầu rõ và thống nhất sớm về giao diện giữa các phần quan trọng không kém tốc độ viết mã. Đọc repository thử thách sau sự kiện giúp tôi thấy vai trò của tài liệu yêu cầu, kế hoạch và test.

Tôi cũng nhớ cần xem test bao phủ điều gì. Kết quả do submission báo cáo, kết quả được chạy lại độc lập và tính năng được xác minh trên môi trường đã deploy là các mức evidence khác nhau.

## Liên hệ với kỳ thực tập

Tôi liên hệ bài tập với dự án thực tập qua một nguyên tắc chung: giới hạn đầu ra do AI hỗ trợ và review trước khi chấp nhận. Trong AWS Self-Healing, điều đó thể hiện qua validation dữ liệu incident và phản hồi model, giới hạn đường dẫn patch và pull request cần người review. Thử thách cửa hàng là bài tập riêng; nó giúp tôi thực hành quy trình phát triển, không phải kiểm thử hệ thống incident AWS.

## Tài liệu tham khảo

- [Trang sự kiện Luma](https://luma.com/2ji5zv18)
- [Trang sự kiện AWS Builder Center](https://builder.aws.com/connect/event/4e30f835-e5e1-335e-824c-cb6f1d461f43)
- [Bài recap trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2356010368497255/)
- [Thông báo đăng ký](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2357176571713968/)
- [README của repository thử thách](https://github.com/PhucTien2103/take-ownership/blob/main/README.md)
- [Tài liệu requirements](https://github.com/PhucTien2103/take-ownership/blob/main/docs/requirements.md)
- [Submission của thử thách](https://github.com/PhucTien2103/take-ownership/blob/main/SUBMISSION.md)
- [Repository thử thách](https://github.com/PhucTien2103/take-ownership)

[← Sự kiện trước: AWS Student Community Day](../4.1-aws-student-community-day-vietnam-2026/) · [Sự kiện đã tham gia](../) · [Sự kiện tiếp theo: CloudOps →](../4.3-cloud-mastery-x-fcaj-cloudops/)
