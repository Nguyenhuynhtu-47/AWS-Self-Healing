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

The event combined a short watch-party program about Kiro sessions at AWS re:Invent 2026 with a hands-on, time-limited build challenge. Participants were introduced to Kiro and AI-SDLC, then invited to build a full-stack refurbished-device shop in a 90-minute mini-hackathon, followed by a Lucky Spin, awards and closing.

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

The practical session gave me a clearer view of AI-assisted development as a workflow rather than a single code-generation step. A time-boxed build still depends on turning a brief into manageable requirements, keeping the agent’s work grounded in the project, and checking the result with tests. The repository’s separate requirements, planning and implementation materials made that process visible, while its unimplemented extras were a useful reminder that a demo can have explicit limits.

I also took away that a passing test report should be read with its scope and source in mind. It matters whether a result is documented by a submission, rerun independently, or verified in a deployed environment.

## Relevance to My Internship

AWS Self-Healing uses structured input and response validation, bounded evidence, patch checks and a human-reviewed pull request. Those controls are relevant when AI participates in engineering work: a model-generated change should remain constrained, testable and reviewable. The event challenge was a separate web-shop exercise; it did not use or validate the AWS Self-Healing system, and the available repository evidence does not identify my personal implementation contribution.

## References

- [Luma event page](https://luma.com/2ji5zv18)
- [Facebook event recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2356010368497255/)
- [Registration announcement](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2357176571713968/)
- [Challenge repository README](https://github.com/PhucTien2103/take-ownership/blob/main/README.md)
- [Challenge requirements](https://github.com/PhucTien2103/take-ownership/blob/main/docs/requirements.md)
- [Challenge submission](https://github.com/PhucTien2103/take-ownership/blob/main/SUBMISSION.md)
- [Challenge repository](https://github.com/PhucTien2103/take-ownership)

[← Previous event: AWS Student Community Day](../4.1-aws-student-community-day-vietnam-2026/) · [Events Participated](../) · [Next event: CloudOps →](../4.3-cloud-mastery-x-fcaj-cloudops/)
