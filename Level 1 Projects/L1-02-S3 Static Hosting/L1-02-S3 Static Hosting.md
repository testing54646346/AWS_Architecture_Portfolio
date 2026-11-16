# Static Website Hosting with Amazon S3

**Lab ID:** L1-02-S3 Static Hosting


Creation of a static website using Amazon S3.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-01-EC2 Nginx](../L1-01-EC2 Nginx/L1-01-EC2 Nginx.md) · Next: [L1-05-RDS](../L1-05-RDS/L1-05-RDS.md)

-----

## Project Summary

This project showcases the most basic and cost-effective method for hosting a static website using **Amazon S3**. The primary goal was to gain foundational experience with a core AWS storage service and understand how to securely make content publicly accessible. It serves as a proof of concept for serverless static content delivery, providing a building block for more complex web architectures.

**MMO pillar:** [Storage](../../Architecture%20Concepts/MMO/3.%20MMORPG%20Architecture%20Storage.md) (S3 asset tier; the pilot uses private buckets and endpoints, not public static hosting). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

-----

## Architecture

![S3 static website hosting](docs/l1-02-s3-static-hosting.png)

[Source](docs/l1-02-s3-static-hosting.drawio)

The simple architecture involves a user's web browser making a request to the **S3 bucket's** public endpoint. With **Static Website Hosting** enabled, S3 delivers the `index.html` file and any other associated static assets (like CSS or images) directly to the browser. A **public bucket policy** ensures these objects are readable by anyone on the internet, but strict permissions prevent unauthorized modifications.

-----

## Technologies and Services Used

  * **AWS Services:**
      * **Amazon S3:** Used for storing and serving the static website files.
  * **Other Technologies:**
      * HTML, CSS, JavaScript (for the front end)
      * Git and GitHub

-----

## Implementation & Deployment

This project was built manually using the AWS Management Console. Here are the steps to replicate the setup.

### Prerequisites

  * An active AWS Account.
  * A basic HTML file named `index.html`.

**`index.html` File Contents:**

                html
<html xmlns="http://www.w3.org/1999/xhtml" >
<head>
    <title>My Website Home Page</title>
</head>
<body>
    <h1>Welcome to my website</h1>
    <p>Now hosted on Amazon S3!</p>
</body>
</html>

### Deployment Steps

1.  **Create an S3 Bucket:** In the AWS Console, navigate to the S3 service. Create a new bucket, ensuring the name is globally unique. Select your desired region.
2.  **Upload Files:** Upload your `index.html` file and any other static assets to the new bucket.
3.  **Enable Static Website Hosting:** Go to the bucket's **Properties** tab. Under "Static website hosting," enable the feature and set `index.html` as the index document.
4.  **Configure Public Permissions:** Navigate to the **Permissions** tab. First, disable "Block all public access." Next, add a **Bucket Policy** to grant public `s3:GetObject` access to all objects within the bucket.
5.  **Access the Site:** The public endpoint URL for your static website can be found in the "Static website hosting" section of the **Properties** tab.

-----

## Key Learnings & Challenges

The main challenge was correctly configuring the bucket policy to grant public read access without exposing the bucket to unwanted modifications. This experience reinforced the importance of the **Principle of Least Privilege**, teaching me to grant only the necessary permissions.

## Architecture Enhancements & Cost Optimisation for Production Environments

For future iterations, I would make the following improvements to create a more robust and professional solution:

  * **Reduce Latency:** I'd integrate **Amazon CloudFront**, a Content Delivery Network (CDN), to cache the website's content at global edge locations, significantly reducing latency for users worldwide.
  * **Add Dynamic Functionality:** For features like a contact form, I would implement a **serverless backend**. This would involve using **Amazon API Gateway** as a public endpoint, **AWS Lambda** to process the form data, and **Amazon DynamoDB** to store the submissions. This approach avoids the need for a traditional web server and scales automatically.
