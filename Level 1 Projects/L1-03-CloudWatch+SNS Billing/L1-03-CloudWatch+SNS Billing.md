# AWS Billing Alarm with CloudWatch & SNS

**Lab ID:** L1-03-CloudWatch+SNS Billing


Creation of an automated billing alarm using Amazon CloudWatch and Amazon SNS to monitor estimated AWS costs and send email alerts.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-09-Auto Scaling Group](../L1-09-Auto Scaling Group/L1-09-Auto Scaling Group.md) · Next: [L1-04-Cost Budget](../L1-04-Cost Budget/L1-04-Cost Budget.md)

***

## Project Summary

This project demonstrates the process of setting up an automated **Cloud Financial Management** system to monitor estimated AWS costs. The goal was to use core AWS services like **CloudWatch** and **SNS** to create a system that would send notifications if estimated charges exceeded a predetermined threshold. This simple but essential setup gives peace of mind and prevents any unexpected costs, serving as a foundational step for any solutions architect.

**MMO pillar:** [Security](../../Architecture%20Concepts/MMO/5.%20MMORPG%20Architecture%20Security.md) (AWS-side metric and spend guardrails) and [Processing](../../Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md) (pilot alarms alongside Datadog). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

***

## Architecture

![CloudWatch billing alarm and SNS](docs/l1-03-cloudwatch-sns-billing.png)

[Source](docs/l1-03-cloudwatch-sns-billing.drawio)

This project uses a simple, event-driven architecture. The flow of data is straightforward:

1.  First, billing metrics were enabled in the AWS Billing console, which sent the `EstimatedCharges` metric to **Amazon CloudWatch**.

2.  A **CloudWatch alarm** was created to continuously monitor this metric.

3.  The alarm was configured to change its state to `ALARM` if the estimated charges gwento over the set threshold.

4.  When the alarm state changed, it triggered a notification to an **Amazon SNS topic**.

5.  Finally, SNS delivered an email alert to the configured email address, with a notification that the account may have gone over budget. 

***

## Cost Analysis

This solution is highly cost-effective and, for a single user, operates well within the free tier.

* **CloudWatch Alarms:** The free tier includes 10 alarms.

* **CloudWatch Metrics:** The free tier includes 10 metrics.

* **SNS Notifications:** The free tier includes 1,000 email deliveries.

For a single user account, the setup incurred **no costs** as it stays well within the free tier limits.

***

## Technologies and Services Used

* **AWS Services:**

    * **Amazon CloudWatch:** Used to create the alarm that monitors estimated charges.

    * **Amazon SNS:** Used to send a simple email alert when the CloudWatch alarm is triggered.

    * **AWS Billing & Cost Management:** The console where billing alerts are enabled and where the cost data originates.

* **Other Technologies:**

    * **Email:** For receiving the alert from SNS.

***

## Infrastructure Provisioning & Configuration

This project was built manually through the AWS Management Console to better understand each service's configuration. It's important to note that billing metric data is only available in the **US East (N. Virginia)** region, so all work in CloudWatch had to be done there.

* **Billing Metric Configuration:** The first step was to enable **Receive CloudWatch Billing Alerts** in the AWS Billing dashboard. This was the key to getting the `EstimatedCharges` metric data flowing into CloudWatch.

* **CloudWatch Alarm:** An alarm was created to trigger if the "Maximum" value of the `EstimatedCharges` metric went "Greater" than a small dollar amount over a 6-hour period.

* **SNS Topic and Subscription:** A new SNS topic was created to receive the alarm's notification. An email subscription was added to the topic, which was confirmed via a link sent to the configured email address.

***

## Implementation & Deployment

The billing alarm was deployed following a clear, three-step process:

1.  **Enable Billing Alerts:** In the AWS Billing console, the "Receive CloudWatch Billing Alerts" option was enabled under Billing preferences.

2.  **Create the CloudWatch Alarm:** A new CloudWatch alarm was created, monitoring the `EstimatedCharges` metric in the US East (N. Virginia) region. The alarm threshold was set to a small dollar amount to ensure it would be easily triggered for testing.

3.  **Configure SNS Notification:** An SNS topic and email subscription were created as the alarm's action. The subscription was then confirmed by clicking a link in the verification email.

***

## Post-Deployment Validation & Teardown

* **SNS Subscription:** The email subscription was validated by clicking the confirmation link sent by AWS.

* **Alarm State:** The CloudWatch alarm was configured to an `OK` state, ready to be triggered if the threshold was exceeded.

* **Cost Validation:** After a few hours of activity, the `EstimatedCharges` metric was checked to confirm that it was being updated and was visible in CloudWatch.

***

## Key Learnings & Challenges

The biggest lesson from this project was the regional constraint of the billing metrics. An attempt was made to create the alarm in another region, which resulted in "Insufficient Data". The key learning was to always verify the regional availability of a service and its specific metrics. This project also highlighted the power of simple, event-driven architectures for basic monitoring tasks.

***

## Architecture Enhancements & Cost Optimisation for Production Environments

This alarm is a great starting point, but in a production environment, there would be room to expand upon it for better management and control.

* **Infrastructure as Code (IaC):** The setup would be automated using **AWS CloudFormation** or **Terraform**. This would make the solution repeatable and easily deployable across multiple accounts, ensuring consistency.

* **Granular Budgets:** Instead of a single alarm, **AWS Budgets** would be used to create more specific alarms for different teams or projects. This would allow for a more granular approach to cost management.

* **Automated Remediation:** For a truly advanced solution, the CloudWatch alarm could trigger a **Lambda function** to take automated actions, such as shutting down a non-essential EC2 instance if costs unexpectedly spike. This moves from simple alerting to automated cost control.
