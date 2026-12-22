---
title: "Self-Assessment"
aliases:
  - /6-self-evaluation/
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

This is my reflection on the skills I developed during the AWS internship. I use the project work and learning activities as examples, and I identify the areas where I still need more practice.

## Self-Assessment Introduction

My internship period was **01 October 2026 – 20 December 2026**. I used the AWS Self-Healing project to connect software engineering with cloud operations: a controlled Lambda failure creates a signal, an Orchestrator gathers limited evidence, validation checks the proposed change, and a person reviews the GitHub pull request. This work helped me understand how implementation, permissions, testing and operational decisions fit together.

## Self-Assessment Criteria

| No. | Criteria | Description | Good | Fair | Average |
|---:|---|---|:---:|:---:|:---:|
| 1 | Attendance and Time Management | I organized work around weekly milestones and learned to keep dates, evidence and completion status together. I can improve by recording progress consistently as I work. |  | X |  |
| 2 | Learning Attitude and Initiative | I followed questions from AWS fundamentals into the project architecture, source code, tests and handover, and used documentation to fill knowledge gaps. | X |  |  |
| 3 | Understanding of AWS Concepts | I can explain how Lambda, CloudWatch, EventBridge, IAM, SSM, DynamoDB and Bedrock fit into the project; I still need more hands-on practice with live service behavior. |  | X |  |
| 4 | Software Development and Implementation | I improved my ability to follow Python service boundaries and Terraform resources, and to connect changes with requirements and tests. I want more practice owning a component end to end. |  | X |  |
| 5 | Testing and Verification | I learned to use test cases and reports to check expected behavior and to state clearly when a result is offline rather than live. | X |  |  |
| 6 | Security and Safety Awareness | I applied least-privilege thinking, bounded evidence, redaction, patch validation and human review when analyzing the project workflow. | X |  |  |
| 7 | Problem-Solving and Reliability Thinking | I investigated invalid events, duplicates, retries, uncertain GitHub outcomes and failure queues; I want to deepen this through more service-level exercises. |  | X |  |
| 8 | Documentation and Technical Communication | I organized technical ideas into architecture, runbook and bilingual report material, with explicit limits and verification steps. | X |  |  |
| 9 | Use of Development Tools and Version Control | I used GitHub, Python tests and Terraform files to navigate and explain project changes; I am continuing to improve my review and troubleshooting workflow. |  | X |  |
| 10 | Collaboration and Communication | I practiced sharing technical ideas through project discussions and community learning. I want to contribute more confidently in design reviews and pair work. |  | X |  |
| 11 | Professional Responsibility and Handling of Evidence | I learned to distinguish implemented work, offline tests, handover-reported activity and outcomes that still need verification. | X |  |  |
| 12 | Overall Progress and Readiness to Improve | I built a useful foundation in AWS event-driven systems and identified clear next steps in live operations, reliability testing and contemporaneous record keeping. |  | X |  |

## Reflection

The project helped me understand that cloud engineering includes more than writing a handler or defining AWS resources. I had to follow the incident path across Lambda, CloudWatch, EventBridge and the Orchestrator, then consider IAM permissions, bounded evidence, retries, state and GitHub review. Seeing these pieces together made reliability and security concrete parts of implementation.

Testing was another important lesson. The offline suite gave me a way to reason about validation, retries and failure paths; the handover separately records a live Bedrock-to-GitHub pull-request run. The pull request was not merged, so I learned to describe that run accurately and keep application recovery as a separate, unverified outcome.

I also learned to place limits around AI-assisted engineering. The system limits the evidence sent to the model, checks the response and patch, and stops at a human-reviewed pull request. My next step is to gain more practice with authorized live deployment and recovery checks, while keeping a dated record of what I personally complete.

## Needs Improvement

- **Practical AWS operations:** Build more experience with authorized deployment, IAM review, CloudWatch monitoring, cleanup, and post-change health checks; retain dated evidence for each operational claim.
- **Distributed-system testing:** Extend testing around concurrency, retries, lease expiry, duplicate delivery, and ambiguous external API results, then compare local test behavior with actual service semantics.
- **Observability and incident communication:** Improve the connection between correlation identifiers, structured logs, alarms, pull-request outcomes, and clear manual recovery instructions.
- **Security validation and evidence handling:** Treat redaction as one layer of defense; test realistic sensitive-data cases and review retention, access controls, and model-service boundaries.
- **Contemporaneous work records:** Keep short daily notes so dates, my contribution, evidence and completion state are captured while the work is happening.

## Rating Key

- **Good:** I can support the rating with consistent examples from my own work and explain the limits of the evidence.
- **Fair:** I have developing experience or partial evidence and need more practice to demonstrate the criterion consistently.
- **Average:** I need substantial additional practice or reliable evidence before claiming the criterion is demonstrated.

The ratings are my self-assessment and describe my current learning, not a mentor or supervisor evaluation.
