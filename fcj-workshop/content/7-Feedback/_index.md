---
title: "Sharing and Feedback"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Overall Evaluation

| Aspect | Reflection |
|---|---|
| **1. Working Environment** | The project materials gave me a practical technical setting to study a complete cloud workflow: infrastructure, event routing, application logic, validation and operational evidence. They do not document the day-to-day workplace, so I cannot use them to make claims about office conditions. |
| **2. Support from Mentor / Team Admin** | The repository does not record mentor or team-admin interactions. I therefore cannot fairly describe the frequency or quality of support from those artifacts alone; my personal account of this aspect remains to be confirmed. |
| **3. Relevance of Work to Academic Major** | As a Software Engineering student, I found the project closely related to my major. It connects requirements and architecture with Python services, Terraform, API integration, input validation, testing, security controls and technical documentation. |
| **4. Learning & Skill Development Opportunities** | The work helped me connect AWS Lambda, CloudWatch, EventBridge, IAM, remote Terraform state and Amazon Bedrock as parts of one event-driven system rather than isolated services. It also made the boundaries between offline tests, deployment evidence and live execution important: a passing local suite or an opened PR alone cannot prove that a service has recovered. |
| **5. Company Culture & Team Spirit** | Project files describe technical decisions and deliverables, not the workplace culture or the way colleagues collaborate. I have not inferred a positive or negative team experience from those materials; this part needs my direct confirmation. |
| **6. Internship Policies / Benefits** | The project documentation does not establish internship policies, allowances, benefits or other employment terms. I have left those matters uncharacterized rather than infer them from participation in the program. |

## Additional Questions

### 1. What did you find most satisfying during the internship/project?

What I found most satisfying was seeing how the pieces of an incident workflow fit together—from a controlled Lambda failure and its CloudWatch signal, through EventBridge and the Orchestrator, to a validated change proposal in a GitHub pull request. The most useful insight was the stopping point: automation can prepare a reviewable proposal, while a person remains responsible for approval and the later deployment and health check.

### 2. What was most challenging, and how was it addressed?

The hardest part for me to reason about was the behavior between asynchronous services and external side effects. Duplicate event delivery, Lambda retries, DynamoDB coordination and GitHub PR creation do not form one transaction, so an ambiguous result needs deliberate status handling and sometimes manual reconciliation. I worked through the design by tracing the source modules, tests and recovery guidance together, while keeping offline test results separate from claims about live AWS behavior. This is a project-level account, not a claim that a particular production incident was personally resolved.

### 3. What would you change or recommend? Would you recommend this program to a friend?

I would make the project checkpoints and evidence expectations explicit from the beginning, then reserve time for an authorized end-to-end run and post-change health verification. I would recommend the program to a friend interested in practical cloud engineering, especially if each project pairs hands-on implementation with clear review gates and evidence-based reporting. The recommendation reflects the value I see in this project and should be confirmed against my overall personal experience.

## Suggestions and Expectations

1. **Provide a milestone-based evidence template.** A consistent record of the objective, source or configuration change, test command, timestamp, environment and remaining limitations would help participants write accurate Worklogs and handovers.
2. **Distinguish project states clearly.** Label work as planned, implemented, offline-tested, deployed, live-observed or independently verified. This prevents a local test result or open pull request from being mistaken for a production fix.
3. **Offer a controlled end-to-end AWS lab.** A permission-scoped sandbox, cost guardrails and a guided teardown would let learners practice deployment, observability, human review and post-change health checks without leaving resources behind.
4. **Add failure and recovery exercises.** Scenarios for retries, duplicate events, partial failures, dead-letter queues and uncertain external API outcomes would prepare learners for behavior that happy-path demonstrations do not show.
5. **Connect Workshop lessons to implementation and evidence.** A traceability map from each lesson to the architecture, source files, tests, expected output and runbook would make it easier to move from concept to verification.
6. **Schedule structured review checkpoints.** Short reviews of technical progress and report evidence would help learners catch gaps early and improve both implementation quality and final communication.

> **Author confirmation:** The reflections above draw on the documented project. Before submission, I should confirm that the satisfaction, challenge and recommendation statements match my own experience, and add only firsthand details about the work environment, mentor/team support, team culture or internship benefits if I wish to describe them.
