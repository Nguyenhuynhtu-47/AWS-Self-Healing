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
| **1. Working Environment** | My AWS internship gave me a practical setting to connect software development with cloud operations. Working through the Self-Healing project helped me see how infrastructure, event routing, code, tests and operational evidence fit together. |
| **2. Support from Mentor / Team Admin** | I learned best when goals, review points and expected evidence were clear. Regular short check-ins on architecture and progress would help me identify gaps earlier and ask more focused questions. |
| **3. Relevance of Work to Academic Major** | As a Software Engineering student, I found the project relevant to my major. It connected requirements and architecture with Python, Terraform, API integration, validation, testing, security controls and technical writing. |
| **4. Learning & Skill Development Opportunities** | I learned how Lambda, CloudWatch, EventBridge, IAM, Terraform state and Amazon Bedrock work together in an event-driven system. The project also taught me to separate offline test results, deployment evidence and live behavior. |
| **5. Company Culture & Team Spirit** | The community events and project work showed me the value of sharing technical knowledge and discussing design decisions. I would like more opportunities to present work in progress and learn from peers during review. |
| **6. Internship Policies / Benefits** | I learned to plan around scope, access permissions and cost limits when working with cloud resources. A concise guide to internship deliverables, review milestones and account-use rules would help students plan their work from the start. |

## Additional Questions

### 1. What did you find most satisfying during the internship/project?

What I found most satisfying was following one incident from a controlled Lambda failure to a GitHub pull request that a person can review. This helped me see how monitoring, event routing, code validation and human decision-making come together in a cloud workflow.

### 2. What was most challenging, and how was it addressed?

The most challenging topic was reasoning about asynchronous work and actions outside one transaction. Duplicate events, Lambda retries, DynamoDB coordination and GitHub pull-request creation can produce uncertain outcomes. I addressed this by following the code, tests and recovery notes together, then recording which behavior still needs live verification.

### 3. What would you change or recommend? Would you recommend this program to a friend?

I would define milestones and evidence requirements at the start, then reserve time for an authorized end-to-end run and post-change health check. I would recommend the program to a friend who wants practical cloud experience because the project connected design, implementation, testing and operational thinking.

## Suggestions and Expectations

1. **Provide a milestone-based evidence template.** A consistent record of the objective, source or configuration change, test command, timestamp, environment and remaining limitations would help participants write accurate Worklogs and handovers.
2. **Distinguish project states clearly.** Label work as planned, implemented, offline-tested, deployed, live-observed or independently verified. This prevents a local test result or open pull request from being mistaken for a production fix.
3. **Offer a controlled end-to-end AWS lab.** A permission-scoped sandbox, cost guardrails and a guided teardown would let learners practice deployment, observability, human review and post-change health checks without leaving resources behind.
4. **Add failure and recovery exercises.** Scenarios for retries, duplicate events, partial failures, dead-letter queues and uncertain external API outcomes would prepare learners for behavior that happy-path demonstrations do not show.
5. **Connect Workshop lessons to implementation and evidence.** A traceability map from each lesson to the architecture, source files, tests, expected output and runbook would make it easier to move from concept to verification.
6. **Schedule structured review checkpoints.** Short reviews of technical progress and report evidence would help learners catch gaps early and improve both implementation quality and final communication.

