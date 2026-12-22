---
title: "Week 8 Worklog"
date: 2026-12-13
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---
# Week 8: Deployment workflow and service integration verification (19/11/2026 – 25/11/2026)

### Week 8 Objectives

- Distinguish validate, plan and apply.
- Identify evidence of service integration.
- Define the cleanup scope.
- Study the documented deployment sequence and expected verification evidence.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Study separate ZIP packages for the demo and Orchestrator with their Python dependencies.<br>&emsp;+ Check handler placement and order the terraform init, fmt and validate steps.<br>&emsp;+ Relate this task to AWS identity, Region and runtime prerequisites and note what source or result would verify the connection.</td><td>19/11/2026</td><td>19/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/python-package.html">Lambda ZIP deployment</a></td></tr>
<tr><td>6</td><td>- Read create, update, replace and delete actions in a sample plan.<br>&emsp;+ Prioritize stateful resources and IAM permission changes.<br>&emsp;+ Relate this task to Lambda source and dependency packaging and note what source or result would verify the connection.</td><td>20/11/2026</td><td>20/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/plan">Terraform plan</a></td></tr>
<tr><td>2</td><td>- Study how terraform plan -out=tfplan saves a plan and terraform apply tfplan applies it after review.<br>&emsp;+ Compare function names, IAM roles and environment settings with expected values.<br>&emsp;+ Relate this task to Terraform fmt, validate, plan and review and note what source or result would verify the connection.</td><td>23/11/2026</td><td>23/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/apply">Terraform apply</a></td></tr>
<tr><td>3</td><td>- Trace the function name, alarm and rule target.<br>&emsp;+ Choose the evidence needed to establish that the Orchestrator ran.<br>&emsp;+ Relate this task to Lambda, alarms, rules and data resource checks and note what source or result would verify the connection.</td><td>24/11/2026</td><td>24/11/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html">CloudWatch alarm events</a></td></tr>
<tr><td>4</td><td>- Separate application resources from the shared state bucket.<br>&emsp;+ Compare the proposed removal scope with the resources to retain.<br>&emsp;+ Relate this task to cleanup dependencies and resource lifecycle and note what source or result would verify the connection.</td><td>25/11/2026</td><td>25/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/destroy">Terraform destroy</a></td></tr>
</tbody>
</table>
</div>

### Week 8 Achievements

- I can inspect individual resource changes before interpreting the totals.
- To assess integration, I would compare the alarm transition time with the target invocation.

- I can outline the documented package, Terraform validation, plan review and post-deployment verification sequence.
- I kept procedural study distinct from direct deployment evidence on an AWS account.

### References

- [Lambda ZIP deployment](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
- [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply)
- [CloudWatch alarm events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html)
- [Terraform destroy](https://developer.hashicorp.com/terraform/cli/commands/destroy)
- [Project deployment guide](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/workshop/deployment.md)
