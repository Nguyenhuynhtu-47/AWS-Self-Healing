---
title: "Cloud Mastery x FCAJ: CloudOps"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Tổng quan sự kiện

**Ngày:** 12/12/2026  
**Địa điểm:** Tầng 26, Bitexco Financial Tower, Thành phố Hồ Chí Minh, Việt Nam  
**Đơn vị phối hợp:** Đại học FPT và First Cloud AI Journey (FCAJ)  
**MC:** Xuân An

Cloud Mastery x FCAJ: CloudOps gồm bốn phiên chia sẻ về phát hành an toàn, vận hành tự động, kết nối mạng và khả năng chống chịu khi Availability Zone gặp sự cố. Chương trình còn có trò chơi tương tác “Đồng lòng diệt Boss” do đội ngũ FCAJ phát triển.

## Các phiên chia sẻ và hoạt động

1. **From Secure Code to Safe Release — Duy Khánh (NAB):** CloudOps trong doanh nghiệp, Shift-Left Security và Snyk, rolling / blue-green / canary deployment, feature flag và giảm downtime khi phát hành.
2. **Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS — Phuc Khang (FCAJ Member):** tự động hóa Cloud Operations, Backstage và môi trường tạm theo pull request, chaos engineering với AWS Fault Injection Service (AWS FIS), cùng định hướng self-healing loop và Agentic Operations.
3. **VPC Peering & Transit Gateway: Connecting the Sky — Lê Lực (LPC Co., Ltd) và Duy Khiêm (Styl Solutions):** kết nối VPC và đa tài khoản, VPC Peering, Transit Gateway, inspection VPC, hybrid cloud và sự cân bằng giữa bảo mật với chi phí vận hành.
4. **Collapse or Survive: Khi một Availability Zone (AZ) sập — Đỗ Hoàng Hiếu (LPC Co., Ltd):** gray failure, RTO / RPO / SLO, static stability và AWS ARC Zonal Shift.

Recap chương trình cũng ghi nhận hoạt động “Đồng lòng diệt Boss” do đội ngũ FCAJ phát triển, với gần 200 sinh viên tham gia và quà dành cho top 5 người chơi. Tôi không khẳng định mình thuộc top 5 hoặc tham gia phát triển nền tảng.



<figure>
  <img src="/images/4-events/event3-1.jpg" alt="Photo from sự kiện Cloud Mastery x FCAJ: CloudOps." loading="lazy" style="max-width:100%;height:auto;">
  <figcaption>Ảnh tại sự kiện Cloud Mastery x FCAJ: CloudOps.</figcaption>
</figure>

<figure>
  <img src="/images/4-events/event3-2.jpg" alt="Photo from sự kiện Cloud Mastery x FCAJ: CloudOps." loading="lazy" style="max-width:100%;height:auto;">
  <figcaption>Ảnh tại sự kiện Cloud Mastery x FCAJ: CloudOps.</figcaption>
</figure>

## Bài học và cảm nhận cá nhân

Các phiên chia sẻ mở rộng góc nhìn của tôi về CloudOps: không chỉ có triển khai, mà cả an toàn khi phát hành, thiết kế mạng, phát hiện lỗi và khôi phục đều ảnh hưởng đến độ tin cậy của dịch vụ. Phiên “Build, Heal, Break” đặc biệt liên quan đến chủ đề thực tập vì mô tả vận hành như một vòng đời: xây dựng hệ thống, chủ động kiểm tra trước lỗi và cải thiện khả năng phục hồi an toàn.

Các phiên còn lại bổ sung bối cảnh hữu ích. Kiểm soát phát hành an toàn liên hệ với việc validation thay đổi trước khi phê duyệt; kết nối VPC nhấn mạnh việc hiểu trust boundary; còn nội dung về AZ cho thấy cần nêu rõ mục tiêu recovery và giả định lỗi. Đây là các liên hệ về mặt tư duy, không phải khẳng định dự án thực tập của tôi triển khai Snyk, AWS FIS, Backstage, Transit Gateway hay ARC Zonal Shift.

## Liên hệ với kỳ thực tập AWS Self-Healing

Đây là sự kiện có liên hệ chuyên môn gần nhất với AWS Self-Healing. Workflow được tài liệu dự án mô tả sẽ phát hiện lỗi Lambda có kiểm soát, gửi alarm tới Orchestrator, thu thập evidence trong phạm vi giới hạn và chuẩn bị GitHub pull request đã validation để con người review. Đây là workflow đề xuất remediation có phạm vi giới hạn — không phải nền tảng autonomous operations hoàn chỉnh, hệ thống chaos engineering hay giải pháp failover AZ. Phiên chia sẻ giúp tôi đặt ranh giới phát hiện và human review của dự án trong bức tranh rộng hơn về tự động hóa CloudOps.

## Tài liệu tham khảo

- [Bài recap sự kiện trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369377673827191/)

[← Sự kiện trước: AWS re:Invent Watch & Build Party](../4.2-aws-reinvent-2026-watch-build-party-ho-chi-minh-city/) · [Sự kiện đã tham gia](../)
