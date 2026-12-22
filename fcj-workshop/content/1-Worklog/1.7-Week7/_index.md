---
title: "Week 7 Worklog"
date: 2026-12-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
# Week 7: Terraform infrastructure, state and AWS security (12/11/2026 – 18/11/2026)

### Week 7 Objectives

- Separate state storage from application infrastructure.
- Recognize a backend mismatch.
- Match permissions to runtime actions.
- Relate infrastructure definitions and permissions to the architecture and documented deployment prerequisites.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Read the bootstrap and application configurations separately.<br>&emsp;+ Locate the bucket, object key and Region used by the S3 backend.<br>&emsp;+ Relate this task to bootstrap and application stack structure and note what source or result would verify the connection.</td><td>12/11/2026</td><td>12/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/language/backend/s3">Terraform S3 backend</a></td></tr>
<tr><td>6</td><td>- Compare concurrent writes with accidental overwrites.<br>&emsp;+ Study use_lockfile and how S3 object versions support recovery.<br>&emsp;+ Relate this task to HCL variables, resources and dependencies and note what source or result would verify the connection.</td><td>13/11/2026</td><td>13/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/language/backend/s3">Terraform S3 backend</a></td></tr>
<tr><td>2</td><td>- Follow a parameter path to the component that needs GitHub credentials.<br>&emsp;+ Distinguish the parameter name from its protected SecureString value.<br>&emsp;+ Relate this task to Terraform state and backend assumptions and note what source or result would verify the connection.</td><td>16/11/2026</td><td>16/11/2026</td><td><a href="https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html">SSM Parameter Store</a></td></tr>
<tr><td>3</td><td>- Group permissions by deployer, demo function and Orchestrator.<br>&emsp;+ Map log reads, parameter access and state writes to the appropriate roles.<br>&emsp;+ Relate this task to Lambda roles and least-privilege permissions and note what source or result would verify the connection.</td><td>17/11/2026</td><td>17/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html">Lambda execution roles</a></td></tr>
<tr><td>4</td><td>- Examine a plan that proposes recreating existing resources.<br>&emsp;+ Check the account, Region and state key before considering an apply.<br>&emsp;+ Relate this task to deployment prerequisites and configuration consistency and note what source or result would verify the connection.</td><td>18/11/2026</td><td>18/11/2026</td><td><a href="https://developer.hashicorp.com/terraform/cli/commands/plan">Terraform plan</a></td></tr>
</tbody>
</table>
</div>

### Week 7 Achievements

- I can explain the different purposes of locking and versioning.
- I can explain why infrastructure deployment permissions exceed the demo function’s needs.

- I mapped Terraform variables and resources to the project architecture and its deployment prerequisites.
- I can explain why execution roles, state handling and runtime secret retrieval need separate security checks.

### References

- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Project Terraform variables](https://github.com/Nguyenhuynhtu-47/AWS-Self-Healing/blob/main/terraform/variables.tf)
