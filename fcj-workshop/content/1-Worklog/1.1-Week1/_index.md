---
title: "Week 1 Worklog"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Reporting period:** 01 Oct 2026 – 07 Oct 2026  
**Progress status:** `Project scope documented; week placement reconstructed`


## Week 1 Objectives

Understand the internship project, the workshop structure, the incident problem, and the boundary between an automated proposal and a production recovery.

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
<tr><td>Day 2</td><td>Review the project proposal and workshop overview; identify the controlled Lambda configuration fault and the intended incident-response scenario.</td><td>01/10/2026</td><td>01/10/2026</td><td><a href="https://mzanh289.github.io/AWS-Self-Healing/2-proposal/">Proposal</a></td></tr>
<tr><td>Day 3</td><td>Trace the demo Lambda behavior in the source and note how the missing configuration produces a bounded, reproducible failure.</td><td>02/10/2026</td><td>02/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Handler.py</a></td></tr>
<tr><td>Day 4</td><td>Map the project boundary from CloudWatch alarm through evidence collection and remediation proposal; distinguish diagnosis from service recovery.</td><td>05/10/2026</td><td>05/10/2026</td><td><a href="https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.1-workshop-overview/">Workshop overview</a></td></tr>
<tr><td>Day 5</td><td>Review which repository files may be used as evidence and why collection must remain bounded and allowlisted.</td><td>06/10/2026</td><td>06/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/summary.md">Summary.md</a></td></tr>
<tr><td>Day 6</td><td>Write down the human-approval boundary: the workflow may prepare a pull request, but does not auto-merge or auto-apply a production change.</td><td>07/10/2026</td><td>07/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/summary.md">Summary.md</a></td></tr>
</tbody></table>

</div>

## Week 1 Achievements

**Project outcome — Implemented in project materials:** the scope is framed as incident diagnosis and a bounded GitHub PR proposal with human approval. This is a project-level result; the exact week allocation is reconstructed from the Proposal/Workshop progression, not a daily log.

[← Worklog overview](../) · [Week 2 →](../1.2-week2/)
