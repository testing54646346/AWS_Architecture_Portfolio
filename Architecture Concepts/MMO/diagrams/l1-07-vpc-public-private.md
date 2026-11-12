# L1-07: VPC with public and private subnets (diagram mockup)

Source lab: [Creating Public & Private Subnets](../../../Level%201%20Projects/7.%20Creating%20Public%20%26Private%20Subnets/7.Creating%20a%20Public%20%26%20Private%20Subnet.md). Plain boxes only — same layout as the lab prose (IGW on public route table, NAT in public subnet, private default route to NAT, no inbound internet to private instances).

```mermaid
flowchart TB
  Internet(("Internet"))

  subgraph VPC["VPC (e.g. 10.0.0.0/16)"]
    IGW["Internet Gateway<br/>(attached to VPC)"]

    subgraph Public["Public subnet (e.g. 10.0.1.0/24)<br/>Route: 0.0.0.0/0 → IGW"]
      NAT["NAT Gateway + Elastic IP"]
      PubEC2["EC2 test / bastion<br/>may have public IP"]
    end

    subgraph Private["Private subnet (e.g. 10.0.2.0/24)<br/>Route: 0.0.0.0/0 → NAT"]
      PrivEC2["EC2 backend<br/>no public IP"]
    end
  end

  Internet <-->|"inbound/outbound"| IGW
  IGW <-->|"public subnet traffic"| Public
  PrivEC2 -->|"outbound only<br/>(updates, patches)"| NAT
  NAT --> IGW
  Internet -.-x|"no direct path"| PrivEC2
  PubEC2 -.->|"jump box SSH (lab test)"| PrivEC2
```

**Read against the lab:** public tier reaches the internet through the IGW; private tier initiates outbound traffic through the NAT Gateway in the public subnet; the internet cannot open connections to the private instance. Production notes in the lab add multi-AZ NAT and VPC endpoints (e.g. S3); this diagram is the single-AZ pattern from the write-up.
