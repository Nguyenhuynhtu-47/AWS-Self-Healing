---
title: "Week 8 Worklog"
date: 2026-12-13
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---
# Week 8: Deploying Lambda with Terraform and verifying the result (19/11/2026 – 25/11/2026)

### Week 8 Objectives

- Distinguish validate, plan and apply.
- Identify evidence of service integration.
- Define the cleanup scope.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Study separate ZIP packages for the demo and Orchestrator with their Python dependencies.<br>&emsp;+ Check handler placement and order the terraform init, fmt and validate steps.</td><td>19/11/2026</td><td>19/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/python-package.html">Lambda ZIP deployment</a></td></tr>
<tr><td>6</td><td>- Read create, update, replace and delete actions in a sample plan.<br>&emsp;+ Prioritize stateful resources and IAM permission changes.</td><td>20/11/2026</td><td>20/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/plan">Terraform plan</a></td></tr>
<tr><td>2</td><td>- Study how terraform plan -out=tfplan saves a plan and terraform apply tfplan applies it after review.<br>&emsp;+ Compare function names, IAM roles and environment settings with expected values.</td><td>23/11/2026</td><td>23/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/apply">Terraform apply</a></td></tr>
<tr><td>3</td><td>- Trace the function name, alarm and rule target.<br>&emsp;+ Choose the evidence needed to establish that the Orchestrator ran.</td><td>24/11/2026</td><td>24/11/2026</td><td><a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html">CloudWatch alarm events</a></td></tr>
<tr><td>4</td><td>- Separate application resources from the shared state bucket.<br>&emsp;+ Compare the proposed removal scope with the resources to retain.</td><td>25/11/2026</td><td>25/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/destroy">Terraform destroy</a></td></tr>
</tbody>
</table>
</div>

### Week 8 Achievements

- I can inspect individual resource changes before interpreting the totals.
- To assess integration, I would compare the alarm transition time with the target invocation.

### References

- [Lambda ZIP deployment](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
- [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply)
- [CloudWatch alarm events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-eventbridge.html)
- [Terraform destroy](https://developer.hashicorp.com/terraform/cli/commands/destroy)
