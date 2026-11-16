# MMO Architecture Concepts

**Estimated reading time:** ~1 min (index only; full walkthrough ~34 min)

**Start here:** [1. MMORPG Architecture Overview.md](./1.%20MMORPG%20Architecture%20Overview.md) (hybrid-first use case: discovery, stakeholders, proposal, fit/risks, pilot criteria).

Read the pillars in **numeric order**. **6. Network** is the foundation map and comes **last**; it shows where Processing, Storage, Database and Security sit on the wire.

| # | Doc | Role | Read time |
|---|-----|------|-----------|
| 1 | [MMORPG Architecture Overview.md](./1.%20MMORPG%20Architecture%20Overview.md) | Use-case walkthrough | ~8 min |
| 2 | [Processing](./2.%20MMORPG%20Architecture%20Processing.md) | Game server / compute | ~4 min |
| 3 | [Storage](./3.%20MMORPG%20Architecture%20Storage.md) | S3, Glacier, asset tiers | ~3 min |
| 4 | [Database](./4.%20MMORPG%20Architecture%20Database.md) | Player / character / activity; RDS / DMS / AWS Backup | ~3 min |
| 5 | [Security](./5.%20MMORPG%20Architecture%20Security.md) | Identity, encryption, threat detection | ~5 min |
| 6 | [Network](./6.%20MMORPG%20Architecture%20Network.md) | VPC, NLB, private RDS and S3 paths, VPN (**read last**) | ~8 min |

**Diagrams:** [Architecture Diagrams.md](./Architecture%20Diagrams.md) (index + box IDs). Each pillar embeds its PNG; Overview is the hybrid master.

**Phase labels (all pillar docs):** Phase 1 = pilot (one server) · Phase 2 = full lift-and-shift · Phase 3 = expansion (Poland, edge, scale-out data/security/compute as needed).
