---
title: "Week 2 Worklog"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
**Reporting period:** 08 Oct 2026 – 14 Oct 2026  
**Progress status:** `Learning focus — From a Lambda error to an alarm`

## Week 2 Objectives

I wanted to follow one failed invocation through the monitoring system and explain why an error in a log might never reach the Orchestrator.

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
<tr><td>Day 2</td><td>Trace a Python handler from its entry point to an exception. Compare a missing configuration value during execution with an incorrect handler setting that prevents the intended code from running.</td><td>08/10/2026</td><td>08/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/welcome.html">AWS Lambda</a></td></tr>
<tr><td>Day 3</td><td>Compare the questions answered by a log entry, the Errors metric and an alarm. Consider how the evaluation period and threshold affect a single failed invocation.</td><td>09/10/2026</td><td>09/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html">CloudWatch</a></td></tr>
<tr><td>Day 4</td><td>Examine an alarm state-change event. Locate the source, event type, alarm identity and new state, then decide which fields a rule should match to select the demo alarm.</td><td>12/10/2026</td><td>12/10/2026</td><td><a href="https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html">EventBridge</a></td></tr>
<tr><td>Day 5</td><td>Separate permission for EventBridge to invoke the target from permission for the target to read logs. Predict which part of the workflow would stop if either permission were missing.</td><td>13/10/2026</td><td>13/10/2026</td><td><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html">AWS IAM</a></td></tr>
<tr><td>Day 6</td><td>Sketch the route from the demo function to the Orchestrator. Mark the point where a metric becomes an alarm state change and where the rule hands the event to its target.</td><td>14/10/2026</td><td>14/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture</a></td></tr>
</tbody></table>

</div>

## Week 2 Achievements

I can explain why counting exceptions and counting alarm transitions can produce different totals. If errors continue while the alarm stays in ALARM, I would first inspect the state history before investigating a missing notification.

[← Worklog overview](../) · [← Week 1](../1.1-Week1/) · [Week 3 →](../1.3-Week3/)
