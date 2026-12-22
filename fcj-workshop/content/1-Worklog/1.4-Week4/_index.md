---
title: "Week 4 Worklog"
date: 2026-12-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
# Week 4: Project proposal, serverless architecture and system design (22/10/2026 – 28/10/2026)

### Week 4 Objectives

- Narrow down a KeyError.
- Trace the Errors metric and alarm transitions.
- Set acceptance criteria for a fix.
- Relate the documented event flow to the project MVP and its human review boundary.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Compare REQUIRED_BUCKET in Python with REQUIRED_BUKET in the Terraform example.<br>&emsp;+ Locate the missing C and the key lookup in the handler.<br>&emsp;+ Relate this task to requirements and MVP scope and note what source or result would verify the connection.</td><td>22/10/2026</td><td>22/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html">Lambda environment variables</a></td></tr>
<tr><td>6</td><td>- Compare a configuration KeyError with AccessDenied during a service call.<br>&emsp;+ Identify what would show whether execution reached S3.<br>&emsp;+ Relate this task to Demo Lambda, CloudWatch alarms and EventBridge routing and note what source or result would verify the connection.</td><td>23/10/2026</td><td>23/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html">CloudWatch Logs</a></td></tr>
<tr><td>2</td><td>- Keep the event fixed and compare correct and misspelled keys.<br>&emsp;+ Match request logs to the Errors metric for the same function and time window.<br>&emsp;+ Relate this task to the REQUIRED_BUCKET configuration mismatch and note what source or result would verify the connection.</td><td>26/10/2026</td><td>26/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html">Lambda metrics</a></td></tr>
<tr><td>3</td><td>- Follow OK → ALARM → ALARM → OK and mark each transition.<br>&emsp;+ Use alarm name and ALARM state to route relevant events to the Orchestrator through EventBridge.<br>&emsp;+ Relate this task to Bedrock, GitHub proposals and human review and note what source or result would verify the connection.</td><td>27/10/2026</td><td>27/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html">CloudWatch alarm events</a></td></tr>
<tr><td>4</td><td>- Require the correct file and key without exposing the value.<br>&emsp;+ Propose repeating the original invocation and checking for new errors.<br>&emsp;+ Relate this task to architecture assumptions, cost and failure limits and note what source or result would verify the connection.</td><td>28/10/2026</td><td>28/10/2026</td><td><a href="https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews">GitHub PR reviews</a></td></tr>
</tbody>
</table>
</div>

### Week 4 Achievements

- I learned that a key containing BUCKET is insufficient evidence of an S3 failure.
- Reading the key confirms one step. I would follow the rest of the invocation to assess recovery.

- I can explain the documented path from the demo incident signal to a proposed change for human review.
- The configuration-name example showed why application settings and Terraform inputs need to be checked together.

### References

- [Lambda environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Lambda metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)
- [CloudWatch alarm events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html)
- [GitHub PR reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
- [Project Proposal](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md)
