---
title: "Week 6 Worklog"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
**Reporting period:** 05 Nov 2026 – 11 Nov 2026  
**Progress status:** `Learning focus — Duplicate events and failed deliveries`

## Week 6 Objectives

I wanted to understand what happens when the same alarm arrives twice and how to locate a failure when the workflow stops before opening a pull request.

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
<tr><td>Day 2</td><td>Inspect the alarm definition for the metric, function dimension, threshold and evaluation settings. Explain how choosing the wrong function dimension could hide the demo error.</td><td>05/11/2026</td><td>05/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/">Terraform</a></td></tr>
<tr><td>Day 3</td><td>Compare the rule pattern, target and invocation permission against the infrastructure tests. Trace a matching event and an event from an unrelated alarm through these checks.</td><td>06/11/2026</td><td>06/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/tests/test_infrastructure_contract.py">Infrastructure tests</a></td></tr>
<tr><td>Day 4</td><td>Read the coordination logic with two workers processing the same incident. Identify the DynamoDB operation that decides who can proceed and the information a later retry needs.</td><td>09/11/2026</td><td>09/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/orchestrator/coordination.py">Coordination</a></td></tr>
<tr><td>Day 5</td><td>Compare a failure to deliver an event to Lambda with a failure inside an accepted asynchronous invocation. Identify when to inspect the EventBridge dead-letter queue and when to inspect the Lambda failure destination.</td><td>10/11/2026</td><td>10/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/troubleshooting.md">Troubleshooting</a></td></tr>
<tr><td>Day 6</td><td>Organize troubleshooting around the last confirmed action. Check alarm history, delivery, invocation and the incident record before deciding whether replaying an event could duplicate work.</td><td>11/11/2026</td><td>11/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">Handover</a></td></tr>
</tbody></table>

</div>

## Week 6 Achievements

I learned to ask whether Lambda accepted the event before looking for a Python exception. I also learned why a retry must consult the incident record. An earlier attempt may have reached GitHub even if the caller never received the response.

[← Worklog overview](../) · [← Week 5](../1.5-Week5/) · [Week 7 →](../1.7-Week7/)
