---
title: "Week 6 Worklog"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Week 6 Worklog

**Reporting period:** 05 Nov 2026 – 11 Nov 2026  
**Progress status:** `Event/coordination controls implemented; offline verification reported at later checkpoints`

**Date note:** Task date ranges are editorial groupings within the supplied reporting window, organized from the Proposal and Workshop progression; they are not contemporaneous daily time records. For dated report/evidence entries, the table identifies a report checkpoint, not necessarily the time the underlying work was performed.

## Week 6 Objectives

Connect observability and coordination concepts: distinguish alarm routing, per-incident coordination, and the two different failure queues.

## Tasks to be carried out this week

Tasks are grouped into realistic work blocks; not every calendar day is represented as a working day.

### Daily Worklog

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Days 1–3 | Trace CloudWatch error metrics and the EventBridge alarm-state filter to the Orchestrator target. | 05/11/2026 | 07/11/2026 | [Incident Trigger & Observability](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.4-verification-and-testing/5.4.1-trigger-and-observability/) · [CloudWatch Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/cloudwatch.tf) · [EventBridge Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/eventbridge.tf) |
| Days 4–5 | Review conditional per-incident coordination and its documented limits; understand that TTL is cleanup and not an exactly-once guarantee. | 08/11/2026 | 09/11/2026 | [Coordination module](https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/coordination.py) · [Coordination tests](https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_coordination.py) |
| Days 6–7 | Compare EventBridge delivery DLQ with the Lambda asynchronous failure destination; review retention, protected-resource, and manual reconciliation guidance. | 10/11/2026 | 11/11/2026 | [EventBridge Terraform](https://github.com/mzanh289/AWS-Self-Healing/blob/main/terraform/eventbridge.tf) · [Recovery & Guardrails](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.5-recovery-and-guardrails/) · [Cost & Cleanup](https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.6-cleanup/) |

## Week 6 Achievements

**Project outcome — Implemented; offline checks reported later:** source defines alarm routing, a conditional coordination layer, and separate queues for delivery versus async-handler failures. Live retry/DLQ behavior is supported by later handover material, not independently rechecked here.

[← Worklog overview](../) · [Week 5](../1.5-week5/) · [Week 7 →](../1.7-week7/)
