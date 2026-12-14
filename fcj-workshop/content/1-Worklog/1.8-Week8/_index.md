---
title: "Week 8 Worklog"
date: 2026-12-13
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Reporting period:** 19 Nov 2026 – 25 Nov 2026  
**Progress status:** `Patch and GitHub safeguards implemented; review remains human-owned`


## Week 8 Objectives

Trace how a model response is reduced to a narrowly scoped patch and delivered as a reviewable PR rather than applied automatically.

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
<tr><td>Day 2</td><td>Review patch validation rules and the paths or changes that the application will reject.</td><td>19/11/2026</td><td>19/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_patch_validation.py">Test patch validation.py</a></td></tr>
<tr><td>Day 3</td><td>Trace how a validated proposal is converted into a branch and commit request for GitHub.</td><td>20/11/2026</td><td>20/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/tree/main/lambda/orchestrator">Orchestrator</a></td></tr>
<tr><td>Day 4</td><td>Review pull-request creation and the conditions that require human review before a change can proceed.</td><td>23/11/2026</td><td>23/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/docs/security.md">Security.md</a></td></tr>
<tr><td>Day 5</td><td>Inspect GitHub payload tests for expected PR content and ensure test evidence is described as offline where applicable.</td><td>24/11/2026</td><td>24/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/tests/test_github_payload.py">Test github payload.py</a></td></tr>
<tr><td>Day 6</td><td>Record the non-automatic boundary: PR creation does not mean merge, deployment of the fix, or service recovery.</td><td>25/11/2026</td><td>25/11/2026</td><td><a href="https://github.com/mzanh289/AWS-Self-Healing/blob/main/evidence/HANDOVER-REPORT.md">HANDOVER REPORT.md</a></td></tr>
</tbody></table>

</div>

## Week 8 Achievements

**Project outcome — Implemented and offline tested:** patch validation and PR lifecycle safeguards are present in source/tests. The system's output is a human-reviewed change proposal; it has no merge/apply/deploy API path. Live GitHub behavior and branch protection are reported separately in the handover.

[← Worklog overview](../) · [Week 7](../1.7-week7/) · [Week 9 →](../1.9-week9/)
