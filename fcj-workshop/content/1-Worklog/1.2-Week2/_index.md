---
title: "Week 2 Worklog"
date: 2026-12-13
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
# Week 2: AWS networking, Amazon EC2 and web server deployment (08/10/2026 – 14/10/2026)

### Week 2 Objectives

- Map the network for a web application.
- Study EC2 launch and web server installation.
- Identify how to test the service locally.

- Apply VPC and EC2 concepts to a web request path, then compare host operations with the project's event-driven approach.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Divide an example 10.0.0.0&#47;16 range into non-overlapping subnets across two Availability Zones.<br>&emsp;+ Place the load balancer in public subnets and application hosts in private subnets.<br>&emsp;+ Relate this work to CIDR planning and public or private subnet routes and note the relevant design or verification question.</td><td>08/10/2026</td><td>08/10/2026</td><td><a href="https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html">Amazon VPC</a></td></tr>
<tr><td>6</td><td>- Trace a request from the internet gateway through the load balancer to EC2.<br>&emsp;+ Compare stateful security groups with network ACLs that require checks in both directions.<br>&emsp;+ Relate this work to Security Groups, network ACLs and connectivity checks and note the relevant design or verification question.</td><td>09/10/2026</td><td>09/10/2026</td><td><a href="https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html">Security groups</a></td></tr>
<tr><td>2</td><td>- Review EC2 launch settings for Amazon Linux, instance type, EBS storage and IAM role.<br>&emsp;+ Select a subnet and restrict web traffic to the load balancer security group.<br>&emsp;+ Relate this work to EC2 instance types, AMIs, EBS and user data and note the relevant design or verification question.</td><td>12/10/2026</td><td>12/10/2026</td><td><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html">Amazon EC2</a></td></tr>
<tr><td>3</td><td>- Study a user data script that installs Nginx, creates a test page and enables startup.<br>&emsp;+ Check how a private instance could reach the package repository through NAT.<br>&emsp;+ Relate this work to Nginx reachability and Session Manager access and note the relevant design or verification question.</td><td>13/10/2026</td><td>13/10/2026</td><td><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html">EC2 user data</a></td></tr>
<tr><td>4</td><td>- Review Session Manager requirements for the agent, IAM permissions and endpoint connectivity.<br>&emsp;+ Study systemctl status nginx and curl localhost before testing external access.<br>&emsp;+ Relate this work to EC2 lifecycle compared with short serverless tasks and note the relevant design or verification question.</td><td>14/10/2026</td><td>14/10/2026</td><td><a href="https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html">Session Manager</a></td></tr>
</tbody>
</table>
</div>

### Week 2 Achievements

- I can distinguish a running EC2 instance from a working Nginx service.
- For an unreachable page, I can check the process, listening port and network path in order.

- I can trace a request through a VPC and compare the operational responsibilities of EC2 and Lambda.
- The EC2 and Lambda comparison clarified the maintenance trade-offs behind the project’s event-driven design.

### References

- [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
