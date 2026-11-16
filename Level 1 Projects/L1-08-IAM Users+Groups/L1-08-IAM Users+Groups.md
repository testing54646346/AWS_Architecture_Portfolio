# IAM User and Group Configuration

**Lab ID:** L1-08-IAM Users+Groups


Creation of an IAM user and user group with administrative permissions, and implementation of Multi-Factor Authentication (MFA) to explore foundational identity and access management concepts.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: — · Next: [L1-07-VPC Public+Private Subnets](../L1-07-VPC Public+Private Subnets/L1-07-VPC Public+Private Subnets.md)

***

## Project Summary

This project demonstrates the process of creating a secure IAM user and group within AWS. The core objective was to apply the **principle of least privilege** by creating a dedicated administrative group and user, as opposed to using the root account. The project highlights key security best practices, including the use of **Multi-Factor Authentication (MFA)** for console access and the generation of a separate access key for programmatic use. Its execution helped gain hands-on experience with user management, permission policies, and securing credentials.

**MMO pillar:** [Security](../../Architecture%20Concepts/MMO/5.%20MMORPG%20Architecture%20Security.md) (access baseline before IAM Identity Center and roles in the full design). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

***

## Architecture

![IAM users and groups](docs/l1-08-iam-users-groups.png)

[Source](docs/l1-08-iam-users-groups.drawio)

This project uses a simple, role-based access control architecture. A new **IAM User Group** is created, and the **AdministratorAccess** policy is attached to it. A new **IAM User** is then created and added to this group. This ensures that the user inherits all administrative permissions from the group, which is a more scalable approach than assigning permissions directly to a user. MFA is configured for the user's console access using a passkey/security key, and a separate access key is generated for programmatic access via the AWS CLI or APIs.

***

## Cost Analysis

No costs were incurred during this project, as **AWS IAM is a free service**. Charges are only incurred for the AWS services the IAM user is granted permissions to use.

***

## Technologies and Services Used

* **AWS Services:**
    * **AWS Identity and Access Management (IAM):** The core service for managing users, groups, and permissions.
* **Other Technologies:**
    * **Passkey/Security Key:** A FIDO2-compliant device used for MFA.
    * **AWS CLI/APIs:** Used for programmatic access to AWS services.

***

## Infrastructure Provisioning & Configuration

The IAM user, group, and their associated permissions were configured using the AWS Management Console to demonstrate the simplicity of the managed service.

* **User Group Creation:** An IAM group was created with a descriptive name, and the `AdministratorAccess` AWS managed policy was attached.
* **User Creation and Association:** A new IAM user was created and immediately added to the newly created group. This ensures the user inherits all permissions from the group.
* **MFA and Credential Security:** A passkey/security key was registered as the MFA device for the user's console access. A separate access key was also generated for programmatic access, which was immediately removed after a screenshot was taken to avoid a security risk.

***

## Implementation & Deployment

The IAM user, group, and their associated permissions were configured using the AWS Management Console.

1.  **Create an IAM Group:** An IAM group was created with a descriptive name, and the `AdministratorAccess` AWS managed policy was attached.
2.  **Create a New User:** A new IAM user was created.
3.  **Add User to Group:** The newly created user was added to the IAM group, granting them administrative permissions.
4.  **Configure MFA:** The user's MFA was configured with a passkey/security key.
5.  **Create and Manage Access Key:** A new access key was generated for the user's programmatic access. This key was downloaded but was **removed from the account before any screenshots were saved** to prevent it from being exposed.

***

## Post-Deployment Validation & Teardown

After configuration, the user's permissions and access methods were validated.

* **Console Access:** The user successfully logged into the AWS Management Console using their username, password, and MFA passkey.
* **CLI Access:** The access key was used to configure the AWS CLI, and a simple command (e.g., `aws s3 ls`) was run to confirm successful programmatic access.
* **Security Teardown:** The access key was deleted to avoid credential exposure. The IAM user and group were deleted to ensure the environment was clean.

***

## Key Learnings & Challenges

The most significant learning from this project was understanding the **principle of least privilege**. While `AdministratorAccess` was granted for this project, the practice of using groups to manage permissions is a scalable and secure approach. This project also underscored the importance of securing credentials, as an exposed access key could lead to unauthorized access to the entire account.

This project also highlighted the value of using a passkey as a strong, phishing-resistant form of MFA, which offers a more secure alternative to traditional authenticator apps or SMS. It also reinforced the need to generate separate credentials for different access methods (console vs. programmatic) to enhance security.

***

## Architecture Enhancements & Cost Optimisation for Production Environments

If this project were to be moved to a production environment, several key enhancements would be necessary to ensure security and manageability.

* **Fine-Grained Permissions:** Instead of granting `AdministratorAccess` to all users, custom policies would be created to grant only the necessary permissions for a user's specific job role (e.g., `S3ReadOnlyAccess` for a data analyst). Users would be placed in groups corresponding to their roles.
* **Role-Based Access Control:** Instead of long-term IAM user credentials, **IAM roles** would be used for temporary, just-in-time access. This is especially useful for applications and services that need to assume a role to perform specific actions without having permanent access keys.
* **Secure Credential Management:** Access keys would be managed securely using a secret management service like **AWS Secrets Manager**, and a key rotation policy would be implemented.
* **Device-Based MFA:** For high-privilege users, a physical security key would be used to enforce MFA. This type of device is more resistant to phishing and man-in-the-middle attacks than software-based authenticators.