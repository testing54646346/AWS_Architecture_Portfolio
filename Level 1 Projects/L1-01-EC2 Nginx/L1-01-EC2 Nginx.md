# EC2 Instance Configuration with Nginx Installation

**Lab ID:** L1-01-EC2 Nginx


Creation of an EC2 instance and installation of Nginx using the CLI to create a simple front-end interface.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-07-VPC Public+Private Subnets](../L1-07-VPC Public+Private Subnets/L1-07-VPC Public+Private Subnets.md) · Next: [L1-02-S3 Static Hosting](../L1-02-S3 Static Hosting/L1-02-S3 Static Hosting.md)

-----

## Project Summary

This project details the process of launching and configuring an EC2 instance to serve a basic web page using Nginx. It demonstrates the process of building a foundational, highly available web server solution to serve a basic web page for a potential application prototype. The focus was on leveraging core cloud computing concepts to rapidly provision and deploy a web server with minimal overhead, showcasing an ability to deliver a working solution from scratch. Its execution helped gain fundamental, hands-on experience with core cloud computing concepts, including server provisioning, command-line administration, network connectivity, and service management.

**MMO pillar:** [Processing](../../Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md) (game instance bootstrap; lab scale, not production NLB path). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

-----

## Architecture

![EC2 Nginx architecture](docs/l1-01-ec2-nginx.png)

Source: [docs/l1-01-ec2-nginx.drawio](docs/l1-01-ec2-nginx.drawio) — official AWS4 icons (Users → Internet Gateway → security group → EC2/Nginx).

This project uses a simple, foundational architecture. A single t3.micro EC2 instance is launched within an AWS Virtual Private Cloud (VPC). The EC2 instance is assigned a public IP address and is associated with a security group that acts as a firewall, allowing specific inbound traffic (ports 22 and 80). 

Using **EC2 Instance Connect**, the user connects to an EC2 instance via **SSH**, which uses **port 22**. Once connected, the user executes a series of commands to install and configure the **Nginx** web server. The user then starts the Nginx service, which listens for and accepts HTTP requests on **port 80**. The security group allows traffic on both ports: port 22 for secure management access and port 80 for public web traffic. This setup enables users on the internet to view the web page. The user can then validate the web server's functionality by making web requests from both the command line and a web browser.

-----

## Cost Analysis

No costs were incurred during this project since the t3.micro instance is part of the AWS free tier and the few requests made to the nginx page were well within its limits. 

-----

## Technologies and Services Used

* **AWS Services:**
    * **Amazon EC2:** Used to provision a virtual server in the cloud, selecting a **`t3.micro`** instance for its cost-effectiveness in a testing environment.

    * **Amazon VPC:** The foundational networking service where the instance resides.

    * **AWS Security Group:** A virtual firewall to control inbound and outbound traffic.

    * **AWS EC2 Instance Connect:** Used to securely connect to the EC2 instance.

* **Other Technologies:**
    * **Linux CLI:** For command-line administration.

    * **Nginx:** An open-source web server used to host the web page.

-----

## Infrastructure Provisioning & Configuration

During the instance launch, several key decisions were made to ensure a functional and cost-effective testing environment:

* **Instance Type:** A **`t3.micro`** instance was selected to minimize costs. This instance type offers a balance of compute, memory, and networking resources suitable for a lightweight web server in a non-production environment expecting little to no traffic.

* **Operating System:** **Amazon Linux 2** was chosen as the base image. This determined that **`sudo yum`** commands were used for package management(nginx installation), as opposed to `sudo apt` which is common on Debian-based systems like Ubuntu.

* **Networking:** The instance was temporarily launched into a **public subnet** to ensure it was directly accessible from the internet. A **security group** was configured to act as a firewall, allowing inbound traffic on **port 22** for Session Manager connectivity and **port 80** to allow internet traffic to reach the Nginx web server.

-----

## Implementation & Deployment

1.  **Launch the EC2 Instance:** Using the AWS Console, launch a new EC2 instance in a public subnet, selecting a suitable AMI (like Amazon Linux 2 or CentOS) and associating it with your key pair and security group.

2.  **Connect to the Instance:** From the AWS console, navigate to the EC2 Instances page, select your instance, and click the **Connect** button. Choose the **Session Manager** tab to launch a secure, browser-based terminal.

3.  **Install Nginx:** From the command line, run the following commands to install and start the Nginx service.

    ```bash
    # Install Nginx
    sudo yum install -y nginx

    # Start Nginx
    sudo systemctl start nginx

    # Check the service status
    sudo systemctl status nginx
    ```

4.  **Enable the Service:** The `systemctl status` command will show that Nginx is running but not yet enabled. The output will contain a line like:

    `Active: active (running) since ...`
    `...`
    `enabled: no`

    Run the following command to enable Nginx to start automatically on boot.

    ```bash
    sudo systemctl enable nginx
    ```

