---
title: "Week 9 Worklog"
date: 2026-12-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---
**Reporting period:** 26 Nov 2026 – 02 Dec 2026  
**Progress status:** `Learning focus — Testing failures and uncertain GitHub responses`

## Week 9 Objectives

I focused on cases where repeating a request might cause a second change. My main example was a network timeout immediately after sending a pull request to GitHub.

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
<tr><td>Day 2</td><td>Compare invalid inputs such as a missing event detail, an unexpected source and an unrelated alarm. Identify the expected stopping point and any downstream calls that should be absent.</td><td>26/11/2026</td><td>26/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/tests/">Offline tests</a></td></tr>
<tr><td>Day 3</td><td>Read the pull request lifecycle tests. Follow how a later attempt could find an existing proposal and compare that path with an incident that has no matching proposal.</td><td>27/11/2026</td><td>27/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/tests/test_pr_lifecycle_recovery.py">PR lifecycle</a></td></tr>
<tr><td>Day 4</td><td>Work through a GitHub timeout scenario. Check the branch, existing pull requests and coordination record before choosing whether to retry, wait or ask a maintainer to investigate.</td><td>30/11/2026</td><td>30/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/troubleshooting.md">Troubleshooting</a></td></tr>
<tr><td>Day 5</td><td>Compare the Terraform assertions with checks that require a deployed environment. Use the rule target and invocation permission as examples where configuration alone leaves delivery untested.</td><td>01/12/2026</td><td>01/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/tests/test_infrastructure_contract.py">Infrastructure tests</a></td></tr>
<tr><td>Day 6</td><td>Prepare questions for a live demonstration. Identify how to correlate the first alarm with a specific invocation, how to recognize repeated delivery and how to count resulting proposals.</td><td>02/12/2026</td><td>02/12/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/docs/reports/phase-m-o-completion-report.md">Phase M/O</a></td></tr>
</tbody></table>

</div>

## Week 9 Achievements

A timeout leaves the outcome of a write uncertain. I learned to look for an existing branch or pull request before recommending a retry. That observation became a key part of my checklist for evaluating the live demonstration.

[← Worklog overview](../) · [← Week 8](../1.8-Week8/) · [Week 10 →](../1.10-Week10/)
