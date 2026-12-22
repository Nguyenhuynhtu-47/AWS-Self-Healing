---
title: "Week 10 Worklog"
date: 2026-12-13
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---
# Week 10: Post-deployment testing, rollback and AWS costs (03/12/2026 – 09/12/2026)

### Week 10 Objectives

- Confirm the test environment.
- Study rollback to a previous Lambda version.
- Estimate costs and select evidence to retain.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Order the account, Region, backend and scope checks.<br>&emsp;+ Treat an account mismatch as a reason to stop before changing resources.</td><td>03/12/2026</td><td>03/12/2026</td><td><a href="https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html">STS GetCallerIdentity</a></td></tr>
<tr><td>6</td><td>- Study publishing a Lambda version and pointing a test alias at it.<br>&emsp;+ If a check fails, examine how to restore the previous version and verify that callers use the alias.</td><td>04/12/2026</td><td>04/12/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/configuration-aliases.html">Lambda aliases</a></td></tr>
<tr><td>2</td><td>- Compare the intended model, Region and invocation permissions.<br>&emsp;+ Identify the target repository and PR permissions to verify beforehand.</td><td>07/12/2026</td><td>07/12/2026</td><td><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html">Bedrock Converse API</a></td></tr>
<tr><td>3</td><td>- Compare EC2, EBS, NAT gateway, ALB and RDS costs with Lambda and Bedrock usage.<br>&emsp;+ Review AWS Budgets alerts and identify resources that may keep accruing charges after testing.</td><td>08/12/2026</td><td>08/12/2026</td><td><a href="https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html">AWS Budgets</a></td></tr>
<tr><td>4</td><td>- Draft a test record with the time, initial alarm state and request ID.<br>&emsp;+ Allow space for the Bedrock result, PR link and signs of duplicate processing.</td><td>09/12/2026</td><td>09/12/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html">CloudWatch alarm events</a></td></tr>
</tbody>
</table>
</div>

### Week 10 Achievements

- I know why the initial alarm state matters when interpreting a missing transition.
- I can relate the stages of one run using timestamps, the incident ID and each request ID.

### References

- [STS GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)
- [Lambda aliases](https://docs.aws.amazon.com/lambda/latest/dg/configuration-aliases.html)
- [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [CloudWatch alarm events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html)
