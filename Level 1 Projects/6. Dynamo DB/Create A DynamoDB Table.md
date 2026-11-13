# L1-06-DynamoDB

Creation of a basic NoSQL database using Amazon DynamoDB, exploring the benefits of a fully managed, serverless database service and demonstrating the creation of items.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-04-Cost Budget](../4.%20Cost%20Budget%20Alert%20Creation/4.%20Creating%20a%20Cost%20Budget%20Alert%20in%20AWS.md) · Next: [L1-10-Lambda](../10.%20Create%20Lambda%20Function/10.%20Create%20Lambda%20Function.md)

-----

## Project Summary

This project details the process of creating a simple NoSQL table using **Amazon DynamoDB**. The primary goal was to understand the core concepts of a managed, serverless NoSQL database and how it differed from a traditional relational database (see [L1-05-RDS](../5.%20Creating%20a%20Relational%20Database%20in%20RDS/5.%20Creating%20a%20Relational%20Database%20with%20Amazon%20RDS.md)).

By leveraging DynamoDB, the project demonstrated a highly scalable and performant method for storing non-relational data without the need to manage any servers, provision throughput, or perform patching. It was a key part of building modern, serverless applications.

**MMO pillar:** [Database](../../Architecture%20Concepts/MMO/4.%20MMORPG%20Architecture%20Database.md) (Phase 3 sessions and high-volume key-value patterns, not Phase 1 cutover). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

-----

## Architecture

This project used a simple, serverless architecture. A single DynamoDB table was created within an AWS account. The table's schema was defined by a **primary key** that uniquely identified each item. In this case, a partition key was used. The table operated in a fully managed, pay-per-request mode, automatically handling all the underlying infrastructure, replication, and scaling needed to serve data.

For this project, two items of contact information were manually added to the table to demonstrate the data model. Access to the table was controlled by AWS Identity and Access Management (IAM) policies, ensuring only authorized users could perform actions like `PutItem` or `GetItem`.

-----

## Technologies and Services Used

  * **AWS Services:**

      * **Amazon DynamoDB:** The fully managed NoSQL database service.
      * **AWS CloudShell:** A browser-based shell for using the AWS CLI.

  * **Other Technologies:**

      * **NoSQL:** A conceptual understanding of non-relational databases.

-----

## Implementation & Deployment

This section provided a step-by-step guide for creating and populating the DynamoDB table.

### Prerequisites

  * An AWS account with appropriate permissions.
  * A basic understanding of NoSQL concepts and primary keys.

### Deployment Steps

The DynamoDB table and its items were created using both the AWS Management Console and the AWS CLI.

1.  **DynamoDB Table Creation via the AWS Management Console:**

      * Navigation to the DynamoDB service in the AWS Management Console was performed.
      * **Create table** was clicked.
      * The table was given a unique name, e.g., `Contacts`.
      * The **Partition key** was defined as `ID` with a type of **Number**. This served as the unique identifier for each item.
      * Default settings for **Table settings** and **Read/write capacity settings** (especially **On-demand** which is serverless and pay-per-request) were kept.
      * **Create table** was clicked.

2.  **Item Addition via the AWS Management Console:**

      * Once the table was active, navigation to the **Explore items** tab occurred.
      * **Create item** was clicked.
      * An item with the following attributes was added:
          * `ID` (Number): `1`
          * `FirstName` (String): `John`
          * `LastName` (String): `Doe`
          * `Email` (String): `john.doe@example.com`
          * `PhoneNumber` (String): `555-1234`
      * **Create item** was clicked.
      * The process was repeated to add a second item with a different `ID` and contact information.

3.  **Item Verification via the AWS CloudShell CLI:**

      * **AWS CloudShell** was opened.
      * The `aws dynamodb get-item` command was used to verify that the first item was successfully created.

    <!-- end list -->

    ```bash
    aws dynamodb get-item --table-name Contacts --key '{"ID": {"N": "1"}}'
    ```

      * The command returned a JSON object representing the item, confirming its existence in the table.

## Post-Deployment Validation & Teardown

After item verification, the table was deleted to clean up resources and avoid charges.

  * The **DynamoDB table** was deleted via the AWS Management Console.
      * Navigation to the DynamoDB dashboard, selection of the `Contacts` table, and choosing **Delete** were performed.
      * Confirmation of the deletion was requested by typing the table name.

-----

## Key Learnings & Challenges

The most significant lesson from this project was understanding the trade-offs of a serverless, NoSQL database. Unlike a traditional relational database (like RDS), DynamoDB required careful **schema design and data modeling** from the start, as it lacked the flexibility of SQL joins.

The key differences observed between DynamoDB and RDS were:

  * **Scalability:** DynamoDB provided virtually unlimited scaling and could handle millions of requests per second with consistent, single-digit millisecond latency. This level of performance and scalability is difficult and expensive to achieve with a self-hosted or even a managed relational database.
  * **Operational Overhead:** As a fully managed, serverless service, DynamoDB required no patching, provisioning, or server management. This was a significant advantage over even a managed service like RDS, which still required some level of operational management.
  * **Cost Model:** DynamoDB's pay-per-request model meant that payment was only for what was used, making it incredibly cost-effective for spiky or unpredictable workloads. RDS often had a continuous hourly cost regardless of usage.

## Architecture Enhancements & Cost Optimisation for Production Environments

If this project were moved to a production environment, several key enhancements would have been made to ensure security, availability, and cost-effectiveness.

* **CloudWatch alarms:** To ensure the application performed optimally, **CloudWatch alarms** would have been set up to monitor critical database metrics. Alarms would have been configured to trigger notifications if the table's `ConsumedWriteCapacityUnits` or `ConsumedReadCapacityUnits` exceeded a defined threshold, helping to proactively identify and address performance bottlenecks.

* **Point-in-Time Recovery (PITR) and backups:** For mission-critical data, **Point-in-Time Recovery (PITR)** would have been enabled. This provides continuous backups of table data, allowing for restoration to any second within the last 35 days. This is a critical feature for protecting against accidental deletions or application errors.

* **TTL policy and lifecycle management:** To manage costs and data retention, a **Time to Live (TTL) policy** would have been implemented on the table. This would have automatically deleted items after a specified period (e.g., 90 days). To create a comprehensive data archive strategy, a **Lambda function** could have been triggered to move the data into an **S3 bucket** with **lifecycle policies enabled** to transition older data to **S3 Glacier**, a low-cost archival storage solution.
