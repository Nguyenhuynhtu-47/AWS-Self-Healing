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

I learned to view CloudOps as a full service lifecycle. A safe release, a clear network boundary, early failure detection and a defined recovery objective all influence whether a system can be operated reliably. The “Build, Heal, Break” session connected most directly to my internship because it linked automation with deliberate failure testing and continuous improvement.

I also connected the other sessions to practical design questions: how a change is checked before release, which networks can communicate, and what level of disruption a service is designed to tolerate. I used these questions to review the project’s human approval gate, IAM boundaries and failure-handling assumptions. The project does not implement the specific tools discussed in every talk.

## Relevance to My AWS Self-Healing Internship

This event gave me a useful lens for the AWS Self-Healing workflow I studied. The project routes a controlled Lambda failure through an alarm to an Orchestrator, limits the evidence it collects, validates a proposed patch and opens a pull request for human review. I now think of that flow as one bounded part of CloudOps: it can prepare a remediation proposal, while release approval, deployment and health verification remain separate steps. The project scenario is not a general chaos-engineering or Availability Zone failover system.

## References

- [Facebook event recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369377673827191/)
- [AWS Well-Architected: Automate responses to alarms](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel06-bp04.html)

[← Previous event: AWS re:Invent Watch & Build Party](../4.2-aws-reinvent-2026-watch-build-party-ho-chi-minh-city/) · [Events Participated](../)
