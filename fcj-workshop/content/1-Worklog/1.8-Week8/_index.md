---
title: "Week 8 Worklog"
date: 2026-12-13
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---
**Reporting period:** 19 Nov 2026 – 25 Nov 2026  
**Progress status:** `Learning focus — Reading a deployment plan and checking resources`

## Week 8 Objectives

I wanted to learn how to read the workshop deployment sequence from the first identity check through cleanup and decide what evidence to keep at each step.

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
<tr><td>Day 2</td><td>Review the conditions for starting a deployment. Match the approved account, Region and intended scope to the proposed operation and identify who can authorize a change.</td><td>19/11/2026</td><td>19/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/planning/aws-deployment-readiness.md">Readiness</a></td></tr>
<tr><td>Day 3</td><td>Walk through the bootstrap instructions in order. Identify the backend values needed by the application and consider how to handle a state store that already exists.</td><td>20/11/2026</td><td>20/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/bootstrap/">Bootstrap</a></td></tr>
<tr><td>Day 4</td><td>Compare a Terraform plan with the corresponding apply summary described in the handover material. Look for unexpected resource counts, replacements or operations that ended with an error.</td><td>23/11/2026</td><td>23/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">Handover</a></td></tr>
<tr><td>Day 5</td><td>Prepare checks for the demo Lambda, alarm, rule target, queue and DynamoDB table. For each item, distinguish its presence from the evidence needed to show it handles an event.</td><td>24/11/2026</td><td>24/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/testing.md">Verification</a></td></tr>
<tr><td>Day 6</td><td>Study the cleanup sequence. Separate workshop resources from shared state storage and identify the records needed to check for resources left behind after teardown.</td><td>25/11/2026</td><td>25/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/cleanup.md">Cleanup</a></td></tr>
</tbody></table>

</div>

## Week 8 Achievements

I learned to read a deployment in stages. The plan describes intended changes, the apply output records what Terraform attempted, and a controlled event can show whether the components work together. I would keep these records separately for troubleshooting.

[← Worklog overview](../) · [← Week 7](../1.7-Week7/) · [Week 9 →](../1.9-Week9/)
