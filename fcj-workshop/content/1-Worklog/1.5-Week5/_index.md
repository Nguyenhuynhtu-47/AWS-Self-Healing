---
title: "Week 5 Worklog"
date: 2026-12-13
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
# Week 5: Following the Python Orchestrator from event to proposal (29/10/2026 – 04/11/2026)

### Week 5 Objectives

- Trace data across modules.
- Locate stopping points for incomplete input.
- Read tests for Bedrock responses.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Compare the inputs and expected results of the demo and orchestration functions.<br>&emsp;+ Locate the original failure and the start of incident analysis.</td><td>29/10/2026</td><td>29/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html">Lambda environment variables</a></td></tr>
<tr><td>6</td><td>- Read the handler with a complete event and one missing detail.<br>&emsp;+ Identify the checks that should precede a log query.</td><td>30/10/2026</td><td>30/10/2026</td><td><a href="https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html">EventBridge event patterns</a></td></tr>
<tr><td>2</td><td>- Choose a log window around the alarm transition.<br>&emsp;+ Consider how to cap the line count while retaining the relevant exception.</td><td>02/11/2026</td><td>02/11/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html">CloudWatch Logs</a></td></tr>
<tr><td>3</td><td>- Separate explanation, evidence, patch and test instructions in a JSON example.<br>&emsp;+ Consider valid JSON that omits the target file.</td><td>03/11/2026</td><td>03/11/2026</td><td><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html">Bedrock Converse API</a></td></tr>
<tr><td>4</td><td>- Read a pipeline test with a simulated response.<br>&emsp;+ Look for an assertion that a rejected patch causes no GitHub write.</td><td>04/11/2026</td><td>04/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html">Testing Lambda functions</a></td></tr>
</tbody>
</table>
</div>

### Week 5 Achievements

- I can work backwards from a missing PR to input checks or model validation.
- I understand why a test should also verify which service calls were skipped.

### References

- [Lambda environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html)
- [EventBridge event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [Testing Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html)
