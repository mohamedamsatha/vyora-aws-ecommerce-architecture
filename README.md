# VYORA – AWS Cloud-Based E-Commerce Application

A scalable AWS-based e-commerce application built using cloud infrastructure, caching, load balancing, Auto Scaling and event-driven processing.

## Project Overview

VYORA is an AWS-based e-commerce application designed to demonstrate how multiple AWS services can work together to build a scalable and reliable cloud application.

The project includes private frontend hosting, backend traffic distribution, relational database storage, Redis caching, asynchronous order processing, serverless integration, email notifications and monitoring.

## AWS Architecture Diagram

```mermaid
flowchart TB
    USER(["Customer / Browser"])

    subgraph FRONTEND["Frontend & CDN Layer"]
        CF["Amazon CloudFront"]
        S3[("Private Amazon S3 Bucket<br/>OAC")]
    end

    subgraph APP["Application Layer"]
        ALB["Application Load Balancer"]
        TG["Target Group"]
        EC2["EC2 - Nginx + Node.js"]
        ASG["EC2 Auto Scaling Group"]
    end

    subgraph DATA["Data & Caching Layer"]
        REDIS[("Amazon ElastiCache Redis")]
        RDS[("Amazon RDS MySQL")]
    end

    subgraph EVENTS["Event-Driven Processing"]
        SQS["Amazon SQS"]
        LAMBDA["AWS Lambda"]
        DDB[("Amazon DynamoDB")]
        SNS["Amazon SNS"]
        EMAIL(["Customer Email"])
    end

    CW["Amazon CloudWatch"]

    USER --> CF
    CF -->|"Default Behavior"| S3
    CF -->|"/api/* Behavior"| ALB

    ALB --> TG
    TG --> EC2
    ASG -.->|"Manages EC2 capacity"| EC2

    EC2 <--> REDIS
    EC2 <--> RDS

    EC2 --> SQS
    SQS --> LAMBDA
    LAMBDA --> DDB
    LAMBDA --> SNS
    SNS --> EMAIL

    EC2 -.-> CW
    ALB -.-> CW
    ASG -.-> CW
    RDS -.-> CW
    REDIS -.-> CW
    SQS -.-> CW
    LAMBDA -.-> CW
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Private frontend hosting |
| Amazon CloudFront | CDN and API routing |
| Origin Access Control | Secure CloudFront access to S3 |
| Application Load Balancer | Backend traffic distribution |
| Amazon EC2 | Node.js backend hosting |
| EC2 Auto Scaling | Automatic compute capacity management |
| Amazon RDS MySQL | Relational database |
| Amazon ElastiCache Redis | Application caching |
| Amazon SQS | Asynchronous order messaging |
| AWS Lambda | Background order processing |
| Amazon DynamoDB | Order tracking |
| Amazon SNS | Email notifications |
| Amazon CloudWatch | Monitoring and logging |

## Architecture Documentation

Detailed documentation for each major component:

- [Frontend Architecture](architecture/frontend.md)
- [Backend Architecture](architecture/backend.md)
- [Order Processing Architecture](architecture/order-processing.md)
- [Security & Cost Optimization](architecture/security-cost-optimization.md)
- [Deployment Guide](deployment-guide.md)
- [Testing & Validation](testing-validation.md)

## Order Processing Workflow

1. Customer places an order through the VYORA frontend.
2. Node.js backend validates the checkout request.
3. Order information is stored in Amazon RDS MySQL.
4. Backend sends an order event to Amazon SQS.
5. AWS Lambda processes the SQS event.
6. Lambda stores order-tracking information in DynamoDB.
7. Lambda publishes an order notification to SNS.
8. SNS sends an email notification.
9. CloudWatch provides execution logs and monitoring information.

## Project Screenshots & Evidence

The following screenshots document the AWS configurations and successful integration tests performed during the project.

### 1. CloudFront

**Default Behavior**

![CloudFront Default Behavior](screenshots/cloudfront/cloudfront-default-behavior.png)

**API Behavior – /api/**

![CloudFront API Behavior](screenshots/cloudfront/cloudfront-api-behavior.png)

**Origin Access Control (OAC)**

![CloudFront OAC](screenshots/cloudfront/cloudfront-oac.png)

### 2. Application Load Balancer




**Target Group – Healthy Targets**

![Target Group Healthy Targets](screenshots/alb/target-group-healthy-targets.png)

### 3. EC2 Auto Scaling

**Auto Scaling Group Configuration**

![EC2 Auto Scaling](screenshots/autoscaling/autoscaling-group.png)

### 4. Amazon RDS MySQL

**Database Configuration**

![RDS Database](screenshots/rds/rds-database-overview.png)

### 5. Amazon ElastiCache Redis

**Redis Configuration and Connectivity Evidence**

![Redis](screenshots/redis/redis-connectivity.png)

### 6. Amazon SQS

**Order Event Queue**

![SQS Queue](screenshots/sqs/sqs-queue-details.png)

### 7. AWS Lambda

**Successful Order Processing Execution**

![Lambda Execution](screenshots/lambda/lambda-execution-logs.png)

### 8. Amazon DynamoDB

**Order Tracking Records**

![DynamoDB Order Tracking](screenshots/dynamodb/order-tracking-records.png)

### 9. Amazon SNS

**SNS Topic and Email Subscription**

![SNS Topic](screenshots/sns/sns-topic-subscription.png)

**Successfully Received Order Notification Email**

![SNS Email Notification](screenshots/sns/order-notification-received.png)

## Implementation Status

### Implemented and Verified

- Private S3 frontend hosting.
- CloudFront distribution and OAC.
- CloudFront `/api/*` routing to ALB.
- Application Load Balancer and Target Group.
- EC2 backend and Auto Scaling.
- Amazon RDS MySQL.
- Redis caching and connectivity.
- SQS order-event messaging.
- Lambda event processing.
- Lambda integration with DynamoDB.
- Lambda integration with SNS.
- Successful SNS email notification.
- CloudWatch monitoring and logs checked.

### Not Deployed

| Service | Status | Reason |
|---|---|---|
| AWS WAF | Not enabled | Cost considerations |
| Amazon OpenSearch Service | Not deployed | Cost considerations |

These services are considered potential future enhancements and are not claimed as implemented.

## Security Considerations

- Frontend files are hosted in a private S3 bucket.
- CloudFront uses Origin Access Control to access S3.
- HTTPS is used for customer-facing delivery.
- Sensitive configuration values are maintained outside public source code.
- AWS WAF remains a possible future security enhancement.

## Cost Optimization Considerations

- Evaluated AWS service costs before deployment.
- Avoided enabling additional paid services where not required for the core demonstration.
- AWS WAF and OpenSearch were not deployed due to cost considerations.
- Future improvements include reviewing resource sizing, monitoring usage and optimizing service costs.

## Future Improvements

- AWS WAF integration.
- Amazon OpenSearch integration.
- Additional load and performance testing.
- SQS Dead-Letter Queue testing.
- Enhanced CloudWatch alarms and dashboards.
- Further security and reliability improvements.

## Conclusion

VYORA demonstrates practical AWS cloud architecture through the integration of frontend delivery, scalable backend infrastructure, relational database storage, caching, asynchronous messaging and serverless processing.

The project showcases hands-on implementation of AWS services and their integration into an e-commerce application.

**Project:** VYORA – AWS Cloud-Based E-Commerce Application Architecture
