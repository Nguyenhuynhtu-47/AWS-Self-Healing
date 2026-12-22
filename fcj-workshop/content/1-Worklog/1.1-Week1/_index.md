---
title: "Week 1 Worklog"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
# Week 1: AWS fundamentals, IAM, CLI and service selection (01/10/2026 – 07/10/2026)

### Week 1 Objectives

- Identify the account and Region.
- Study MFA and least privilege.
- Compare operating EC2 and Lambda.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Consider why two teammates see different function lists.<br>&emsp;+ Compare their selected Regions and distinguish a Region from an Availability Zone.</td><td>01/10/2026</td><td>01/10/2026</td><td><a href="https://aws.amazon.com/about-aws/global-infrastructure/">AWS Global Infrastructure</a></td></tr>
<tr><td>6</td><td>- Read a sample aws sts get-caller-identity response.<br>&emsp;+ Use Account and Arn to compare the CLI identity with the console session.</td><td>02/10/2026</td><td>02/10/2026</td><td><a href="https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html">STS GetCallerIdentity</a></td></tr>
<tr><td>2</td><td>- Study MFA and task-specific permissions.<br>&emsp;+ Compare deployment access with the permissions an application needs to read logs.</td><td>05/10/2026</td><td>05/10/2026</td><td><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html">IAM best practices</a></td></tr>
<tr><td>3</td><td>- Trace an invocation from the caller to Python code.<br>&emsp;+ Identify when Lambda uses its execution role to access another service.</td><td>06/10/2026</td><td>06/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html">Lambda execution roles</a></td></tr>
<tr><td>4</td><td>- Compare an EC2 web server with an event-driven Lambda function.<br>&emsp;+ Identify responsibility for operating system updates, application settings and cost monitoring.</td><td>07/10/2026</td><td>07/10/2026</td><td><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html">Amazon EC2</a></td></tr>
</tbody>
</table>
</div>

### Week 1 Achievements

- When a function appears to be missing, I check the account and Region before examining IAM policies.
- I can distinguish event data, function settings and execution permissions when reading a handler.

### References

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [STS GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
