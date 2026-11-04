# AWS Architecture Portfolio

Sales-engineering style AWS work: one customer-shaped use case, with hands-on labs as the proof.

**In one line:** A games studio moving an MMO from three office racks to AWS, hybrid first (one world, then the rest), shaped by discovery with the CEO, lead developer, IT and security.

**Start here:** [MMO use case: Overview](Architecture%20Concepts/MMO/1.%20Overview.md)

| If you want… | Open |
|---|---|
| The story (discovery, stakeholders, objections, pilot criteria) | [MMO Overview](Architecture%20Concepts/MMO/1.%20Overview.md) |
| Compute (EC2, Auto Scaling, NLB vs ALB, Lambda) | [Processing](Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture:%20Processing.md) |
| Files (S3, Glacier) | [Storage](Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture:%20Storage.md) |
| Player data (RDS, DMS) | [Database](Architecture%20Concepts/MMO/3.%20MMORPG%20Architecture:%20Database.md) |
| Identity, encryption, network lock-down | [Security](Architecture%20Concepts/MMO/5.%20MMORPG%20Architecture:%20Security.md) |
| Foundation map (read last): VPC, NLB, RDS, S3, VPN | [Network](Architecture%20Concepts/MMO/4.%20MMORPG%20Architecture:%20Network.md) |
| Hands-on service labs | [Level 1 Projects](Level%201%20Projects/) · [Level 2](Level%202%20Projects/) |

Read the MMO folder in that order: Overview, then the four pillars, **Network last**. Folder index: [Architecture Concepts/MMO/README.md](Architecture%20Concepts/MMO/README.md).

---

## Use cases

| Use case | Status | Entry |
|---|---|---|
| **MMO / game backend** | Active case study | [Overview](Architecture%20Concepts/MMO/1.%20Overview.md) |
| Robotics | In progress | [Architecture Concepts/Robotics Company/](Architecture%20Concepts/Robotics%20Company/) |
| Car manufacturing | In progress | [Architecture Concepts/Car Manufacturing Company/](Architecture%20Concepts/Car%20Manufacturing%20Company/) |

The MMO story is a **hybrid-first migration**: ~10k players on three office servers; Phase 1 moves one world (~3k) onto an M-family instance in Ireland with Auto Scaling max 2; Phase 2 is a full lift if the pilot holds; Phase 3 is containers and (only if measured) a second site for Poland.

---

## Labs (building blocks)

Each lab is a single service or a small pairing. They are the hands-on evidence behind the MMO boxes, not a separate beginner track.

| Lab | What it proves | Backs |
|---|---|---|
| [EC2 + Nginx](Level%201%20Projects/1.%20EC2%20Instance%20Config%20With%20Nginx/) | One instance serving traffic | Game instance |
| [S3 static hosting](Level%201%20Projects/2.%20Static%20Site%20Hosting/) | Bucket as origin for files | Patches / marketing (S3) |
| [CloudWatch + SNS alarms](Level%201%20Projects/3.%20Billing%20Alarms%20with%20Cloudwatch%20%26%20SNS/) | Cost and metric alerts | Pilot cost ceiling |
| [Cost budget](Level%201%20Projects/4.%20Cost%20Budget%20Alert%20Creation/) | Budget notifications | CEO cost fear |
| [RDS](Level%201%20Projects/5.%20Creating%20a%20Relational%20Database%20in%20RDS/) | Managed relational database | Player / character data |
| [DynamoDB](Level%201%20Projects/6.%20Dynamo%20DB/) | Key-value table | Optional later data path |
| [Public and private subnets](Level%201%20Projects/7.%20Creating%20Public%20%26Private%20Subnets/) | VPC split | NLB public, worlds and RDS private |
| [IAM users and groups](Level%201%20Projects/8.%20IAM%20User%20%26%20Group%20Configuration/) | Access baseline | Security / IT |
| [Auto Scaling Group](Level%201%20Projects/9.%20Creating%20an%20Auto-Scaling%20Group/) | Scale-out | Overflow instance (max 2, then 5–6) |
| [Lambda](Level%201%20Projects/10.%20Create%20Lambda%20Function/) | Event-driven compute | Purchases, quests, hours-played |
| [ASG + Datadog agent + Nginx](Level%202%20Projects/1.%20Auto%20Scaling%20Group%20with%20Automatic%20Datadog%20Agent%20%26%20Nginx%20Install.md) | Agent on every scale-out | Hybrid monitoring |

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
