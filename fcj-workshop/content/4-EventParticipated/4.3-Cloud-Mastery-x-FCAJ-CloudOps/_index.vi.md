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

## Mục tiêu sự kiện

- Giới thiệu các thực hành CloudOps trong doanh nghiệp.
- Giải thích chiến lược phát hành phần mềm và triển khai an toàn.
- Tìm hiểu Cloud Operations tự động và các khái niệm self-healing.
- Nâng cao hiểu biết về mạng AWS có khả năng chống chịu và kiến trúc multi-AZ.

## Diễn giả

- **Duy Khánh — NAB:** “From Secure Code to Safe Release.” Recap hiện có không nêu chức danh cụ thể hơn.
- **Phuc Khang — FCAJ Member:** “Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS.”
- **Lê Lực — LPC Co., Ltd.** và **Duy Khiêm — Styl Solutions:** “VPC Peering & Transit Gateway: Connecting the Sky.” Recap không nêu chức danh riêng của từng người.
- **Đỗ Hoàng Hiếu — LPC Co., Ltd.:** “Collapse or Survive: Khi một Availability Zone (AZ) sập.” Recap hiện có không nêu chức danh cụ thể hơn.

## Điểm nổi bật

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

Tôi học cách nhìn CloudOps như toàn bộ vòng đời dịch vụ. Phát hành an toàn, ranh giới mạng rõ, phát hiện lỗi sớm và mục tiêu recovery đều ảnh hưởng đến khả năng vận hành tin cậy. Phiên “Build, Heal, Break” liên hệ trực tiếp nhất với chủ đề thực tập vì kết nối tự động hóa, chủ động kiểm thử lỗi và cải tiến liên tục.

Tôi liên hệ các phiên còn lại với câu hỏi thiết kế thực tế: thay đổi được kiểm tra thế nào trước khi phát hành, mạng nào được phép kết nối và dịch vụ được thiết kế chịu mức gián đoạn nào. Tôi dùng các câu hỏi này để rà soát human approval gate, IAM boundary và giả định xử lý lỗi của dự án. Dự án không triển khai các công cụ cụ thể được nhắc trong mọi phiên.

## Liên hệ với kỳ thực tập AWS Self-Healing

Sự kiện cho tôi một góc nhìn hữu ích để hiểu workflow AWS Self-Healing. Dự án chuyển lỗi Lambda có kiểm soát qua alarm tới Orchestrator, giới hạn evidence thu thập, validation bản vá đề xuất và mở pull request để con người review. Tôi nhìn đây là một phần có giới hạn của CloudOps: workflow có thể chuẩn bị đề xuất remediation, còn phê duyệt phát hành, triển khai và xác minh health là các bước riêng. Kịch bản dự án không phải nền tảng chaos engineering tổng quát hay giải pháp failover Availability Zone.

## Tài liệu tham khảo

- [Bài recap sự kiện trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369377673827191/)
- [AWS Well-Architected: Tự động phản hồi alarm](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel06-bp04.html)

[← Sự kiện trước: AWS re:Invent Watch & Build Party](../4.2-aws-reinvent-2026-watch-build-party-ho-chi-minh-city/) · [Sự kiện đã tham gia](../)
