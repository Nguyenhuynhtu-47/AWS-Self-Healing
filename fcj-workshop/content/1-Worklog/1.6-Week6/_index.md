---
title: "Week 6 Worklog"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
# Week 6: Separating delivery failures from execution failures (05/11/2026 – 11/11/2026)

### Week 6 Objectives

- Find the last successful step.
- Examine two attempts at the same incident.
- Choose what to inspect before retrying.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Read the function dimension and alarm evaluation window.<br>&emsp;+ Match the failure time to the correct demo function.</td><td>05/11/2026</td><td>05/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html">Lambda metrics</a></td></tr>
<tr><td>6</td><td>- Follow a matching rule whose target cannot receive the event.<br>&emsp;+ Locate the error code and target details in the configured dead-letter queue.</td><td>06/11/2026</td><td>06/11/2026</td><td><a href="https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html">EventBridge DLQ</a></td></tr>
<tr><td>2</td><td>- Consider two workers reading one incident ID.<br>&emsp;+ Find the write condition that lets a single worker hold a time-limited lease.</td><td>09/11/2026</td><td>09/11/2026</td><td><a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html">DynamoDB condition expressions</a></td></tr>
<tr><td>3</td><td>- Examine a handler exception after Lambda accepts an event.<br>&emsp;+ Compare a Lambda retry with an EventBridge delivery retry.</td><td>10/11/2026</td><td>10/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html">Lambda asynchronous retries</a></td></tr>
<tr><td>4</td><td>- Order the checks that precede a replay.<br>&emsp;+ Compare the DynamoDB record, GitHub branch and open PRs for that incident.</td><td>11/11/2026</td><td>11/11/2026</td><td><a href="https://docs.github.com/en/rest/pulls/pulls">GitHub Pull Requests API</a></td></tr>
</tbody>
</table>
</div>

### Week 6 Achievements

- My first question about a missing PR is whether Lambda accepted the event.
- That answer guides me to the EventBridge dead-letter queue or the Lambda execution logs.

### References

- [Lambda metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)
- [EventBridge DLQ](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html)
- [DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [Lambda asynchronous retries](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)
- [GitHub Pull Requests API](https://docs.github.com/en/rest/pulls/pulls)
