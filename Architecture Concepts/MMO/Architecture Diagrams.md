# MMO architecture diagrams

**Estimated reading time:** ~2 min

PNG embeds live in the pillar files. This page is the **index**: which figure to open and which box IDs it shares.

| Figure | Where it is embedded | Source |
|---|---|---|
| Phase 1 hybrid master | [Overview](./1.%20MMORPG%20Architecture%20Overview.md) | [phase-1-hybrid.drawio](diagrams/phase-1-hybrid.drawio) |
| Compute / ingress | [Processing](./2.%20MMORPG%20Architecture%20Processing.md) | [mmo-processing.drawio](diagrams/mmo-processing.drawio) |
| Files / asset tiers | [Storage](./3.%20MMORPG%20Architecture%20Storage.md) | [mmo-storage.drawio](diagrams/mmo-storage.drawio) |
| Player data | [Database](./4.%20MMORPG%20Architecture%20Database.md) | [mmo-database.drawio](diagrams/mmo-database.drawio) |
| Identity and controls | [Security](./5.%20MMORPG%20Architecture%20Security.md) | [mmo-security.drawio](diagrams/mmo-security.drawio) |
| Foundation map (read last) | [Network](./6.%20MMORPG%20Architecture%20Network.md) | [mmo-network.drawio](diagrams/mmo-network.drawio) |

Subnet pattern from the labs: [L1-07 VPC public/private](./diagrams/l1-07-vpc-public-private.md).

Same `MMO-*` box IDs on every figure so the maps can be pieced together.

## Box IDs

| Box ID | Component | Lab |
|---|---|---|
| MMO-NET-01 | VPC, subnets, IGW | L1-07 |
| MMO-NET-NAT | NAT Gateway | — |
| MMO-CMP-01 | Baseline world (private EC2) | L1-01 |
| MMO-CMP-02 | Overflow / ASG | L1-09, L2-01 |
| MMO-DB-01 | Player / character RDS | L1-05 |
| MMO-DB-02 | DynamoDB session store | L1-06 (Phase 3 on the map) |
| MMO-EDGE-01 | S3 patches / assets | L1-02 |
| MMO-SEC-01 | IAM baseline | L1-08 |
| MMO-OBS-01 | CloudWatch | L1-03, L1-04 |
| MMO-SRV-01 | Lambda hooks | L1-10 |
| MMO-API-01 | API Gateway session/auth | planned L3 |
| MMO-CACHE-01 | ElastiCache | — |

The diagrams in this folder are meant to be pieced together with the Level 1 and Level 2 lab extracts. Robotics is not in v1.
