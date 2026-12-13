---
title: "Sharing and Feedback"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

# Sharing and Feedback

> **Personalize before submission.** This draft is grounded in the Workshop and project materials available in the repository. It does not claim unrecorded mentor feedback, meetings, company culture, or personal experiences. Replace or remove any first-person statement that does not reflect what you actually experienced.

## Overall evaluation

| Aspect | Reflection / feedback |
|---|---|
| Internship content | The AWS Self-Healing project provides a concrete path through event-driven architecture, Lambda, observability, Terraform, evidence handling and a human-reviewed remediation proposal. The Workshop is strongest when each concept is connected to a source file, runbook or test. |
| Technical learning | The materials make useful distinctions between mock/offline tests and AWS integrations. The project also illustrates that a generated patch or open PR is not equivalent to a merged fix or recovered service. More guided practice with authorized cloud verification would make the learning outcome clearer. |
| Guidance and supervision | No mentor or supervisor interaction is evidenced in the repository. Add a factual personal account of the guidance received, including what was helpful and what could be clearer; do not infer feedback from project documents. |
| Work environment and communication | The available artifacts do not establish the day-to-day work environment, team communication or meeting experience. Personalize this section with specific, non-confidential examples if appropriate. |
| Resources and learning support | The bilingual Workshop, architecture material, deployment guidance, tests and recovery documentation provide reusable learning resources. A single navigation map linking each lesson to its code, expected output and verification status would make them easier to follow. |
| Overall experience | The project offers a useful end-to-end case study in safe automation and operational limits. The report should present the live handover result as reported evidence and keep independent verification, PR merge and service recovery explicitly separate. Personal satisfaction and overall rating are for the author to supply. |

## Additional questions

### 1. What was most valuable in the internship/project?

**Draft response:** The most valuable learning point is the distinction between detecting an incident, proposing a bounded change, getting human approval, and confirming recovery after deployment. The project materials show that safety controls and operational evidence are as important as the model-generated diagnosis. Add a concrete personal example of a task or lesson that was especially valuable to you.

### 2. What was most challenging, and how was it addressed?

**Draft response:** A central technical challenge is reasoning about failure across asynchronous services and external side effects—for example, duplicate events, retries, coordination leases, or an ambiguous GitHub PR creation result. The repository addresses these through validation, tests, status handling and documented manual recovery, but offline tests do not establish all live service behavior. Replace this with the challenge you personally encountered and the steps you actually took.

### 3. What would you change or recommend?

**Draft response:** Keep a dated weekly work record from the start, attach evidence to each milestone, and schedule a separate authorized end-to-end verification window. Explicitly record the PR state, whether the change was merged, the deployment version, post-change health evidence, cleanup and any remaining risks. This would make the final report easier to audit without conflating planned work, offline checks and live outcomes.

## Suggestions and expectations for the First Cloud Journey program

1. **Provide a milestone evidence template.** For each phase, record objective, implementation link, test command/result, environment (local or AWS), timestamp, owner/approval, and remaining limitation.
2. **Teach verification boundaries explicitly.** Label examples as planned, implemented, offline-verified, deployed, live-observed, or independently verified. Explain what evidence is needed before claiming recovery.
3. **Include a controlled end-to-end lab.** With authorized sandbox access and cost guardrails, guide learners through a deployment, one observable test, a human-reviewed PR, post-change health check, and teardown. Keep the mock-only path available where cloud access is unavailable.
4. **Add failure and recovery exercises.** Cover duplicate delivery, partial failure, retry/DLQ handling, uncertain external API outcomes, idempotency limits and manual reconciliation.
5. **Improve bilingual navigation and traceability.** Link each Workshop lesson to prerequisites, architecture, source modules, test coverage, runbooks and cleanup steps; keep English and Vietnamese versions aligned.
6. **Clarify review and feedback checkpoints.** If the program includes mentor reviews, state when to request them and how learners should record agreed actions. Add only feedback that was actually received.

> **Items requiring the author's input:** actual mentor/supervisor experience, workplace and team experience, personal satisfaction, the author's most valuable lesson and challenge, and any feedback received. No third-party feedback has been invented here.