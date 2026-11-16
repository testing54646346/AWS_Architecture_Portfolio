# Auto Scaling Group with Datadog Integration

**Lab ID:** L2-01-ASG Datadog+Nginx


Creation of an Auto Scaling Group and Launch Template to automatically deploy EC2 instances with a pre-configured Nginx web server and Datadog Agent for real-time monitoring and observability.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-10-Lambda](../Level%201%20Projects/L1-10-Lambda/L1-10-Lambda.md) · Next: —

***

## Project Summary

This project showcases a solution designed to solve a critical customer problem: maintaining application availability and performance under variable traffic loads. By architecting a resilient and scalable web server using an ***AWS Auto Scaling Group (ASG)***, the solution ensures 100% uptime and automatically handles traffic spikes, safeguarding a customer's revenue.

The infrastructure is fully automated using a **Launch Template**, enabling rapid deployment and ensuring consistent configurations. A key differentiator is the proactive monitoring capability, achieved by integrating a Datadog Agent. This setup provides continuous, real-time observability into key application metrics, allowing for proactive issue resolution before performance degrades.

This project highlights a blend of technical expertise with a focus on delivering business-critical outcomes, demonstrating how automation and observability can be combined to simplify operations and ensure a superior end-user experience.

**MMO pillar:** [Processing](../../Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md) and [Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) (hybrid Datadog on office and cloud during the pilot).

***

## Architecture

![ASG with Nginx and Datadog](docs/l2-01-asg-datadog-nginx.png)

[Source](docs/l2-01-asg-datadog-nginx.drawio)

The architecture consists of a single **Auto Scaling Group** that manages the lifecycle of EC2 instances. The ASG is configured with a **Launch Template**, which defines the instance type (`t2.micro`), the Amazon Machine Image (AMI), and a user data script. This script automatically executes upon instance launch to install and run both the Nginx web server and the Datadog Agent. 

The scaling policy for the ASG was defined with the following parameters: a minimum of 1 instance, a desired capacity of 3 instances, and a maximum of 5 instances. This configuration ensures the application can handle traffic spikes while maintaining cost efficiency during periods of low demand. The Datadog Agent, once installed, sends real-time metrics and logs from the Nginx server back to the Datadog platform, providing a centralized view of performance and health.

***

## Cost Analysis

This project's costs are minimal, primarily tied to the duration and number of EC2 instances running.

* **EC2 Instances:** The instances were configured to use the `t2.micro` instance type, which is eligible for the AWS Free Tier. The number of instances deployed was limited to a maximum of 5, which, for a temporary project, would not incur significant costs.

* **Datadog:** A free tier account with Datadog was used, which is sufficient for basic metrics and log collection, incurring no cost.

***

## Technologies and Services Used

* **AWS Services:**

    * **Amazon EC2:** The virtual server instances launched by the ASG.

    * **Auto Scaling Group:** The core service for managing instance scaling and availability.

    * **Launch Template:** Used to define the configuration for instances launched by the ASG.

* **Other Technologies:**

    * **Nginx:** An open-source web server used for serving content.

    * **Datadog Agent:** An application that runs on the instance to collect metrics, logs, and traces.

    * **User Data Script:** A script executed upon instance boot to automate software installation.

***

## Infrastructure Provisioning & Configuration

The ASG and Launch Template were configured primarily through the AWS Management Console to demonstrate the setup process.

* **Launch Template:** The Launch Template was configured to use an Amazon Linux 2 AMI and a `t2.micro` instance type. The most critical part of this step was adding a user data script that contained the necessary commands to install `nginx` and the `datadog-agent`.

* **Auto Scaling Group:** The ASG was created using the Launch Template. The scaling policy was configured to maintain a desired capacity of 3 instances, with the minimum and maximum set to 1 and 5, respectively.

***

## Implementation & Deployment

The automated deployment was triggered by creating the Auto Scaling Group.

1.  **Launch Template Creation:** A new Launch Template was created, specifying the instance details and the user data script for automated software installation.

**User Data Script**
```
#!/bin/bash
set -e

DD_API_KEY="{PUT_YOUR_KEY_HERE}"
DD_SITE="{{PUT_YOUR_DD_SITE_HERE}}"

bash -c "DD_API_KEY=${DD_API_KEY} DD_SITE=${DD_SITE} $(curl -L https://install.datadoghq.com/scripts/install_script_agent7.sh)"

sudo yum update -y
sudo yum install nginx -y
sudo systemctl start nginx.service
sudo systemctl enable nginx.service

```

2.  **Auto Scaling Group Creation:** An ASG was created, pointing to the Launch Template. The desired, minimum, and maximum instance counts were set to 3, 1, and 5, respectively.

3.  **Instance Provisioning:** The ASG automatically launched the desired number of instances. The user data script executed on each instance, installing and configuring Nginx and the Datadog Agent.

***

## Post-Deployment Validation & Teardown

After the ASG had provisioned the instances, verification was performed to confirm successful installation and data collection.

* **SSH Connection:** One of the provisioned instances was connected into via EC2 Instance Connect.

* **Service Status Check:** The `sudo systemctl status` command was used to check the status of both `nginx` and `datadog-agent`, which confirmed they were running successfully.

* **Datadog Dashboard:** The Datadog dashboard was opened to verify that metrics from the Nginx server were being received, confirming the agent was correctly configured and communicating with the Datadog platform.

* **Service Teardown:** The ASG was deleted, which automatically terminated all associated EC2 instances to avoid incurring further costs.

***

## Key Learnings & Challenges

The most significant learning was mastering the use of **user data scripts** to achieve true infrastructure automation. This technique eliminates the need for manual configuration on each instance and ensures consistency across all instances launched by the ASG. The project solidified the concept of **immutable infrastructure**, where instances are configured upon launch and replaced rather than manually updated.

A key challenge was correctly configuring the user data script with the Datadog API key, ensuring it was a one-time operation and handled securely. This reinforced the importance of secure credential management in an automated environment.

***

## Architecture Enhancements & Cost Optimisation for Production Environments

In a production environment, this solution would require several key enhancements for greater resilience, observability, and cost-effectiveness.

* **Load balancing:** A **Network Load Balancer (NLB)** would sit in front of the ASG for layer-4 traffic to instances in private subnets (aligned with the [MMO Processing](../../Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md) ingress model). Use an **Application Load Balancer (ALB)** only where the workload is HTTP/HTTPS.

* **Granular Scaling Policies:** Instead of a static desired capacity, more granular scaling policies would be implemented. This would involve using **CloudWatch metrics** (e.g., CPU utilization or request count per second) to automatically scale the number of instances up or down in response to real-time traffic changes.

* **Enhanced Monitoring:** The Datadog agent would be configured to sync application logs back to Datadog, providing real-time notifications on instance failures, anomalies, or other critical events. This would provide a more comprehensive view of the application's health.

* **Data Source Integration:** The Datadog instance would be linked with multiple other data sources (e.g., databases, other AWS services) to provide a unified observability platform for the entire application stack.

* **Infrastructure as Code (IaC):** The entire ASG and Launch Template configuration would be defined using **AWS CloudFormation** or **Terraform** to ensure the environment is repeatable, version-controlled, and easily deployable across multiple accounts.
