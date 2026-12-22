---
title: "Week 10 Worklog"
date: 2026-12-13
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---
**Reporting period:** 03 Dec 2026 – 09 Dec 2026  
**Progress status:** `Learning focus — Planning a controlled AWS verification`

## Week 10 Objectives

I wanted to turn the previous weeks’ questions into a short verification procedure that another team member could follow and stop safely if the evidence became unclear.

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
<tr><td>Day 2</td><td>Organize the pre-run checks around identity, backend, execution permissions, approval and recovery options. Define which mismatches should stop the exercise before any resources change.</td><td>03/12/2026</td><td>03/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">Readiness</a></td></tr>
<tr><td>Day 3</td><td>Read the Phase A–G readiness report. Group the checks by Python behavior and Terraform configuration, then list the service interactions that still require an AWS environment.</td><td>04/12/2026</td><td>04/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-a-g-readiness-report.md">Phase A–G</a></td></tr>
<tr><td>Day 4</td><td>Compare the repository prerequisites with environment-specific questions. Check where to confirm the chosen Bedrock model, target GitHub repository and permission to create a proposal.</td><td>07/12/2026</td><td>07/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">Readiness</a></td></tr>
<tr><td>Day 5</td><td>Review likely sources of cost during a demonstration, including repeated model calls and retained logs. Pair each with a stopping condition or cleanup check.</td><td>08/12/2026</td><td>08/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/deployment.md">Deployment</a></td></tr>
<tr><td>Day 6</td><td>Outline one controlled test run. Record the starting alarm state, trigger time, Lambda request identifier, result of model processing and GitHub outcome, then check for duplicate proposals.</td><td>09/12/2026</td><td>09/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/testing.md">Verification</a></td></tr>
</tbody></table>

</div>

## Week 10 Achievements

I learned to define the evidence I need before a demonstration starts. A timestamp and request identifier make it easier to connect an alarm to the right invocation. An unresolved permission or state issue would keep the run pending.

[← Worklog overview](../) · [← Week 9](../1.9-Week9/) · [Week 11 →](../1.11-Week11/)
