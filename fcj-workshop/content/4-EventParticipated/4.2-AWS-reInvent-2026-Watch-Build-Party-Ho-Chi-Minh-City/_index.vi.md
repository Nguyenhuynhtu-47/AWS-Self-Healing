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

Sự kiện kết hợp phần theo dõi nhanh các session về Kiro tại AWS re:Invent 2026 với thử thách xây dựng sản phẩm trong thời gian giới hạn. Người tham dự được giới thiệu về Kiro và AI-SDLC, sau đó là thử thách xây dựng cửa hàng thiết bị tân trang full-stack trong mini-hackathon 90 phút, tiếp nối bằng Lucky Spin, trao giải và bế mạc.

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

Phần thực hành giúp tôi hình dung rõ hơn phát triển có AI hỗ trợ là một quy trình chứ không chỉ là bước sinh mã. Ngay cả khi thời gian giới hạn, vẫn cần chuyển đề bài thành yêu cầu có thể quản lý, giữ công việc của agent bám theo dự án và kiểm tra kết quả bằng test. Các tài liệu requirements, planning và implementation riêng trong repository làm quy trình này dễ quan sát hơn; những phần mở rộng chưa làm cũng nhắc tôi rằng sản phẩm demo cần nêu rõ giới hạn.

Tôi cũng rút ra rằng cần đọc kết quả test cùng phạm vi và nguồn của nó: kết quả do submission tự báo cáo, kết quả được chạy lại độc lập và kết quả được xác minh trên môi trường đã deploy là những mức evidence khác nhau.

## Liên hệ với kỳ thực tập

AWS Self-Healing sử dụng validation cho input/response, evidence có giới hạn, kiểm tra patch và pull request cần con người review. Những biện pháp này có liên quan khi dùng AI trong công việc kỹ thuật: thay đổi do model đề xuất cần có giới hạn, kiểm thử được và review được. Thử thách tại sự kiện là một bài tập web shop riêng biệt; bài tập đó không sử dụng hay xác minh hệ thống AWS Self-Healing, và repository hiện có không xác định phần triển khai cá nhân của tôi.

## Tài liệu tham khảo

- [Trang sự kiện Luma](https://luma.com/2ji5zv18)
- [Bài recap trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2356010368497255/)
- [Thông báo đăng ký](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2357176571713968/)
- [README của repository thử thách](https://github.com/PhucTien2103/take-ownership/blob/main/README.md)
- [Tài liệu requirements](https://github.com/PhucTien2103/take-ownership/blob/main/docs/requirements.md)
- [Submission của thử thách](https://github.com/PhucTien2103/take-ownership/blob/main/SUBMISSION.md)
- [Repository thử thách](https://github.com/PhucTien2103/take-ownership)

[← Sự kiện trước: AWS Student Community Day](../4.1-aws-student-community-day-vietnam-2026/) · [Sự kiện đã tham gia](../) · [Sự kiện tiếp theo: CloudOps →](../4.3-cloud-mastery-x-fcaj-cloudops/)
