# AWS Architecture Portfolio

Sales-engineering style AWS work: one customer-shaped use case, with hands-on labs as the proof.

**In one line:** A games studio moving an MMO from three office racks to AWS, hybrid first (one world, then the rest), shaped by discovery with the CEO, lead developer, IT and security.

**Start here:** [MMO use case: Overview](Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md)

| If you want… | Open |
|---|---|
| The story (discovery, stakeholders, fit/risks, pilot criteria) | [MMO Overview](Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) |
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
| [L1-01-EC2+Nginx](Level%201%20Projects/1.%20EC2%20Instance%20Config%20With%20Nginx/1.%20EC2%20Instance%20Config%20with%20Nginx%20Install.md) | One instance serving traffic | Game instance |
| [L1-02-S3+Static+Hosting](Level%201%20Projects/2.%20Static%20Site%20Hosting/2.%20S3%20Bucket%20Config.md) | Bucket as origin for files | Patches / marketing (S3) |
| [L1-03-CloudWatch+SNS+Billing](Level%201%20Projects/3.%20Billing%20Alarms%20with%20Cloudwatch%20%26%20SNS/3.%20Billing%20Alarms%20with%20Cloudwatch%20and%20SNS.md) | Cost and metric alerts | Pilot cost ceiling |
| [L1-04-Cost+Budget](Level%201%20Projects/4.%20Cost%20Budget%20Alert%20Creation/4.%20Creating%20a%20Cost%20Budget%20Alert%20in%20AWS.md) | Budget notifications | CEO cost fear |
| [L1-05-RDS](Level%201%20Projects/5.%20Creating%20a%20Relational%20Database%20in%20RDS/5.%20Creating%20a%20Relational%20Database%20with%20Amazon%20RDS.md) | Managed relational database | Player / character data |
| [L1-06-DynamoDB](Level%201%20Projects/6.%20Dynamo%20DB/Create%20A%20DynamoDB%20Table.md) | Key-value table | Optional later data path |
| [L1-07-VPC+Public+Private+Subnets](Level%201%20Projects/7.%20Creating%20Public%20%26Private%20Subnets/7.Creating%20a%20Public%20%26%20Private%20Subnet.md) | VPC split | NLB public, worlds and RDS private |
| [L1-08-IAM+Users+Groups](Level%201%20Projects/8.%20IAM%20User%20%26%20Group%20Configuration/8.%20IAM%20User%20and%20Group%20Configuration.md) | Access baseline | Security / IT |
| [L1-09-Auto+Scaling+Group](Level%201%20Projects/9.%20Creating%20an%20Auto-Scaling%20Group/9,%20Create%20Auto%20Scaling%20Group.md) | Scale-out | Overflow instance (max 2, then 5-6) |
| [L1-10-Lambda](Level%201%20Projects/10.%20Create%20Lambda%20Function/10.%20Create%20Lambda%20Function.md) | Event-driven compute | Purchases, quests, hours-played |
| [L2-01-ASG+Datadog+Nginx](Level%202%20Projects/1.%20Auto%20Scaling%20Group%20with%20Automatic%20Datadog%20Agent%20%26%20Nginx%20Install.md) | Agent on every scale-out | Hybrid monitoring |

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

*Private until go-live. Diagrams for the MMO folder are still to be added.*
