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
        ASG["EC2 Auto Scaling Group"]
        EC2["EC2 - Nginx + Node.js"]
    end

    subgraph DATA["Data & Caching Layer"]
        REDIS[("ElastiCache Redis")]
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
    ALB --> TG --> ASG --> EC2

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
</mermaid>
```

## AWS Services

- Amazon S3 – Frontend hosting
- Amazon CloudFront – CDN and API path routing
- Application Load Balancer – Traffic distribution
- Amazon EC2 – Node.js backend
- EC2 Auto Scaling – Automatic capacity scaling
- Amazon RDS MySQL – Relational database
- Amazon ElastiCache Redis – Caching
- Amazon SQS – Asynchronous order processing
- AWS Lambda – Event processing
- Amazon DynamoDB – Order tracking
- Amazon SNS – Email notifications
- Amazon CloudWatch – Monitoring and logging

## Implementation Status

Implemented and verified: S3, CloudFront, ALB, EC2, Auto Scaling, RDS, Redis, SQS, Lambda, DynamoDB, SNS and CloudWatch.

Not enabled due to cost considerations: AWS WAF and Amazon OpenSearch Service.
