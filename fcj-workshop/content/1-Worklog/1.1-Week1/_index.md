---
title: "Week 1 Worklog"
date: 2026-12-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
**Reporting period:** 01 Oct 2026 – 07 Oct 2026  
**Progress status:** `Learning focus — AWS foundations and account access`

## Week 1 Objectives

My first question was where to look when a Lambda function appears to be missing. I wanted to understand how account identity, Region and permissions affect what I can see.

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
<tr><td>Day 2</td><td>Compare Regions, Availability Zones and edge locations. Use the example of two teammates looking for the same function and identify which location setting they should compare first.</td><td>01/10/2026</td><td>01/10/2026</td><td><a href="https://aws.amazon.com/about-aws/global-infrastructure/">AWS infrastructure</a></td></tr>
<tr><td>Day 3</td><td>Review the shared responsibility model using a Python function. Separate the infrastructure AWS operates from the code, configuration and access permissions the team manages.</td><td>02/10/2026</td><td>02/10/2026</td><td><a href="https://aws.amazon.com/compliance/shared-responsibility-model/">Shared responsibility</a></td></tr>
<tr><td>Day 4</td><td>Compare an IAM user, a role and a policy. Follow how a developer selects an AWS CLI profile and how Lambda obtains permissions through its execution role.</td><td>05/10/2026</td><td>05/10/2026</td><td><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html">AWS IAM</a></td></tr>
<tr><td>Day 5</td><td>Read a Lambda invocation example. Identify the incoming event, the handler that processes it and the configuration values supplied separately from the Python source.</td><td>06/10/2026</td><td>06/10/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/welcome.html">AWS Lambda</a></td></tr>
<tr><td>Day 6</td><td>Read the project proposal from the perspective of an operator receiving an alert. List the questions I need to answer about the affected function, the error and the person who approves a change.</td><td>07/10/2026</td><td>07/10/2026</td><td><a href="https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/fcj-workshop/content/2-Proposal/_index.md">Project proposal</a></td></tr>
</tbody></table>

</div>

## Week 1 Achievements

I learned to check the account and Region before assuming a resource is missing. I also separated the permissions I need to inspect a function from the permissions it needs while running. That distinction helped me narrow the next topic to how a failure becomes visible.

[← Worklog overview](../) · [Week 2 →](../1.2-Week2/)
