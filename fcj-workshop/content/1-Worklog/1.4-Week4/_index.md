---
title: "Week 4 Worklog"
date: 2026-12-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Reporting period:** 22 Oct 2026 – 28 Oct 2026  
**Progress status:** `Infrastructure design implemented in repository; week allocation reconstructed`


## Week 4 Objectives

Understand how the application and bootstrap Terraform roots describe infrastructure, configuration, IAM intent, and state-management choices.

## Tasks to be carried out this week

### Daily Worklog

<div class="worklog-table">

**Daily-entry note:** The five Day 2–Day 6 entries below are editorial reconstructions from the existing weekly narrative and linked project artifacts, not contemporaneous timesheet records. Exact task-level dates were not available, so dates are marked “Not recorded”; the reporting period above is preserved. Report dates identify evidence checkpoints, not necessarily when the underlying work occurred.

<table><thead><tr>
<th scope="col">Day</th>
<th scope="col">Task</th>
<th scope="col">Start Date</th>
<th scope="col">Completion Date</th>
<th scope="col">Reference Material</th>
</tr></thead><tbody>
<tr><td>Day 2</td><td>Inspect the Terraform application and bootstrap roots to understand which resources belong to state setup and which belong to the application stack.</td><td>Not recorded</td><td>Not recorded</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform">Terraform</a></td></tr>
<tr><td>Day 3</td><td>Review how the infrastructure configuration represents the demo and Orchestrator Lambdas and their execution roles.</td><td>Not recorded</td><td>Not recorded</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/terraform">Terraform</a></td></tr>
<tr><td>Day 4</td><td>Trace the configured alarm, EventBridge, queue, and notification resources to their documented responsibilities.</td><td>Not recorded</td><td>Not recorded</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture.vi en.md</a></td></tr>
<tr><td>Day 5</td><td>Review remote-state and deployment prerequisites; keep source configuration distinct from evidence of a live apply.</td><td>Not recorded</td><td>Not recorded</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/deployment.md">Deployment.md</a></td></tr>
<tr><td>Day 6</td><td>Record infrastructure validation and deployment claims with the scope stated in their dated reports rather than inferring a deployment from Terraform files.</td><td>Not recorded</td><td>Not recorded</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/planning/terraform-state-backend.md">Terraform state backend.md</a></td></tr>
</tbody></table>

</div>

## Week 4 Achievements

**Project outcome — Implemented / partially completed:** application Terraform and a separate bootstrap design exist. Readiness reports distinguish local/static configuration from deployed infrastructure; bootstrap/state work was not established by the early offline snapshots.

[← Worklog overview](../) · [Week 3](../1.3-week3/) · [Week 5 →](../1.5-week5/)
