---
title: "Week 2 Worklog"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Week 2 Worklog

**Reporting period:** 08 Oct 2026 – 14 Oct 2026  
**Progress status:** `Architecture documented; weekly allocation reconstructed`

**Date note:** Task date ranges are editorial groupings within the supplied reporting window, organized from the Proposal and Workshop progression; they are not contemporaneous daily time records. For dated report/evidence entries, the table identifies a report checkpoint, not necessarily the time the underlying work was performed.

## Week 2 Objectives

Build a clear mental model of the serverless, event-driven path and identify the AWS, application, GitHub, and human-review boundaries.

## Tasks to be carried out this week

Tasks are grouped into realistic work blocks; not every calendar day is represented as a working day.

### Daily Worklog

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Days 1–3 | Trace the conceptual path from a Demo Lambda error through CloudWatch Alarm and EventBridge to the Orchestrator. | 08/10/2026 | 10/10/2026 | [Workshop overview](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.1-workshop-overview/) · [CloudWatch Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/cloudwatch.tf) · [EventBridge Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/eventbridge.tf) |
| Days 4–5 | Separate application components (validation, evidence collection, model adapter) from AWS resources and the external GitHub API. | 11/10/2026 | 12/10/2026 | [Orchestrator source](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py) · [Project summary](https://github.com/mzanh289/AWS-Self-Healing/blob/main/summary.md) |
| Days 6–7 | Review where the automated workflow stops and why a reviewer is still required before a change is accepted. | 13/10/2026 | 14/10/2026 | [Proposal](https://mzanh289.github.io/AWS-Self-Healing/2-proposal/) · [Workshop overview](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.1-workshop-overview/) |

## Week 2 Achievements

**Project outcome — Implemented:** the Proposal and Workshop describe a source-backed event flow and trust boundaries. The architecture does not include automatic merge, Terraform apply, or post-fix health confirmation. The date-to-week mapping is an editorial reconstruction.

[← Worklog overview](../) · [Week 1](../1.1-week1/) · [Week 3 →](../1.3-week3/)
