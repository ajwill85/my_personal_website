---
title: "How Amazon Q and Terraform Destroy saved me $100 a month!"
date: "2026-04-14"
category: "DevOps"
excerpt: "A sentiment-analyzer side project sat idle and added about $100 a month to my AWS bill. Cost Explorer made the spike obvious, Amazon Q found the NAT gateway behind it, and terraform destroy shut the stack down."
tags: ["AWS", "DevOps", "Terraform", "Amazon Q", "Cost Explorer", "EC2", "Cost Optimization"]
---

## The bill I was not watching

For a couple of months my AWS account was quiet. October and November 2025 were about $10 each, mostly a WAF web ACL, KMS, and a Cloud Institute subscription. Then I started working on a sentiment-analyzer side project in late December, and I left the infrastructure running after I stopped working on it.

Cost Explorer, grouped by service from October 2025 through March 2026, put the total at $490.04. The average for those six months was $81.67 across 31 services.

![Cost and usage overview: $490.04 total, $81.67 average monthly cost, 31 services](../../../public/blog/terraform-destroy-cost-overview.png)

The average per month doesn't tell you much about what's going on. Considering I was working on multiple projects using AWS, I couldn't really tell why the costs increased so much. Looking at the averages doesn't allow you to see what is causing the issue. So I dug deeper.

![Monthly cost and usage by service, October 2025 through March 2026](../../../public/blog/terraform-destroy-cost-monthly.png)

| Month | Total | What changed |
| --- | --- | --- |
| Oct 2025 | $10.36 | Baseline. WAF was about $8 of it. |
| Nov 2025 | $10.31 | Same quiet month. |
| Dec 2025 | $73.95 | The project stack shows up, plus $58 of Skill Builder, a $15 domain registration, and a $29 refund. |
| Jan 2026 | $148.94 | Peak. Skill Builder was another $29. |
| Feb 2026 | $103.98 | No Skill Builder charge. This is close to the idle stack by itself. |
| Mar 2026 | $142.50 | The stack was still running, plus $29 of Skill Builder. |

Skill Builder ($116 over the period) and the Cloud Institute subscription are learning charges. The domain registration was a one-time $15. The refund was $29 in December. Take those out, and the idle project was still about $100 to $110 a month in January, February, and March.

## It was not an EC2 instance

The service name that kept growing was EC2-Other: $8 in December, $39 in January, $30 in February, and $34 in March. EC2-Instances, the line for actual instance hours, was $0.00 for the whole export. I did not remember launching an instance, so I asked Amazon Q:

> Which website is linked to the EC2 usage?

Q checked `DescribeInstances` and `DescribeAddresses` in us-east-1. There were no instances running. What it did find was three Elastic IP addresses: two attached to Application Load Balancers, and one tagged for the sentiment-analyzer NAT gateway.

That matched the daily graph. On April 1 the tooltip broke the day down to $4.12, and two of the lines are exact hourly prices:

- EC2-Other was $1.08, which is one NAT gateway at $0.045 an hour for 24 hours.
- Elastic Load Balancing was $0.54, which is one Application Load Balancer for the same day.

RDS, ElastiCache, VPC, and ECS were still on the bill next to them. The NAT gateway was the expensive surprise, not a forgotten `t3`.

![Daily cost and usage for April 1 through April 12, with the April 1 service breakdown](../../../public/blog/terraform-destroy-cost-daily.png)

The bars stay near $4 a day through April 10, then fall off. At that run rate the stack was on pace for roughly $120 in April.

## What terraform destroy would not delete

I tore the project down with Terraform. The daily chart is the before-and-after: the NAT gateway, load balancer, database, cache, and ECS service stop showing up as full days.

`terraform destroy` did not remove the S3 bucket or the ECR repository. Both still had objects in them, and AWS refuses to delete a non-empty bucket or a repository that still has images. That is a good thing, because in a real environment we wouldn't want to accidentally delete data that we intended to keep. Terraform will not empty them unless the resource was created with `force_destroy` set, which I do not want as a default on anything that holds data. I deleted the leftover objects in the console, then deleted the bucket and the repository.

ECR had only cost $6.92 across the whole export, and S3 was under a dollar. The money was the idle network and data services, not storage.

## What I would do differently

The useful check was not "do I have instances?" It was EC2-Other. A NAT gateway bills there, all day, whether or not anything is calling it.

Next time a side project goes idle I want three things in place before I forget the stack exists:

- A cost anomaly alert, or at least a monthly look at Cost Explorer grouped by service.
- Tags on the NAT gateway, load balancer, and database so a bill can be tied to a project without asking Q to inventory the account.
- `terraform destroy` as part of finishing the experiment, and a separate pass for S3 and ECR, that way if there's any real data I want to keep it's not deleted automatically.

Creating personal projects like these are a great way to not only learn how to build in AWS, but also learn how to manage speending in a low pressure environment. 

I can't get the money back, so I'll count this as the cost of education!