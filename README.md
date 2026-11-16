# AWS Architecture Portfolio

Sales-engineering style AWS work: one customer-shaped use case, with hands-on labs as the proof.

**In one line:** A games studio moving an MMO from three office racks to AWS, hybrid first (one world, then the rest), shaped by discovery with the CEO, lead developer, IT and security.

**Start here:** [MMO use case: Overview](Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md)

| If you want… | Open |
|---|---|
| The story (discovery, stakeholders, fit/risks, pilot criteria) | [MMO Overview](Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) |
| The diagrams (hybrid master + five pillars) | [MMO Architecture Diagrams](Architecture%20Concepts/MMO/Architecture%20Diagrams.md) |
| Compute (EC2, Auto Scaling, NLB vs ALB, Lambda) | [Processing](Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md) |
| Files (S3, Glacier) | [Storage](Architecture%20Concepts/MMO/3.%20MMORPG%20Architecture%20Storage.md) |
| Player data (RDS, DMS, AWS Backup) | [Database](Architecture%20Concepts/MMO/4.%20MMORPG%20Architecture%20Database.md) |
| Identity, encryption, network lock-down | [Security](Architecture%20Concepts/MMO/5.%20MMORPG%20Architecture%20Security.md) |
| Foundation map (read last): VPC, NLB, RDS, S3, VPN | [Network](Architecture%20Concepts/MMO/6.%20MMORPG%20Architecture%20Network.md) |
| Hands-on service labs | [Level 1 Projects](Level%201%20Projects/) · [Level 2](Level%202%20Projects/) |

Read the MMO folder in numeric order: **1 Overview** → pillars **2-5** → **6 Network last**. Folder index: [Architecture Concepts/MMO/README.md](Architecture%20Concepts/MMO/README.md).

---

## Labs (building blocks)

Each lab is a single service or a small pairing. They are the hands-on evidence behind the MMO boxes, not a separate beginner track.

| Lab | What it proves | Backs |
|---|---|---|
| [L1-01-EC2 Nginx](Level%201%20Projects/L1-01-EC2%20Nginx/L1-01-EC2%20Nginx.md) | One instance serving traffic | Game instance |
| [L1-02-S3 Static Hosting](Level%201%20Projects/L1-02-S3%20Static%20Hosting/L1-02-S3%20Static%20Hosting.md) | Bucket as origin for files | Patches / marketing (S3) |
| [L1-03-CloudWatch+SNS Billing](Level%201%20Projects/L1-03-CloudWatch%2BSNS%20Billing/L1-03-CloudWatch%2BSNS%20Billing.md) | Cost and metric alerts | Pilot cost ceiling |
| [L1-04-Cost Budget](Level%201%20Projects/L1-04-Cost%20Budget/L1-04-Cost%20Budget.md) | Budget notifications | CEO cost fear |
| [L1-05-RDS](Level%201%20Projects/L1-05-RDS/L1-05-RDS.md) | Managed relational database | Player / character data |
| [L1-06-DynamoDB](Level%201%20Projects/L1-06-DynamoDB/L1-06-DynamoDB.md) | Key-value table | Optional later data path |
| [L1-07-VPC Public+Private Subnets](Level%201%20Projects/L1-07-VPC%20Public%2BPrivate%20Subnets/L1-07-VPC%20Public%2BPrivate%20Subnets.md) | VPC split | NLB public, worlds and RDS private |
| [L1-08-IAM Users+Groups](Level%201%20Projects/L1-08-IAM%20Users%2BGroups/L1-08-IAM%20Users%2BGroups.md) | Access baseline | Security / IT |
| [L1-09-Auto Scaling Group](Level%201%20Projects/L1-09-Auto%20Scaling%20Group/L1-09-Auto%20Scaling%20Group.md) | Scale-out | Overflow instance (max 2, then 5-6) |
| [L1-10-Lambda](Level%201%20Projects/L1-10-Lambda/L1-10-Lambda.md) | Event-driven compute | Purchases, quests, hours-played |
| [L2-01-ASG Datadog+Nginx](Level%202%20Projects/L2-01-ASG%20Datadog%2BNginx/L2-01-ASG%20Datadog%2BNginx.md) | Agent on every scale-out | Hybrid monitoring |

Labs are built to be torn down the same session. Idle NAT, always-on extras and similar standing cost are called out in the use case, not left running.

---

## Layout

```text
Architecture Concepts/   Use cases (start with MMO)
  MMO/                   Overview + five pillars
Level 1 Projects/        Single-service labs
Level 2 Projects/        Integrated lab (Datadog on ASG)
```

---

*Private until go-live.*
