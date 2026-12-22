# VYORA – Event-Driven Order Processing Architecture

## Overview

VYORA uses an event-driven architecture to process customer orders asynchronously using Amazon SQS and AWS Lambda.

After an order is created, the Node.js backend sends an order event to Amazon SQS. AWS Lambda processes the event and stores order-tracking information in DynamoDB. Amazon SNS sends email notifications to customers.

## Architecture Diagram

```mermaid id="c8r7v2"
flowchart TB
    CUSTOMER(["Customer"])
    BACKEND["Node.js Backend on EC2"]
    RDS[("Amazon RDS MySQL")]
    SQS[("Amazon SQS Queue")]
    LAMBDA["AWS Lambda"]
    DDB[("Amazon DynamoDB<br/>Order Tracking")]
    SNS["Amazon SNS Topic"]
    EMAIL(["Customer Email"])
    CW["Amazon CloudWatch"]

    CUSTOMER -->|"Place Order"| BACKEND
    BACKEND -->|"Save Order"| RDS
    BACKEND -->|"Send Order Event"| SQS
    SQS -->|"Event Source Mapping"| LAMBDA
    LAMBDA -->|"Store Tracking Data"| DDB
    LAMBDA -->|"Publish Notification"| SNS
    SNS -->|"Email Notification"| EMAIL

    SQS -.-> CW
    LAMBDA -.-> CW
```

## AWS Services Used

### 1. Amazon SQS

- Receives order events from the Node.js backend.
- Decouples order creation from background processing.
- Holds messages until they are successfully processed.

### 2. AWS Lambda

- Triggered by messages arriving in the SQS queue.
- Processes order events.
- Writes tracking information to DynamoDB.
- Publishes order notifications to SNS.

### 3. Amazon DynamoDB

- Stores order-tracking information.
- Provides a NoSQL database for tracking records.

### 4. Amazon SNS

- Distributes order notifications.
- Sends email notifications through an email subscription.

### 5. Amazon CloudWatch

- Provides Lambda execution logs.
- Helps monitor invocations, errors and execution duration.
- Provides visibility into background processing.

## Order Processing Flow

1. Customer places an order through the VYORA website.
2. Node.js backend validates the checkout request.
3. Order details are saved in Amazon RDS MySQL.
4. Backend sends an order event to Amazon SQS.
5. SQS Event Source Mapping invokes AWS Lambda.
6. Lambda reads and processes the order event.
7. Lambda stores order-tracking information in DynamoDB.
8. Lambda publishes a notification to SNS.
9. SNS sends an email notification to the subscribed customer.
10. CloudWatch records relevant execution logs and monitoring data.

## Why Event-Driven Processing?

- Backend does not need to wait for all background tasks to finish before responding.
- SQS separates order creation from notification processing.
- Lambda runs processing code when messages arrive.
- The architecture can handle background work independently of the web application.

## Implementation Status

**Implemented and verified:**

- SQS order-event queue.
- Lambda SQS event processing.
- Lambda to DynamoDB order tracking.
- Lambda to SNS notification publishing.
- SNS email notifications received successfully.
- CloudWatch logs and monitoring checked.

## Key Takeaway

Amazon SQS decouples order processing, Lambda handles background execution, DynamoDB stores tracking data, and SNS delivers email notifications. CloudWatch provides visibility into the processing workflow.
