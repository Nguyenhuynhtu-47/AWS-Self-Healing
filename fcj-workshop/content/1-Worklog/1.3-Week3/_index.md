---
title: "Week 3 Worklog"
date: 2026-12-13
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
# Week 3: Load balancing, storage, databases and monitoring (15/10/2026 – 21/10/2026)

### Week 3 Objectives

- Trace HTTP through an Application Load Balancer (ALB).
- Choose storage for files and relational data.
- Use metrics to narrow down application failures.

- Compare managed storage and database options, then relate monitoring signals to incident investigation.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Study the listener, forwarding rule and EC2 target group.<br>&emsp;+ Compare the health check path, target port and expected HTTP code with the server response.<br>&emsp;+ Relate this work to ALB listeners, target groups and health checks and note the relevant design or verification question.</td><td>15/10/2026</td><td>15/10/2026</td><td><a href="https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html">ALB health checks</a></td></tr>
<tr><td>6</td><td>- Examine an ALB 502 from an invalid response and a 504 from a timeout.<br>&emsp;+ Compare application logs and response times before proposing timeout changes.<br>&emsp;+ Relate this work to HTTP 502/504 symptoms and diagnostic evidence and note the relevant design or verification question.</td><td>16/10/2026</td><td>16/10/2026</td><td><a href="https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html">ALB troubleshooting</a></td></tr>
<tr><td>2</td><td>- Compare S3 objects with EC2-attached EBS volumes for an image upload feature.<br>&emsp;+ Study Block Public Access, encryption and versioning for accidental overwrites.<br>&emsp;+ Relate this work to S3 policies, encryption, versioning and public access and note the relevant design or verification question.</td><td>19/10/2026</td><td>19/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html">Amazon S3</a></td></tr>
<tr><td>3</td><td>- Map the EC2 application connection to an RDS for MySQL endpoint on port 3306.<br>&emsp;+ Review security group sources and distinguish connection timeouts from login failures.<br>&emsp;+ Relate this work to RDS relational data and DynamoDB access patterns and note the relevant design or verification question.</td><td>20/10/2026</td><td>20/10/2026</td><td><a href="https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html">RDS for MySQL</a></td></tr>
<tr><td>4</td><td>- Compare immediate HTTP responses with deferred image processing.<br>&emsp;+ Distinguish SQS queues, SNS notifications and Lambda execution in an event-driven design.<br>&emsp;+ Relate this work to CloudWatch alarms, SNS, SQS and Parameter Store roles and note the relevant design or verification question.</td><td>21/10/2026</td><td>21/10/2026</td><td><a href="https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html">Amazon SNS and SQS</a></td></tr>
</tbody>
</table>
</div>

### Week 3 Achievements

- I can explain how ALB routes traffic to EC2 and how the application uses RDS and S3.
- I can select the first diagnostic check from the HTTP status and target health.

- I can relate ALB health checks and CloudWatch signals to investigation steps, and compare common data-service patterns.
- I can choose between S3, RDS and DynamoDB by data type and access pattern rather than by service familiarity.

### References

- [ALB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [ALB troubleshooting](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [RDS for MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html)
- [Amazon SNS and SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)
- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
