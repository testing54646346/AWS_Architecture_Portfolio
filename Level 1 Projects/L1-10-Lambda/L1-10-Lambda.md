# Creating Serverless Functions with Lambda

**Lab ID:** L1-10-Lambda


This project demonstrates the fundamentals of serverless computing by creating an AWS Lambda function that multiplies two numbers together. This serves as a microservice, highlighting the power of pay-per-use, event-driven architecture.

**Trail:** [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md) · Previous: [L1-06-DynamoDB](../L1-06-DynamoDB/L1-06-DynamoDB.md) · Next: [L2-01-ASG Datadog+Nginx](../../Level%202%20Projects/L2-01-ASG Datadog+Nginx/L2-01-ASG Datadog+Nginx.md)

-----

## Project Summary

This project showcases the implementation of a basic serverless function using AWS Lambda. The primary goal was to create a simple, stateless service that accepts two numbers as input, performs a multiplication operation, and returns the result. The project was designed to be easily testable with dynamic variables using the AWS Console's test events. The key achievement was to build a core piece of business logic without provisioning or managing any server infrastructure.

**MMO pillar:** [Processing](../../Architecture%20Concepts/MMO/2.%20MMORPG%20Architecture%20Processing.md) (event APIs for purchases, quests, and integrations; API Gateway wiring is narrative until a later lab). Context: [MMO Overview](../../Architecture%20Concepts/MMO/1.%20MMORPG%20Architecture%20Overview.md).

-----

## Architecture

![Lambda test event](docs/l1-10-lambda.png)

[Source](docs/l1-10-lambda.drawio)

The architecture is centered around the core principles of serverless computing. A **Lambda function** acts as a self-contained unit of code that is triggered by an external event. In this case, the event is a JSON payload containing the numbers to be multiplied. The function processes the event, executes the Python code, and returns a JSON response to the caller. All function invocations and outputs are automatically logged to **Amazon CloudWatch** for monitoring and debugging.

This design is highly scalable and cost-effective, as the function only runs and bills for the milliseconds it is actively performing the calculation.

-----

## Technologies and Services Used

  * **AWS Services:**

      * **AWS Lambda:** The core serverless compute service.

      * **Amazon CloudWatch:** Used for viewing logs and monitoring function executions.
  * **Other Technologies:**

      * **Python:** The programming language used for the function's logic.

-----

## Function & Event Configuration

The Lambda function was created in the AWS Console using the Python 3.9 runtime. The function is designed to handle a standard Lambda `event` and `context` object, pulling the necessary data from the `event` payload.

### Python Function Code

```
python
import json

def lambda_handler(event, context):
    try:
        num1 = event['num1']
        num2 = event['num2']
        
        result = num1 * num2
        
        print(f"The result is: {result}") 
        
        return {
            'statusCode': 200,
            'body': json.dumps({'result': result})
        }
    except KeyError:
        return {
            'statusCode': 400,
            'body': json.dumps({'error': 'Missing numbers in input event'})
        }
```

### JSON Test Event

To test the function with dynamic inputs, a test event was configured. The event is a simple JSON object with two keys, `num1` and `num2`, corresponding to the values expected by the function's code.

```
json
{
  "num1": 5,
  "num2": 4
}
```

By changing the values in this JSON object before each test run, different multiplication results can be generated without any code modification.

-----

## Implementation & Deployment

1.  **Create the Lambda Function:** In the AWS Lambda console, a new function was created with a Python 3.9 runtime.

2.  **Paste the Code:** The Python code was copied directly into the console's code editor.

3.  **Create a Test Event:** A new test event was configured using the JSON payload to define the input parameters.

4.  **Run the Test:** The `Test` button was clicked to invoke the function.

-----

## Post-Deployment Validation & Teardown

After running the test, the results were verified in two locations:

  * **Test Console Output:** The console immediately displayed the returned JSON response, confirming the `statusCode` was `200` and the `body` contained the correct result (`{"result": 20}`).

  * **CloudWatch Logs:** A separate tab showed the CloudWatch log stream, containing the message from the `print` statement, confirming the result and providing a record of the invocation.

Upon completion, the Lambda function was deleted to prevent any potential ongoing costs.

-----

## Key Learnings & Challenges

The primary lesson was a deeper understanding of the **serverless paradigm**. The project reinforced that with Lambda, the focus shifts from server management to function logic. A key challenge was correctly handling the **JSON input and output**. It was essential to understand the difference between a `print` statement (for logging) and a `return` statement (for the final response) and to use the `json` library to correctly format data for both input and output.

-----

## Architecture Enhancements & Cost Optimisation for Production Environments

For a production environment, this function would be enhanced to handle real-world use cases and security.

  * **API Gateway Integration:** The function would be integrated with **Amazon API Gateway** to expose it as a public REST API endpoint, allowing any application to call it with an HTTP request.

  * **Robust Error Handling:** The `try/except` block would be expanded to handle various bad inputs, such as missing keys or non-numeric values, ensuring the API provides a clear error message.

  * **Infrastructure as Code (IaC):** Instead of manual deployment in the console, the function would be defined using a service like **AWS Serverless Application Model (SAM)** or **AWS CDK**. This allows for automated, repeatable deployments and easy version control.

  * **Concurrency & Performance:** For high-traffic applications, **provisioned concurrency** could be enabled to reduce cold start latency, ensuring a fast response time for every request.

-----