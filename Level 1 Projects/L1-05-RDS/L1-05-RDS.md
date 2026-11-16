# Creating a Relational Database with Amazon RDS

**Lab ID:** L1-05-RDS


Creation of a basic relational database using Amazon RDS, exploring the benefits of a managed database service over a self-hosted database on an EC2 instance.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-02-S3 Static Hosting](../L1-02-S3 Static Hosting/L1-02-S3 Static Hosting.md) · Next: [L1-09-Auto Scaling Group](../L1-09-Auto Scaling Group/L1-09-Auto Scaling Group.md)

-----

## Project Summary
This project walks through the process of provisioning and configuring a Relational Database Service (RDS) on AWS. The primary goal was to establish a managed database service and understand how it simplifies the operational overhead of running a database.

By leveraging RDS, the project demonstrates a highly available, scalable, and secure method for running a database without the need to manage the underlying server, OS, or patching. The execution of this project provided fundamental, hands-on experience with database provisioning, security group configuration, and management within a secure, private network.

**MMO pillar:** [Database](../../Architecture%20Concepts/MMO/4.%20MMORPG%20Architecture%20Database.md) (player and character data on RDS). Placement: [Network](../../Architecture%20Concepts/MMO/6.%20MMORPG%20Architecture%20Network.md). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

## Architecture

![Amazon RDS in a private subnet](docs/l1-05-rds.png)

[Source](docs/l1-05-rds.drawio)

This project uses a simple, managed database architecture. An Amazon RDS instance is created within a Virtual Private Cloud (VPC). The database is placed in a private subnet for security, meaning it isn't directly accessible from the public internet. Access to the database is controlled by a security group, which acts as a virtual firewall, allowing connections only from a specific source, such as an EC2 instance or a specific IP address.

This setup ensures the database remains isolated and secure. A user would typically connect from an application server (like an EC2 instance) within the same VPC, which would then communicate with the database. For this project, a temporary security group rule was used to allow access from a specific IP for testing and verification.

## Cost Analysis
No costs were incurred during this project due to the use of AWS free tier for the database.

## Technologies and Services Used
AWS Services:

* **Amazon RDS:** The core service used for creating and managing the relational database instance.

* **Amazon VPC:** Provides the isolated network environment for the database.

* **Amazon EC2:** (Optional) Could be used to host an application server that connects to the database.

* **AWS CloudShell:** A browser-based shell used for post-creation verification.

* **Other Technologies:**

* **Database:** A relational database engine (e.g., MySQL, PostgreSQL, etc.).


## Prerequisites
An AWS account with appropriate permissions.

A basic understanding of relational databases.

## Infrastructure Provisioning & Configuration

The RDS instance was created primarily through the AWS Management Console to demonstrate the simplicity of the managed service.

1. Create the RDS Instance via the AWS Management Console:

2. Navigate to the RDS service in the AWS Management Console.

3. Choose a database creation method (Standard Create).

4. Select a database engine (e.g., MySQL).

5. Configure the Engine version, Templates (e.g., Free tier for this project), and a DB instance identifier (a unique name for your instance).

6. Set up Master credentials (username and password). It's crucial to store these securely.

7. Configure Connectivity: Choose a VPC, and ensure Publicly accessible is set to No.

8. Create a new security group and configure a rule to allow inbound traffic on the database's default port (e.g., 3306 for MySQL) from your specific IP address.

9. Leave other settings as default for this basic project.

10. Click Create database.

11. Wait for Instance Creation: The database instance will enter a Creating status. This process can take several minutes as AWS provisions the underlying infrastructure. Once complete, the status will change to Available.

## Post-Deployment Validation & Teardown

### Verify Connection

Once the instance is Available, note the Endpoint and Port from the database details page. This is the address you'll use to connect.

Open AWS CloudShell and use a command-line client to connect to the database. For a MySQL instance, you would use a command similar to this:

Bash

mysql -h <your-rds-endpoint> -P 3306 -u <your-master-username> -p
You'll be prompted for the password you set during creation. If the connection is successful, you'll be dropped into the MySQL command line, confirming the database is running and accessible.

After verifying connectivity, the database was deleted through the AWS Management Console to avoid incurring potential future charges. No final snapshot was created. The security group used for the database was a custom security group also used for other projects and was not deleted.


## Key Learnings & Challenges

The most significant lesson from this project was understanding the profound benefits of a managed service. Unlike an EC2 instance where you would be responsible for installing the database software (e.g., MySQL), patching the OS, managing backups, and configuring high availability, RDS abstracts away all of that complexity.

The key differences observed between RDS and a self-hosted database on EC2 were:

* **Operational Overhead:** With RDS, database management tasks like backups, patching, and scaling are automated. A self-hosted database requires manual intervention for all these tasks, increasing operational burden.

* **High Availability & Durability:** RDS offers built-in high-availability options like Multi-AZ deployments, which automatically create a standby replica in another Availability Zone. On EC2, you'd have to manually set up and manage this kind of redundancy.

* **Security:** While both require security groups, RDS simplifies security by not exposing the OS or underlying server. The managed service handles security patches and is a more secure, locked-down environment by default.

* **Cost:** RDS has a higher per-hour cost than a basic EC2 instance, but this cost reflects the value of the managed service, including automated backups, scaling, and high availability features. The total cost of ownership is often lower because it reduces the need for costly administration and maintenance hours.


## Architecture Enhancements & Cost Optimisation for Production Environments

If this project were moved to a production environment, several key enhancements would be necessary to ensure security, high availability, and cost-effectiveness.

* **Multi-AZ Deployment:** For high availability and disaster recovery, the RDS instance would be configured with a Multi-AZ (Availability Zone) deployment. This automatically creates a standby replica in a different AZ, ensuring that the database remains available in the event of an outage.

* **Read Replicas:** To handle high read traffic and reduce the load on the primary database, read replicas would be created. This would distribute read requests across multiple instances, improving performance for read-heavy applications.

* **Enhanced Monitoring:** Amazon CloudWatch would be configured with detailed alarms to monitor key database metrics such as CPU utilization, storage capacity, and database connections. This would enable proactive management and quick responses to potential performance issues.

* **Backup & Recovery:** Automated backups and Point-in-Time Recovery (PITR) would be enabled. This would provide continuous backups of the database, allowing for restoration to any specific second within a defined retention period.

* **Cost optimisation:** The instance type would be right-sized based on the expected workload to balance performance and cost. For stable, long-term workloads, Reserved Instances would be purchased to significantly reduce costs.
