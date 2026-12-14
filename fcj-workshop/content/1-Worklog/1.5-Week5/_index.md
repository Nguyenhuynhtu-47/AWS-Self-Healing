---
title: "Week 5 Worklog"
date: 2026-12-13
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Reporting period:** 29 Oct 2026 – 04 Nov 2026  
**Progress status:** `Core application source implemented; exact week allocation reconstructed`


## Week 5 Objectives

Follow the Python application boundary from a deterministic demo failure to an Orchestrator that validates events, gathers evidence, and coordinates a proposed change.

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
<tr><td>Day 2</td><td>Inspect the demo Lambda handler and the controlled configuration failure used as the incident trigger.</td><td>29/10/2026</td><td>29/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Handler.py</a></td></tr>
<tr><td>Day 3</td><td>Review the Orchestrator entry point and separate event validation from subsequent workflow actions.</td><td>30/10/2026</td><td>30/10/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Handler.py</a></td></tr>
<tr><td>Day 4</td><td>Trace the implementation modules that coordinate incident context, evidence, model output, and pull-request preparation.</td><td>02/11/2026</td><td>02/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/lambda/orchestrator">Orchestrator</a></td></tr>
<tr><td>Day 5</td><td>Read the offline pipeline tests to understand which workflow behaviors are checked with controlled test clients.</td><td>03/11/2026</td><td>03/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_pipeline.py">Test pipeline.py</a></td></tr>
<tr><td>Day 6</td><td>Compare module responsibilities with the Workshop explanation and record implementation gaps without treating tests as live AWS verification.</td><td>04/11/2026</td><td>04/11/2026</td><td><a href="https://mzanh289.github.io/AWS-Self-Healing/5-workshop/5.4-verification-and-testing/">Verification and testing</a></td></tr>
</tbody></table>

</div>

## Week 5 Achievements

**Project outcome — Implemented:** the repository contains a deterministic demo handler and modular Orchestrator implementation with local test coverage. This describes project artifacts; the precise week of implementation is reconstructed from the Proposal progression.

[← Worklog overview](../) · [Week 4](../1.4-week4/) · [Week 6 →](../1.6-week6/)
