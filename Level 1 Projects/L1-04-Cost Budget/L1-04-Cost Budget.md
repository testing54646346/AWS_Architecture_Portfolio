# Creating a Cost Budget Alert in AWS

**Lab ID:** L1-04-Cost Budget


Creation of a monthly cost budget with SNS email alerts when spending approaches a defined threshold.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-03-CloudWatch+SNS Billing](../L1-03-CloudWatch+SNS Billing/L1-03-CloudWatch+SNS Billing.md) · Next: [L1-06-DynamoDB](../L1-06-DynamoDB/L1-06-DynamoDB.md)

-----

## Project Summary

This project documents creating a custom **cost budget** in AWS. Unlike a simple CloudWatch alarm on estimated charges, a budget supports proactive alerts when spending approaches or exceeds a monthly limit. That pattern supports **pilot cost ceilings** and portfolio FinOps guardrails.

**MMO pillar:** [Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md#5-stakeholder-fit-objections-and-pilot-risks) (CEO affordability) and [Security](../../Architecture%20Concepts/MMO/5.%20MMORPG%20Architecture%20Security.md) (FinOps controls).

-----

## Architecture

This project uses a simple, event-driven financial guardrail:

1. A **cost budget** is created in **AWS Budgets** with a monthly spending limit.
2. A **budget alert** fires when actual (or forecasted) costs hit a percentage of that limit (for example 80%).
3. The alert publishes to an **Amazon SNS** topic configured for email delivery.
4. The subscriber confirms the SNS subscription and receives notifications when the threshold is crossed.

This workflow complements [L1-03-CloudWatch+SNS Billing](../L1-03-CloudWatch+SNS Billing/L1-03-CloudWatch+SNS Billing.md) (metric-based estimated charges) with account-level budget enforcement.

-----

## Cost Analysis

**AWS Budgets** offers a limited free allowance of budget alerts per month; SNS email notifications for a single portfolio account typically stay within the **SNS free tier** for low alert volume. No EC2 or compute resources are required for the budget itself.

-----

## Technologies and Services Used

* **AWS Services:**
    * **AWS Budgets:** Sets the monthly threshold and alert rules.
    * **Amazon SNS:** Delivers email when a budget threshold is breached.
    * **AWS Cost Explorer:** Optional analysis of spend patterns when choosing a realistic budget amount.

-----

## Implementation & Deployment

The budget was created manually in the AWS Management Console for hands-on familiarity with the console workflow.

### Prerequisites

* An active AWS account.
* Permissions for **AWS Budgets**, **SNS**, and **IAM** (for SNS topic creation where required).

### Deployment Steps (AWS Console)

1. Open **AWS Budgets** in the AWS Management Console.
2. Choose **Create budget**.
3. Select **Cost budget**, **Monthly** period, and **Recurring budget**.
4. Name the budget (for example `My-Portfolio-Budget`) and set an amount (for example `$10` for lab scope).
5. Under **Alerts**, add a threshold (for example **80%** of budgeted amount), **Actual** alert type.
6. For **SNS topic**, create a new topic and add your email; **confirm the subscription** from the email AWS sends.
7. Review and **Create budget**.

-----

## Key Learnings & Challenges

AWS Budgets is more flexible than a single CloudWatch billing alarm: thresholds can reflect **actual** or **forecasted** spend and can be scoped further with tags in larger accounts.

## Architecture Enhancements & Cost Optimisation for Production Environments

For a more enterprise-style setup:

* **Infrastructure as Code:** Define budget and SNS with Terraform or CloudFormation for repeatability across accounts.
* **Granular budgets:** Tag-based budgets per project or environment.
* **Automated response:** Invoke **Lambda** on budget breach (for example notify Slack or stop non-critical instances), paired with governance policy.
