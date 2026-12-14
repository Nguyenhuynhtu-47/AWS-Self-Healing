---
title: "Week 7 Worklog"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Reporting period:** 12 Nov 2026 – 18 Nov 2026  
**Progress status:** `Evidence and model controls implemented; deployment state is separately reported`


## Week 7 Objectives

Prepare AWS deployment foundations by reviewing bootstrap state, IAM, Terraform dependencies, and safeguards.

## Tasks to be carried out this week

### Daily Worklog

<div class="worklog-table">

**Date and reconstruction note:** Start Date and Completion Date are calculated from the calendar weekdays (Monday–Friday) that fall within the existing reporting period above. A one-day activity has the same start and completion date. “Day 2”–“Day 6” are row labels, not weekday names. Daily task descriptions are editorial reconstructions from the existing weekly narrative and linked project artifacts; they are not contemporaneous timesheet records. The partial 17–20 December reporting period contains only Thursday 17 December and Friday 18 December as weekdays within the internship; weekend dates are not assigned work rows.

<table><thead><tr>
<th scope="col">Day</th>
<th scope="col">Task</th>
<th scope="col">Start Date</th>
<th scope="col">Completion Date</th>
<th scope="col">Reference Material</th>
</tr></thead><tbody>
<tr><td>Day 2</td><td>Inspect the separate Terraform bootstrap root and identify intended state resources.</td><td>12/11/2026</td><td>12/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform/bootstrap/">Terraform bootstrap</a></td></tr>
<tr><td>Day 3</td><td>Review remote-state settings, locking/versioning, and prerequisites for an authorized run.</td><td>13/11/2026</td><td>13/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/deployment.md">Deployment guide</a></td></tr>
<tr><td>Day 4</td><td>Review IAM policies and service permissions required by the application stack.</td><td>16/11/2026</td><td>16/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform/">Terraform configuration</a></td></tr>
<tr><td>Day 5</td><td>Trace dependencies among Lambda, alarms, EventBridge, queues, DynamoDB, and support resources.</td><td>17/11/2026</td><td>17/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform/">Terraform configuration</a></td></tr>
<tr><td>Day 6</td><td>Check readiness and cost/cleanup safeguards before treating deployment as complete.</td><td>18/11/2026</td><td>18/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">AWS deployment readiness</a></td></tr>
</tbody></table>

</div>

## Week 7 Achievements

Terraform/bootstrap artifacts and deployment guidance support this phase. Source presence alone is not evidence of AWS apply.

[← Week 6](../1.6-week6/) · [Week 8 →](../1.8-week8/)
