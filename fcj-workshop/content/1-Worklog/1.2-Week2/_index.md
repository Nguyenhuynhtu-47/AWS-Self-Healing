---
title: "Week 2 Worklog"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Reporting period:** 08 Oct 2026 – 14 Oct 2026  
**Progress status:** `Architecture documented; weekly allocation reconstructed`


## Week 2 Objectives

Build a clear mental model of the serverless, event-driven path and identify the AWS, application, GitHub, and human-review boundaries.

## Tasks to be carried out this week

### Daily Worklog

<div class="worklog-table">

**Date and reconstruction note:** Start Date and Completion Date are calculated from the calendar weekdays (Monday–Friday) that fall within the existing reporting period above. A one-day activity has the same start and completion date. “Day 2”–“Day 6” are row labels, not weekday names. Daily task descriptions are editorial reconstructions from the existing weekly narrative and linked project artifacts; they are not contemporaneous timesheet records. The partial 17–20 December reporting period contains only Thursday 17 December and Friday 18 December as weekdays within the internship; the weekend dates are not assigned work rows.

<table><thead><tr>
<th scope="col">Day</th>
<th scope="col">Task</th>
<th scope="col">Start Date</th>
<th scope="col">Completion Date</th>
<th scope="col">Reference Material</th>
</tr></thead><tbody>
<tr><td>Day 2</td><td>Trace the incident signal from the demo Lambda and CloudWatch alarm to EventBridge, noting the trigger conditions described by the architecture.</td><td>08/10/2026</td><td>08/10/2026</td><td><a href="https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.1-workshop-overview/">Workshop overview</a></td></tr>
<tr><td>Day 3</td><td>Study the EventBridge-to-Orchestrator handoff and identify the event fields that require validation before processing.</td><td>09/10/2026</td><td>09/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Handler.py</a></td></tr>
<tr><td>Day 4</td><td>Map the orchestration stages and their statuses against the documented incident lifecycle.</td><td>12/10/2026</td><td>12/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/summary.md">Summary.md</a></td></tr>
<tr><td>Day 5</td><td>Review trust boundaries around AWS identity, runtime configuration, and GitHub access before any evidence or patch operation.</td><td>13/10/2026</td><td>13/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/security.md">Security.md</a></td></tr>
<tr><td>Day 6</td><td>Record architecture questions and unresolved assumptions separately from implemented or verified behavior.</td><td>14/10/2026</td><td>14/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture.vi en.md</a></td></tr>
</tbody></table>

</div>

## Week 2 Achievements

**Project outcome — Implemented:** the Proposal and Workshop describe a source-backed event flow and trust boundaries. The architecture does not include automatic merge, Terraform apply, or post-fix health confirmation. The date-to-week mapping is an editorial reconstruction.

[← Worklog overview](../) · [Week 1](../1.1-week1/) · [Week 3 →](../1.3-week3/)
