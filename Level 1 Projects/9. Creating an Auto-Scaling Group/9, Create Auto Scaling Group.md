# L1-09-Auto+Scaling+Group

Implementation of a basic Auto Scaling Group to ensure a minimum number of instances are available, with an SNS stream for notifications.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-05-RDS](../5.%20Creating%20a%20Relational%20Database%20in%20RDS/5.%20Creating%20a%20Relational%20Database%20with%20Amazon%20RDS.md) · Next: [L1-03-CloudWatch+SNS+Billing](../3.%20Billing%20Alarms%20with%20Cloudwatch%20%26%20SNS/3.%20Billing%20Alarms%20with%20Cloudwatch%20and%20SNS.md)

-----

## Project Summary

This project demonstrates an automated approach to ensuring a highly available and resilient EC2 environment. A static Auto Scaling Group was configured to maintain a desired baseline of running instances, providing a solution for continuous service availability. Leveraging an existing VPC, security group, and an Amazon SNS stream, this project highlights an efficient deployment model and showcases the implementation of a proactive notification system for key scaling events.

**MMO pillar:** [Processing](../../Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md) (overflow Auto Scaling; pilot uses min 1, max 2). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

-----

## Architecture

This project's architecture is centered around the Auto Scaling Group. A Launch Template defines the configuration for new instances, including the AMI, instance type, and associated security group. An Auto Scaling Group uses this template to ensure the number of running instances remains within a defined minimum and maximum range. An Amazon SNS topic is configured to receive notifications whenever a scaling event occurs, such as a new instance being launched or terminated. 

The Auto Scaling Group monitors the health of the instances it manages. If an instance fails, the group automatically launches a new one to replace it, and a notification is sent to the SNS stream.

-----

## Technologies and Services Used

* **AWS Services:**

    * **Amazon EC2:** For the virtual servers. A **`t3.micro`** instance type was selected to minimize costs during testing.

    * **Amazon EC2 Auto Scaling:** To automatically manage the number of instances.

    * **Amazon SNS:** Used for sending notifications about scaling events.

    * **Amazon VPC:** The foundational networking service where the instances and subnets reside.

    * **AWS Security Group:** Used as a virtual firewall for the instances.

* **Other Technologies:**

    * Linux CLI

-----

## Infrastructure Provisioning & Configuration

The Auto Scaling Group was configured with basic, static parameters to ensure a fixed number of instances were always running.

* **Number of Instances:**

    * **Min:** 1

    * **Desired:** 3

    * **Max:** 5

* **Network & Instance Details:**
    * The group was configured to use an **existing VPC, subnet, and security group**.
    * A **launch template** specified the **`t3.micro`** instance type, chosen to minimize costs during testing.

* **Notifications:**
    * An **Amazon SNS stream** was configured to receive real-time notifications for all scaling actions.

-----

## Implementation & Deployment

1.  **Create a Launch Template:** A new Launch Template was created to define the instance configuration, including the AMI, instance type, and key pair.

2.  **Create the Auto Scaling Group:** The Auto Scaling Group was created, referencing the launch template. The group was configured to use existing VPC and subnets. The desired, minimum, and maximum instance counts were set to 3, 1, and 5 respectively.

3.  **Configure SNS Notifications:** A new SNS topic was created and connected to the Auto Scaling Group to receive email notifications whenever a scaling event occurred.

-----

## Key Learnings & Challenges

This project's primary lesson was understanding the core function of an Auto Scaling Group. By setting the desired capacity to 3, the group automatically launched three instances, demonstrating its ability to maintain a fixed number of resources. An instance was manually terminated to observe behaviour and was swiftly replaced by the Auto-Scaling policy. This highlighted the difference between static and dynamic scaling. 

While this project used a basic, static policy, it provided the essential foundation for more advanced, metric-based scaling. The SNS notification system also proved to be an invaluable tool, providing real-time alerts on the group's activity.

-----

## Architecture Enhancements & Cost Optimisation for Production Environments

If this project was conducted in a production environment, several key considerations and enhancements would be necessary to ensure it is secure, scalable, and cost-effective.

* **Dynamic Scaling:** Instead of a fixed number of instances, a **dynamic scaling policy** would be enabled. This would automatically scale the group based on **CloudWatch metrics** like incoming traffic, ensuring high availability and optimal performance. If reserved instances were part of the infrastructure, the policy would prioritise those instances to make use of the cost benefits.

* **Elastic load balancing:** A **Network Load Balancer (NLB)** in a public subnet would register game or application targets in **private subnets** and perform **health checks** at layer 4 (UDP or TCP). That matches scaled game-world ingress in this portfolio's [MMO use case](../../Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md). Use an **Application Load Balancer (ALB)** only for **HTTP/HTTPS** APIs, not live UDP worlds.

* **Rightsizing:** The **`t3.micro`** instance type, suitable for testing, would be **rightsized** to a more powerful, production-ready instance type based on the expected traffic and compute needs of the applicationwhile keeping cost in mind.

* **Instance Maintenance Policy:** The **instance maintenance policy** would be carefully selected based on the business's priorities. Either **cost** (allowing for older, cheaper instances) or **availability** (ensuring all instances are the latest model) would be prioritized based on budget and application needs.

-----