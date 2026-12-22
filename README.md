# VYORA – AWS E-Commerce Application Architecture

A scalable AWS-based e-commerce application built using cloud infrastructure, event-driven processing, caching, and monitoring services.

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
## AWS Services

- **Amazon S3** – Private frontend hosting
- **Amazon CloudFront** – CDN and API path routing
- **Application Load Balancer** – Distributes incoming application traffic
- **Amazon EC2** – Hosts the Node.js backend with Nginx
- **EC2 Auto Scaling** – Automatically manages EC2 capacity
- **Amazon RDS MySQL** – Relational database
- **Amazon ElastiCache Redis** – Application caching
- **Amazon SQS** – Asynchronous order processing
- **AWS Lambda** – Event-driven order processing
- **Amazon DynamoDB** – Order tracking data
- **Amazon SNS** – Email notifications
- **Amazon CloudWatch** – Monitoring and logging

## Implementation Status

**Implemented and verified:**

S3, CloudFront, ALB, EC2, Auto Scaling, RDS, Redis, SQS, Lambda, DynamoDB, SNS and CloudWatch.

**Not enabled due to cost considerations:**

- AWS WAF
- Amazon OpenSearch Service

## Project Highlights

- Private S3 frontend delivery through CloudFront Origin Access Control (OAC).
- CloudFront routes `/api/*` requests to the Application Load Balancer.
- EC2 Auto Scaling manages backend compute capacity.
- Redis improves application data access through caching.
- SQS and Lambda enable asynchronous order processing.
- DynamoDB stores order-tracking information.
- SNS sends order notification emails.
- CloudWatch provides monitoring and logs.