5.  (Optional) **Recheck the Service Status:** The `systemctl status` command will show that Nginx is running and now enabled. The output will contain a line like:

    `Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; vendor preset: disabled)`

    
6.  **Validate the Installation:** With Nginx running, you can confirm it's serving a web page by using `curl` to make a request to the public IP address generated when the instance was created.

    ```bash
    curl http://{IP_Address}
    ```

## Post-Deployment Validation & Teardown

After the installation, a series of commands were used to verify that the instance was online and the web server was accessible from the public internet without leaving the CLI.

* **Ping Check:** The `ping` command was used to check for network connectivity to the instance's public IP address. Packets were denied resulting in 100 percent failure due to firewall configuration. This is expected behaviour since the firewall wasn't modified to allow these requests. This was bypassed by the **Curl Check** (below).

* **Curl Check:** The `curl` command was used with the instance's public IP address (e.g., `curl http://[your-instance-ip]`) to confirm the web page was accessible from a remote location. The response showed the default HTML welcome generated by nginx. 

* **Browser Check:** To double-check, the public IP address was also entered into a web browser, confirming that the Nginx welcome page was being served publicly.

* **Service Teardown:** To demonstrate service control, the Nginx web page was taken down with the command `sudo systemctl stop nginx`. A subsequent `curl` to the IP address confirmed that the page was no longer being served.

* **Instance Termination:** Finally, the EC2 instance was terminated from the AWS Management Console to ensure no further costs were incurred.

-----

## Key Learnings & Challenges

Identified and resolved a **security group** misconfiguration, which was preventing public access to the web server. Successfully implemented an inbound security rule for `port 80`, demonstrating an understanding of network security best practices and ensuring a publicly accessible endpoint was achieved within minutes of troubleshooting.

A key takeaway was how the choice of Operating System impacted the commands used. On the **Amazon Linux** AMI, which is based on Fedora, the `yum` package manager was used for installation (`sudo yum install nginx`). If a different OS like Ubuntu had been chosen, the command would have been `sudo apt-get install nginx`.

To validate the web server's functionality without a browser, recently learned networking commands were applied. **`ping`** was used to try confirm network connectivity to the EC2 instance. **`curl`** was used to get front-end information and the HTML source code directly from the command line. The **`curl`** was key in confirming the nginx page was available without accessing it through the browser.

A final key learning point was the distinction between the `systemctl start` and `systemctl enable` commands. The `start` command initiated the Nginx service for the current session, while the `enable` command ensured the service would automatically persist and restart after a system reboot.

-----

## Architecture Enhancements & Cost Optimisation for Production Environments

If this project were to be moved to a production environment, several key considerations and enhancements would be necessary to ensure security, scalability, and cost-effectiveness.

* **Public/private subnets:** A **Network Load Balancer (NLB)** would sit in a **public subnet** and forward traffic to workloads in a **private subnet** (no public IP on game or app servers). See [L1-07-VPC Public+Private Subnets](../L1-07-VPC Public+Private Subnets/L1-07-VPC Public+Private Subnets.md). Use an **Application Load Balancer (ALB)** for HTTP/HTTPS only; the portfolio [MMO use case](../../Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md) uses **NLB** for UDP game ingress. 

* **Autoscaling:** To handle variable traffic loads, an **Auto Scaling Group** would also be implemented. This would automatically launch or terminate instances as traffic demands change, ensuring high availability and optimal performance. Traffic size and processing needs would also determine instance family (compute-focused, balanced, etc), type (reserved, spot, on-demand) and burstable credit usage (if applicable).

* **Rightsizing:** The `t3.micro` instance type is great for testing but would be rightsized to a more powerful, production-ready instance type based on the expected traffic and compute needs.

* **Static Site Hosting:** For a simple, static website, a more cost-effective and low-maintenance solution would be to use an **Amazon S3 bucket** to host the website directly. This removes the need for an EC2 instance as well as its associated management overhead and installation.

* **Containerization:** For a more complex, dynamic application, the project could be containerized using **Docker** and deployed on a service like **Amazon ECS** or **EKS**. This would provide greater portability, scalability, and simplified management of application dependencies.

* **Cost Considerations:** Costs will increase with both instance size and number. Two factors (architecture and traffic) would need to be analysed to ensure cost reduction. If EC2 instances were needed, the autoscaling feature for on-demand instances would ensure that the account only pays for what it needs. A hybrid model using a combination of on-demand, reserved and spot instances could also be considered for the discounts applied to reserved instances and lower costs of spot instances. This would depend on traffic volumes and stability. 


[Explore other projects in this repository](https://github.com/testing54646346/AWS_Architecture_Portfolio/tree/main) to see how these foundational skills were applied to building scalable, serverless, and resilient cloud solutions. 
