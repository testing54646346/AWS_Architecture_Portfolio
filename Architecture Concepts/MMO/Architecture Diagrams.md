# MMO architecture diagrams

**Estimated reading time:** ~2 min

PNG embeds live in the pillar files. This page is the **index**: which figure to open, which box IDs it shares, and whether the box is **LIVE** (solid) or **ARCH ONLY** (dashed).

| Figure | Where it is embedded | Source |
|---|---|---|
| Phase 1 hybrid master | [Overview](./1.%20MMORPG%20Architecture%20Overview.md) | [phase-1-hybrid.drawio](diagrams/phase-1-hybrid.drawio) |
| Compute / ingress | [Processing](./2.%20MMORPG%20Architecture%20Processing.md) | [mmo-processing.drawio](diagrams/mmo-processing.drawio) |
| Files / asset tiers | [Storage](./3.%20MMORPG%20Architecture%20Storage.md) | [mmo-storage.drawio](diagrams/mmo-storage.drawio) |
| Player data | [Database](./4.%20MMORPG%20Architecture%20Database.md) | [mmo-database.drawio](diagrams/mmo-database.drawio) |
| Identity and controls | [Security](./5.%20MMORPG%20Architecture%20Security.md) | [mmo-security.drawio](diagrams/mmo-security.drawio) |
| Foundation map (read last) | [Network](./6.%20MMORPG%20Architecture%20Network.md) | [mmo-network.drawio](diagrams/mmo-network.drawio) |

Subnet pattern from the labs: [L1-07 VPC public/private](./diagrams/l1-07-vpc-public-private.md).

**Legend:** solid border = **LIVE** lab exists · dashed = **ARCHITECTURE ONLY**. Same `MMO-*` box IDs on every figure so the maps can be pieced together.

## Box IDs

| Box ID | Component | LIVE / ARCH | Anchor lab(s) |
|---|---|---|---|
| MMO-NET-01 | VPC, subnets, IGW | LIVE | L1-07 |
| MMO-NET-NAT | NAT Gateway | ARCH ONLY | — |
| MMO-CMP-01 | Baseline world (private EC2) | LIVE | L1-01 |
| MMO-CMP-02 | Overflow / ASG | LIVE | L1-09, L2-01 |
| MMO-DB-01 | Player / character RDS | LIVE | L1-05 |
| MMO-DB-02 | DynamoDB session store | LIVE (Phase 3 on the map) | L1-06 |
| MMO-EDGE-01 | S3 patches / assets | LIVE | L1-02 |
| MMO-SEC-01 | IAM baseline | LIVE | L1-08 |
| MMO-OBS-01 | CloudWatch | LIVE | L1-03, L1-04 |
| MMO-SRV-01 | Lambda hooks | LIVE | L1-10 |
| MMO-API-01 | API Gateway session/auth | ARCH / planned L3 | — |
| MMO-CACHE-01 | ElastiCache | ARCH ONLY | — |

NLB UDP, Site-to-Site VPN, KMS, GuardDuty, WAF, and IAM Identity Center are drawn as **ARCH ONLY** (dashed) until a lab exists.

The diagrams in this folder are meant to be pieced together with the Level 1 and Level 2 lab extracts. Robotics is not in v1.
