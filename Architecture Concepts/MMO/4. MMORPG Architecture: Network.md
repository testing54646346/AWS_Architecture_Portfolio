# MMORPG Network Heavy Architecture

This document outlines the core network architecture for a small-scale multiplayer online game, built on AWS. The design prioritizes resilience, performance, security, and scalability to support an initial launch and future growth. 🚀

***

### 🗺️ Core Network Architecture

The architecture is based on a robust, single-VPC model that provides a solid foundation for all services.

-   **Single VPC:** All resources reside within one Virtual Private Cloud (VPC) that spans multiple Availability Zones (AZs) in the **EU West (Ireland)** region. This standard and highly resilient approach simplifies networking and management.

-   **Availability Zones (AZs):** 2 to 3 separate AZs will be used to ensure high availability. By deploying redundant resources across different AZs, the game remains operational even if an entire data center becomes unavailable.

-   **Subnets:** The VPC is divided into a mix of public and private subnets within each AZ.
    -   **Public Subnets:** These subnets are where public-facing services, like **Load Balancers (ELBs)**, reside. They have a direct route to the Internet Gateway.
    -   **Private Subnets:** These subnets host all sensitive resources, including game servers, databases, and internal services. They have no direct access to the internet, providing a secure, isolated environment.

-   **Internet Gateway (IGW):** The IGW acts as a single, controlled entry and exit point for all public internet traffic into the VPC. All player-facing traffic and external communications flow through this chokepoint.

-   **NAT Gateway:** Positioned in a public subnet, the NAT Gateway enables instances in private subnets to initiate secure **outbound** connections to the internet (e.g., to download software updates or send logs to Datadog) while remaining completely unreachable from the outside.

-   **Network Transit Gateway (TGW):** This is the solution for future scalability. While all services currently reside in a single VPC, the TGW is configured as a central hub. This allows for easy connection of future VPCs (e.g., for different regions, a development environment, or new services) in a clean and manageable hub-and-spoke model, avoiding the complexity of a full-mesh VPC peering network.

***

### 🎮 Core Services

The game's main services will run on this network:

-   **EC2 Instances:** The game servers will initially run on EC2 instances. Auto Scaling Groups will be used to dynamically adjust the number of instances based on player demand, ensuring optimal performance and cost-efficiency.
-   **Amazon RDS:** Player data, character progression, and world state will be stored in a relational database, managed by RDS for high availability and automatic backups.
-   **Amazon S3:** Used as a central repository for all static game assets, models, marketing materials, and other core files. S3 is highly durable and scalable.

***

### 🔒 Security

Security is built in layers, starting at the network level and implemented iteratively.

-   **Firewalls:** **Network Access Control Lists (NACLs)** at the subnet level and **Security Groups** at the instance level will be configured to act as firewalls, controlling both inbound and outbound traffic.
-   **AWS GuardDuty:** This service provides continuous threat detection, monitoring the network for malicious activity and unauthorized behavior.
-   **VPC Flow Logs:** VPC Flow Logs will be collected and analyzed to monitor all IP traffic within the network, providing crucial data for security auditing and troubleshooting.

***

### 🚀 Future Plans

-   **Containers:** A recognition of the long-term benefits of containerization. A migration from EC2 instances to a container orchestration service like **Amazon ECS** or **EKS** will improve resource utilization and streamline deployments as the game grows.

-   **Direct Connect:** As the player base expands and a direct, high-speed connection between an office and the AWS environment is required, an evaluation of the need for **AWS Direct Connect** to bypass the public internet for critical administrative tasks will be conducted.
