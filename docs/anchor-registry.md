# Anchor registry — labs ↔ use cases

> **Canonical cross-link index** for [`AWS_Architecture_Portfolio`](https://github.com/testing54646346/AWS_Architecture_Portfolio).  
> When adding a lab or diagram box, **add a row here first**, then update the lab README and use-case README.

Spec: see vault note **AWS portfolio — lab ↔ use case ouroboros** (Lattice1000 `L1000/Portfolio/`).

---

## Level 1 labs (paths under `Level 1 Projects/`)

| Anchor ID | Folder | Service group | One-line outcome |
|---|---|---|---|
| L1-01 | `1. EC2 Instance Config With Nginx` | Compute | Single EC2 serves Nginx |
| L1-02 | `2. Static Site Hosting` | Storage / edge | S3 static site |
| L1-03 | `3. Billing Alarms with Cloudwatch & SNS` | Observability | Metric alarm → SNS |
| L1-04 | `4. Cost Budget Alert Creation` | FinOps | Budget notification |
| L1-05 | `5. Creating a Relational Database in RDS` | Database | RDS instance (teardown same session) |
| L1-06 | `6. Dynamo DB` | Database | DynamoDB table CRUD |
| L1-07 | `7. Creating Public &Private Subnets` | Network | VPC public/private subnets |
| L1-08 | `8. IAM User & Group Configuration` | Security | IAM users/groups/policies |
| L1-09 | `9. Creating an Auto-Scaling Group` | Compute | ASG + launch template |
| L1-10 | `10. Create Lambda Function` | Compute / serverless | Lambda handler |

---

## Level 2 labs

| Anchor ID | Path | Service group | One-line outcome |
|---|---|---|---|
| L2-01 | `Level 2 Projects/datadog-asg-nginx/` *(promote from `.md`)* | Observability + compute | ASG + User Data Nginx + Datadog Agent pattern |

---

## Level 3 labs (planned — create folder when LIVE)

| Anchor ID | Path | Service group | One-line outcome |
|---|---|---|---|
| L3-01 | `Level 3 Projects/l3-01-serverless-game-api-stub/` | Integration | HTTP API + Lambda + DynamoDB session stub |
| L3-02 | `Level 3 Projects/l3-02-s3-lambda-dynamodb/` | Integration | S3 event → Lambda → DynamoDB |
| L3-03 | `Level 3 Projects/l3-03-eventbridge-sqs/` | Integration | EventBridge → SQS → Lambda (Robotics telemetry mock) |

---

## MMO diagram boxes → anchors

| Box ID | Component | Anchor lab(s) | LIVE / ARCH | Notes |
|---|---|---|---|---|
| MMO-EDGE-01 | Static client / patch notes CDN | L1-02 | LIVE | L3-05 optional hybrid later |
| MMO-NET-01 | VPC, subnets, IGW | L1-07 | LIVE | |
| MMO-NET-NAT | Private egress via NAT GW | — | ARCH ONLY | Cost legend; see zero-cost rules |
| MMO-SEC-01 | IAM accounts / roles baseline | L1-08 | LIVE | Extend narrative to **roles** for SE |
| MMO-CMP-01 | Single game web / bastion Nginx | L1-01 | LIVE | Phase 1 single instance |
| MMO-CMP-02 | Autoscaling game / web tier | L1-09, L2-01 | LIVE | L2 = observability on scaled tier |
| MMO-OBS-01 | Metrics, alarms, budget | L1-03, L1-04 | LIVE | |
| MMO-DB-01 | Relational persistence | L1-05 | LIVE | Teardown same session |
| MMO-DB-02 | Session / inventory NoSQL | L1-06 | LIVE | |
| MMO-SRV-01 | Event / admin Lambda | L1-10 | LIVE | |
| MMO-API-01 | Public session API | L3-01 | planned | Maps to API GW + Lambda + DDB |
| MMO-PIPE-01 | Upload / metadata pipeline | L3-02 | planned | |
| MMO-GLOBAL-01 | Global Accelerator / multi-region | — | ARCH ONLY | From Processing.md phase 2 |
| MMO-CACHE-01 | ElastiCache session cache | — | ARCH ONLY | |
| MMO-GL-01 | GameLift / dedicated servers | — | ARCH ONLY | |

**Use case entry point:** `Architecture Concepts/MMO/README.md`  
**Pillar docs (read order):** `1. MMORPG Architecture Overview.md` -> `2. … Processing` -> `3. Storage` -> `4. Database` -> `5. Security` -> `6. … Network` (foundation map last).

---

## Robotics diagram boxes → anchors (seed)

| Box ID | Component | Anchor lab(s) | LIVE / ARCH |
|---|---|---|---|
| ROB-NET-01 | Industrial VPC / segmentation | L1-07 | LIVE |
| ROB-SEC-01 | Least-privilege IAM | L1-08 | LIVE |
| ROB-INT-01 | Telemetry fan-out | L3-03 | planned |
| ROB-OBS-01 | Plant floor → dashboards | L1-03, L2-01 | LIVE / mixed |

**Use case entry point:** `Architecture Concepts/Robotics Company/` *(L4 README TBD)*

---

## Suggested lab trails (interview “build order”)

**MMO lab trail (in each lab `**Trail:**` line):** L1-08 → L1-07 → L1-01 → L1-02 → L1-05 → L1-09 → L1-03 → L1-04 → L1-06 → L1-10 → L2-01  
**MMO minimum path (core only):** L1-08 → L1-07 → L1-01 → L1-09 → L1-03 → L1-06 → L1-10 → L3-01 (planned)  
**MMO observability depth:** trail includes L1-04 and ends at L2-01  
**Robotics integration path:** L1-08 → L1-07 → L3-03 → L1-03

---

## Changelog

| Date | Change |
|---|---|
| 2026-11-02 | Initial registry + MMO/ROB seed rows (ouroboros linking model) |
