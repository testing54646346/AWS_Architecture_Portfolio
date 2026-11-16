# AWS VPC Subnet Configuration

**Lab ID:** L1-07-VPC Public+Private Subnets


**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-08-IAM Users+Groups](../L1-08-IAM Users+Groups/L1-08-IAM Users+Groups.md) · Next: [L1-01-EC2 Nginx](../L1-01-EC2 Nginx/L1-01-EC2 Nginx.md)

## Project Summary

This project outlines the architecture and deployment of a foundational AWS Virtual Private Cloud (VPC) with a public and private subnet. This setup provides a secure and scalable network environment for hosting a two-tier application, such as a web server in the public subnet and a database or application server in the private subnet. The public subnet allows for internet-facing resources, while the private subnet ensures that backend resources are protected from direct public access.

**MMO pillar:** [Network](../../Architecture%20Concepts/MMO/6.%20MMORPG%20Architecture%20Network.md) (NLB in public, worlds and RDS in private) and [Security](../../Architecture%20Concepts/MMO/5.%20MMORPG%20Architecture%20Security.md) (tier separation). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

## Architecture

![VPC public and private subnets](docs/l1-07-vpc-public-private.png)

[Source](docs/l1-07-vpc-public-private.drawio)

The core of this architecture is a single AWS VPC that is divided into two distinct subnets.

  * **VPC (Virtual Private Cloud):** An isolated virtual network that serves as the foundation for the entire infrastructure. This provides full control over the network configuration, including IP address ranges, subnets, and security groups.
  * **Public Subnet:** A subnet with a route to an **Internet Gateway (IGW)**. Resources deployed in this subnet can communicate with the internet. This is where you would place public-facing components like Load Balancers, Bastion hosts, or front-end web servers.
  * **Private Subnet:** A subnet with no direct route to the Internet Gateway. Instead, it routes traffic through a **NAT Gateway** in the public subnet. This design pattern protects backend resources, such as databases and application servers, from being directly exposed to the internet while still allowing them to initiate outbound traffic for software updates or patches.
  * **Internet Gateway (IGW):** A horizontally scaled, redundant, and highly available VPC component that allows communication between instances in your VPC and the internet.
  * **NAT Gateway (Network Address Translation):** A managed AWS service that enables instances in a private subnet to connect to the internet or other AWS services, but prevents the internet from initiating connections to those instances.
  * **Route Tables:** Control the flow of network traffic from your subnets. The public subnet's route table points to the IGW, while the private subnet's route table points to the NAT Gateway.

## Technologies and Services Used

  * **Amazon VPC:** The core networking service.
  * **Amazon EC2:** For launching instances to test connectivity.
  * **Internet Gateway (IGW):** A critical component for public subnet connectivity.
  * **NAT Gateway:** Provides outbound internet access for the private subnet.
  * **Route Tables:** Used to define network traffic routes.
  * **Security Groups & Network ACLs (NACLs):** Used to control inbound and outbound traffic at the instance and subnet level, respectively.

## Implementation & Deployment

### Step 1: Create the VPC

1.  Navigate to the VPC dashboard in the AWS Management Console.
2.  Click "Create VPC" and define a Classless Inter-Domain Routing (CIDR) block for your VPC (e.g., `10.0.0.0/16`). This block will be used for all subnets within the VPC.

### Step 2: Create Subnets

1.  From the VPC dashboard, go to "Subnets" and click "Create Subnet."
2.  **Public Subnet:**
      * Associate with the VPC created in Step 1.
      * Choose an Availability Zone.
      * Specify a smaller CIDR block (e.g., `10.0.1.0/24`) that falls within the VPC's CIDR range.
3.  **Private Subnet:**
      * Associate with the same VPC.
      * Choose the **same Availability Zone** as the public subnet. This is a critical point as NAT Gateways are tied to a specific AZ.
      * Specify a different CIDR block (e.g., `10.0.2.0/24`).

### Step 3: Configure Internet Connectivity

1.  **Create an Internet Gateway:** Go to "Internet Gateways" and click "Create internet gateway." After creation, attach it to your VPC.
2.  **Create a Public Route Table:** Go to "Route Tables," create a new one, and associate it with the public subnet. Add a route with a destination of `0.0.0.0/0` (all traffic) and a target of the newly created IGW.

### Step 4: Configure Outbound Private Connectivity

1.  **Create a NAT Gateway:** Go to "NAT Gateways," click "Create NAT Gateway," and place it in the public subnet. You must allocate a new Elastic IP address to it.
2.  **Create a Private Route Table:** Create a new route table and associate it with the private subnet. Add a route with a destination of `0.0.0.0/0` and a target of the NAT Gateway.

### Step 5: Final Touches

  * **Public IP Assignment:** For the public subnet, modify its settings to **enable auto-assign public IPv4 addresses** on new instances. This isn't necessary for the private subnet.

## Post-Deployment Validation & Teardown

To ensure the setup is working as expected:

  * **Public Subnet Test:** Launch an EC2 instance in the public subnet and verify you can SSH into it using its public IP address.
  * **Private Subnet Test:** Launch an EC2 instance in the private subnet. You should **not** be able to SSH into it directly. To verify outbound connectivity, SSH into an instance in the public subnet and then use a "jump box" approach to SSH into the private instance. From the private instance, you can run a command like `ping google.com` to confirm it can reach the internet.

## Key Learnings & Challenges

  * **Availability Zone Dependency:** A major learning point is that a NAT Gateway is tied to a specific Availability Zone. If you plan to deploy your application across multiple AZs for high availability, you must create a separate public subnet, private subnet, and NAT Gateway for each AZ.
  * **CIDR Overlap:** Ensuring that the CIDR blocks for your VPC and subnets do not overlap with each other or with your on-premises network (if a VPN connection is planned) is a critical planning step.
  * **Security Layering:** The combination of Security Groups (instance-level) and Network ACLs (subnet-level) provides a powerful, multi-layered security model. Understanding the stateless nature of NACLs versus the stateful nature of Security Groups is key to effective network security.

## Architecture Enhancements & Cost Optimisation for Production Environments

  * **Multi-AZ Deployment:** For production, this architecture should be replicated across multiple Availability Zones to ensure high availability and disaster recovery.
  * **VPC Peering/Transit Gateway:** For connecting multiple VPCs, consider using VPC Peering or a centralized Transit Gateway to manage network traffic.
  * **AWS PrivateLink:** To securely access AWS services like S3 or DynamoDB from the private subnet without using a NAT Gateway or an Internet Gateway, you can use VPC endpoints via AWS PrivateLink, which keeps traffic within the Amazon network.
