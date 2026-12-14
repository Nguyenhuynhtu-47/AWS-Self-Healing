---
title: "Cloud Mastery x FCAJ: CloudOps"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Event Overview

**Date:** 12 December 2026  
**Venue:** Floor 26, Bitexco Financial Tower, Ho Chi Minh City, Vietnam  
**Collaboration:** FPT University and First Cloud AI Journey (FCAJ)  
**MC:** Xuân An

Cloud Mastery x FCAJ: CloudOps brought together four talks on secure releases, autonomous operations, network connectivity and resilience during an Availability Zone failure. The program also included the FCAJ-built “Đồng lòng diệt Boss” interactive game.

## Event Objectives

- Introduce enterprise CloudOps practices.
- Explain secure software release and deployment strategies.
- Explore autonomous Cloud Operations and self-healing concepts.
- Improve understanding of resilient AWS networking and multi-AZ architecture.

## Speakers

- **Duy Khánh — NAB:** “From Secure Code to Safe Release.” The available recap does not state a more specific job title.
- **Phuc Khang — FCAJ Member:** “Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS.”
- **Lê Lực — LPC Co., Ltd.** and **Duy Khiêm — Styl Solutions:** “VPC Peering & Transit Gateway: Connecting the Sky.” The recap does not specify their individual titles.
- **Đỗ Hoàng Hiếu — LPC Co., Ltd.:** “Collapse or Survive: Khi một Availability Zone (AZ) sập.” The available recap does not state a more specific job title.

## Key Highlights

1. **From Secure Code to Safe Release — Duy Khánh (NAB):** enterprise CloudOps, Shift-Left Security and Snyk, rolling / blue-green / canary deployment, feature flags and limiting downtime during releases.
2. **Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS — Phuc Khang (FCAJ Member):** Cloud Operations automation, Backstage and pull-request ephemeral environments, chaos engineering with AWS Fault Injection Service (AWS FIS), and the direction toward self-healing loops and Agentic Operations.
3. **VPC Peering & Transit Gateway: Connecting the Sky — Lê Lực (LPC Co., Ltd) and Duy Khiêm (Styl Solutions):** VPC and multi-account connectivity, VPC Peering, Transit Gateway, inspection VPC and hybrid cloud, with security and operating-cost tradeoffs.
4. **Collapse or Survive: Khi một Availability Zone (AZ) sập — Đỗ Hoàng Hiếu (LPC Co., Ltd):** gray failure, RTO / RPO / SLO, static stability and AWS ARC Zonal Shift.

The program recap also describes the “Đồng lòng diệt Boss” game, developed by the FCAJ team, with nearly 200 students participating and gifts for the top five players. I do not claim to have been among the top five or to have developed the platform.



<figure>
  <img src="/images/4-events/event3-1.jpg" alt="Photo from Cloud Mastery x FCAJ: CloudOps." loading="lazy" style="max-width:100%;height:auto;">
  <figcaption>Photo from Cloud Mastery x FCAJ: CloudOps.</figcaption>
</figure>

<figure>
  <img src="/images/4-events/event3-2.jpg" alt="Photo from Cloud Mastery x FCAJ: CloudOps." loading="lazy" style="max-width:100%;height:auto;">
  <figcaption>Photo from Cloud Mastery x FCAJ: CloudOps.</figcaption>
</figure>

## Key Takeaways and Personal Reflection

The talks broadened my view of CloudOps beyond deployment alone: release safety, network design, failure detection and recovery all shape the reliability of a service. The “Build, Heal, Break” session was especially relevant to my internship topic because it framed operations as a lifecycle in which systems are built, deliberately tested against failure, and improved to recover safely.

The other sessions added useful context around this idea. Secure-release controls relate to validating a proposed change before approval; VPC connectivity highlights the need to understand trust boundaries; and the AZ-resilience discussion shows why recovery objectives and failure assumptions should be explicit. These are conceptual connections, not claims that my internship project implements Snyk, AWS FIS, Backstage, Transit Gateway or ARC Zonal Shift.

## Relevance to My AWS Self-Healing Internship

This event had the closest technical connection to AWS Self-Healing. The project’s documented workflow detects a controlled Lambda failure, routes an alarm to an Orchestrator, collects bounded evidence and prepares a validated GitHub pull request for human review. The “Build, Heal, Break” session placed this kind of response within broader Automated Cloud Operations and Agentic Operations: incident detection and response can feed a self-healing workflow, while deliberate failure injection through Chaos Engineering can test how that workflow behaves. Our project uses a controlled failure scenario, but the available artifacts do not show an implemented AWS Fault Injection Service or a general-purpose chaos-engineering platform. This remains a limited remediation-proposal workflow—not a complete autonomous operations platform or AZ failover solution.

## References

- [Facebook event recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369377673827191/)

[← Previous event: AWS re:Invent Watch & Build Party](../4.2-aws-reinvent-2026-watch-build-party-ho-chi-minh-city/) · [Events Participated](../)
