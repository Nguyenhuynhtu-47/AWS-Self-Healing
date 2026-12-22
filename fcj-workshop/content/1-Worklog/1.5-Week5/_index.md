---
title: "Week 5 Worklog"
date: 2026-12-13
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
**Reporting period:** 29 Oct 2026 – 04 Nov 2026  
**Progress status:** `Learning focus — Reading the Python workflow`

## Week 5 Objectives

My goal was to understand the Python code well enough to predict which component would run next for a valid event and where an invalid one should stop.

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
<tr><td>Day 2</td><td>Follow the demo handler with two example inputs, keeping the event identical and varying only the required configuration. Identify the first point where the outcomes should differ.</td><td>29/10/2026</td><td>29/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/demo/handler.py">Demo handler</a></td></tr>
<tr><td>Day 3</td><td>Trace the Orchestrator entry point. Compare an expected alarm event with one missing its detail section and identify which checks should precede any external calls.</td><td>30/10/2026</td><td>30/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Orchestrator</a></td></tr>
<tr><td>Day 4</td><td>Follow one incident through coordination, evidence collection, Bedrock and proposal preparation. Note which results come from AWS and which decisions the Python code makes locally.</td><td>02/11/2026</td><td>02/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/lambda/orchestrator/handler.py">Orchestrator</a></td></tr>
<tr><td>Day 5</td><td>Read a pipeline test from setup to assertion. Identify the simulated service responses and look for assertions that a rejected input cannot trigger a GitHub write.</td><td>03/11/2026</td><td>03/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/tests/test_pipeline.py">Pipeline tests</a></td></tr>
<tr><td>Day 6</td><td>Match the requirements from Week 4 to the available tests. Separate the behavior a fake client can demonstrate from questions about deployed roles and actual event delivery.</td><td>04/11/2026</td><td>04/11/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/tree/main/tests/">Offline tests</a></td></tr>
</tbody></table>

</div>

## Week 5 Achievements

I found it easier to read the handler by following the data passed between modules. For rejected events, the most informative check is often which external calls were skipped. This gave me a concrete way to read the coordination tests in the following week.

[← Worklog overview](../) · [← Week 4](../1.4-Week4/) · [Week 6 →](../1.6-Week6/)
