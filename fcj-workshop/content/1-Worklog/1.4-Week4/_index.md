---
title: "Week 4 Worklog"
date: 2026-12-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
**Reporting period:** 22 Oct 2026 – 28 Oct 2026  
**Progress status:** `Learning focus — Requirements for a controlled failure`

## Week 4 Objectives

I focused on turning the missing-configuration example into a testable scenario. I wanted a clear expected outcome for a valid alert, an unrelated alert and a suggestion that exceeds the allowed scope.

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
<tr><td>Day 2</td><td>Read the demo handler and identify where it expects configuration. Describe the difference between a missing value and an access error so that the two symptoms lead to different investigations.</td><td>22/10/2026</td><td>22/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Demo handler</a></td></tr>
<tr><td>Day 3</td><td>Map each component to its input and output. Follow the alarm event into the Orchestrator and identify what additional log context is needed before suggesting a change.</td><td>23/10/2026</td><td>23/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture</a></td></tr>
<tr><td>Day 4</td><td>Group requirements by purpose. Pair detection and proposal generation with limits on log volume, access to resources and repeated model requests.</td><td>26/10/2026</td><td>26/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
<tr><td>Day 5</td><td>Compare three reasons to stop processing. An unrelated alarm can be ignored, a change outside the permitted file should be rejected, and an uncertain GitHub result needs investigation.</td><td>27/10/2026</td><td>27/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/security.md">Security</a></td></tr>
<tr><td>Day 6</td><td>Write acceptance criteria for a reviewer. Include the affected function, supporting error, proposed change, expected effect and a way to verify the function after an approved change.</td><td>28/10/2026</td><td>28/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
</tbody></table>

</div>

## Week 4 Achievements

I learned to describe success separately for detection, diagnosis and recovery. A useful proposal should tell a reviewer why the configuration matters and how to check the result. Recovery still requires a successful invocation after the change.

[← Worklog overview](../) · [← Week 3](../1.3-Week3/) · [Week 5 →](../1.5-Week5/)
