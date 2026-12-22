---
title: "Week 3 Worklog"
date: 2026-12-13
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
**Reporting period:** 15 Oct 2026 – 21 Oct 2026  
**Progress status:** `Learning focus — Choosing services for incident analysis`

## Week 3 Objectives

I wanted to understand which parts of an incident workflow need a queue, a persistent record or a notification, and where an AI-generated suggestion belongs.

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
<tr><td>Day 2</td><td>Compare three needs in the same incident. Consider SQS for pending messages, SNS for notifying subscribers and DynamoDB for recording whether a worker has already handled the incident.</td><td>15/10/2026</td><td>15/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
<tr><td>Day 3</td><td>Follow the information a Python function would need to propose a GitHub change. Identify the repository, base revision, affected file and description a reviewer would need.</td><td>16/10/2026</td><td>16/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/architecture.vi-en.md">Architecture</a></td></tr>
<tr><td>Day 4</td><td>Outline a small Amazon Bedrock request using a relevant error excerpt and configuration context. Identify information to omit and decide how to handle a response that lacks a usable change.</td><td>19/10/2026</td><td>19/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
<tr><td>Day 5</td><td>Compare the Terraform files that prepare state storage with those describing the application. Trace why the application needs a working backend before it can use remote state.</td><td>20/10/2026</td><td>20/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/terraform/">Terraform</a></td></tr>
<tr><td>Day 6</td><td>Define the demo around a missing configuration value. Describe the expected error, the evidence that would support the diagnosis and the decision reserved for the pull request reviewer.</td><td>21/10/2026</td><td>21/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
</tbody></table>

</div>

## Week 3 Achievements

The most useful design choice was keeping the incident record separate from the proposed fix. A worker can record that it has seen an event while the cause is still uncertain. A reviewer needs both the evidence and the proposed change before deciding whether to proceed.

[← Worklog overview](../) · [← Week 2](../1.2-Week2/) · [Week 4 →](../1.4-Week4/)
