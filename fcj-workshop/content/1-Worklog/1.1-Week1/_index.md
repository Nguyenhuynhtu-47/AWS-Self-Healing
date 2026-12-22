---
title: "Week 1 Worklog"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
# Week 1: AWS fundamentals, cloud computing and project orientation (01/10/2026 – 07/10/2026)

### Week 1 Objectives

- Identify the account and Region.
- Study MFA and least privilege.
- Compare operating EC2 and Lambda.

- Relate AWS foundations to the project proposal and identify which services need deeper study.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Consider why two teammates see different function lists.<br>&emsp;+ Compare their selected Regions and distinguish a Region from an Availability Zone.<br>&emsp;+ Relate this work to IaaS, PaaS and SaaS responsibility boundaries and note the relevant design or verification question.</td><td>01/10/2026</td><td>01/10/2026</td><td><a href="https://aws.amazon.com/about-aws/global-infrastructure/">AWS Global Infrastructure</a></td></tr>
<tr><td>6</td><td>- Read a sample aws sts get-caller-identity response.<br>&emsp;+ Use Account and Arn to compare the CLI identity with the console session.<br>&emsp;+ Relate this work to Regions, Availability Zones and resource visibility and note the relevant design or verification question.</td><td>02/10/2026</td><td>02/10/2026</td><td><a href="https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html">STS GetCallerIdentity</a></td></tr>
<tr><td>2</td><td>- Study MFA and task-specific permissions.<br>&emsp;+ Compare deployment access with the permissions an application needs to read logs.<br>&emsp;+ Relate this work to AWS service groups and the project technology map and note the relevant design or verification question.</td><td>05/10/2026</td><td>05/10/2026</td><td><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html">IAM best practices</a></td></tr>
<tr><td>3</td><td>- Trace an invocation from the caller to Python code.<br>&emsp;+ Identify when Lambda uses its execution role to access another service.<br>&emsp;+ Relate this work to the proposal problem and detection versus change, and note the relevant design or verification question.</td><td>06/10/2026</td><td>06/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html">Lambda execution roles</a></td></tr>
<tr><td>4</td><td>- Compare an EC2 web server with an event-driven Lambda function.<br>&emsp;+ Identify responsibility for operating system updates, application settings and cost monitoring.<br>&emsp;+ Relate this work to MFA, least privilege, CLI identity and budget awareness and note the relevant design or verification question.</td><td>07/10/2026</td><td>07/10/2026</td><td><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html">Amazon EC2</a></td></tr>
</tbody>
</table>
</div>

### Week 1 Achievements

- When a function appears to be missing, I check the account and Region before examining IAM policies.
- I can distinguish event data, function settings and execution permissions when reading a handler.

- I can explain how account, Region and IAM identity affect resource access, and outlined a learning path for the project.
- I mapped foundational AWS concepts to the project services that need further study.

### References

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [STS GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Project Proposal](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md)
