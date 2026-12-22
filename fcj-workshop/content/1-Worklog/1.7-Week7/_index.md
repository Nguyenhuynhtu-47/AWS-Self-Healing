---
title: "Week 7 Worklog"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
**Reporting period:** 12 Nov 2026 – 18 Nov 2026  
**Progress status:** `Learning focus — Preparing Terraform state and permissions`

## Week 7 Objectives

I focused on the prerequisites for a repeatable deployment. I wanted to know where Terraform keeps its record of resources and how to recognize a plan aimed at the wrong environment.

## Tasks to be carried out this week

### Daily Worklog

<div class="worklog-table">

**Note:** Daily entries group my learning topics retrospectively within the internship calendar. The reports describe team results. Week 12 retains the planned activities from the last available update.

<table><thead><tr>
<th scope="col">Day</th>
<th scope="col">Task</th>
<th scope="col">Start Date</th>
<th scope="col">Completion Date</th>
<th scope="col">Reference Material</th>
</tr></thead><tbody>
<tr><td>Day 2</td><td>Read the bootstrap directory separately from the application configuration. Identify the resources intended to hold state and explain why their lifetime can extend beyond a single workshop run.</td><td>12/11/2026</td><td>12/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/bootstrap/">Bootstrap</a></td></tr>
<tr><td>Day 3</td><td>Review the backend location, state key, versioning and locking arrangements. Compare the risks of two people writing simultaneously with those of selecting the wrong state file.</td><td>13/11/2026</td><td>13/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/deployment.md">Deployment</a></td></tr>
<tr><td>Day 4</td><td>Group permissions by actor. Compare what the deployment identity needs to create resources with what the Orchestrator needs to read evidence and coordinate an incident.</td><td>16/11/2026</td><td>16/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/">Terraform</a></td></tr>
<tr><td>Day 5</td><td>Trace Terraform references among functions, IAM roles, alarms, rules, queues and the coordination table. Mark which resources require an identifier from another resource before configuration can finish.</td><td>17/11/2026</td><td>17/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/">Terraform</a></td></tr>
<tr><td>Day 6</td><td>Review the target account, Region, expected spending and cleanup owner. Identify unexpected replacements or deletions that would require pausing the deployment review.</td><td>18/11/2026</td><td>18/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">Readiness</a></td></tr>
</tbody></table>

</div>

## Week 7 Achievements

I now understand why the backend location belongs on the same checklist as the account and Region. A plan suggesting that every existing resource needs to be created again would prompt me to check the selected state before proceeding.

[← Worklog overview](../) · [← Week 6](../1.6-Week6/) · [Week 8 →](../1.8-Week8/)
