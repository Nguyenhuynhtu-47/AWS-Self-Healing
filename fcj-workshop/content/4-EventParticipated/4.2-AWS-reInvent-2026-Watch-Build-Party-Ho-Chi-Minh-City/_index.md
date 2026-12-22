---
title: "AWS re:Invent 2026 Watch & Build Party — Ho Chi Minh City"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Event Overview

**Date and time:** 05 December 2026, 09:00–12:00  
**Venue:** Floor 26, Bitexco Financial Tower, Ho Chi Minh City, Vietnam  
**Organizers:** IT An and Danh Hoàng Hiếu Nghị

I attended the re:Invent watch party and Kiro / AI-SDLC introduction, then joined the time-limited refurbished-device shop challenge. The 90-minute build made me practice moving from a feature brief to a small plan and deciding what to verify first.

## Event Objectives

- Share selected AWS re:Invent 2026 Kiro sessions.
- Introduce Kiro and the AI-SDLC approach.
- Provide hands-on experience through a time-limited full-stack application challenge.
- Encourage practical experimentation and peer learning.

## Speakers

The available event materials identify IT An and Danh Hoàng Hiếu Nghị as organizers. They do not provide verified names for the technical speakers or hosts of individual sessions; the organizers are therefore not presented here as speakers.

## Key Highlights

The program paired selected Kiro/re:Invent content with a 90-minute full-stack refurbished-device shop challenge, followed by a Lucky Spin, awards, and closing.

<figure>
  <img src="/images/4-events/event2-1.jpg" alt="Photo from the AWS re:Invent Watch & Build Party in Ho Chi Minh City." loading="lazy" style="max-width:100%;height:auto;">
  <figcaption>Photo from the AWS re:Invent Watch & Build Party in Ho Chi Minh City.</figcaption>
</figure>

## Challenge Brief and Repository Evidence

The organizer’s challenge brief called for a web shop for refurbished laptops, phones and tablets. The required scope covered product browsing and filtering, product details, cart and checkout, plus basic administration for products and orders. The repository README and requirements also specify a stack, seeded products, persistence and a prescribed Kiro/AgentWorks workflow.

The public challenge repository contains backend, frontend, end-to-end test and project-guidance materials. Its `SUBMISSION.md` reports a local development URL and passing counts of 25 pytest, 6 Vitest and 1 Playwright test, while also listing extras not implemented. Those test counts are submission claims, not independently rerun results; the localhost URL is not evidence of a public deployment. The repository does not establish my individual role or allow me to claim authorship of the whole product or a specific frontend/backend area.

## Key Takeaways and Personal Reflection

I learned to treat Kiro as a development aid inside a workflow: first understand the request, break it into manageable features, then inspect and test what the tool produces. Under a short deadline, clear requirements and early agreement on interfaces matter as much as typing speed. Reading the challenge repository afterward helped me see how requirements, implementation notes and tests support that process.

The exercise also reminded me to check what a test actually covers. A result reported by a submission, one rerun independently and a feature verified in a deployed environment are different levels of evidence.

## Relevance to My Internship

I connected the event exercise to my internship project through a shared engineering habit: keep AI-assisted output within a clear scope and review it before accepting it. In AWS Self-Healing, that means validating incident data and model responses, restricting patch paths and requiring a human-reviewed pull request. The shop challenge was a separate exercise; it helped me practice the development workflow, not test the AWS incident system.

## References

- [Luma event page](https://luma.com/2ji5zv18)
- [AWS Builder Center event listing](https://builder.aws.com/connect/event/4e30f835-e5e1-335e-824c-cb6f1d461f43)
- [Facebook event recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2356010368497255/)
- [Registration announcement](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2357176571713968/)
- [Challenge repository README](https://github.com/PhucTien2103/take-ownership/blob/main/README.md)
- [Challenge requirements](https://github.com/PhucTien2103/take-ownership/blob/main/docs/requirements.md)
- [Challenge submission](https://github.com/PhucTien2103/take-ownership/blob/main/SUBMISSION.md)
- [Challenge repository](https://github.com/PhucTien2103/take-ownership)

[← Previous event: AWS Student Community Day](../4.1-aws-student-community-day-vietnam-2026/) · [Events Participated](../) · [Next event: CloudOps →](../4.3-cloud-mastery-x-fcaj-cloudops/)
