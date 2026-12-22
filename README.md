### Implementation Status

VYORA is a cloud-based e-commerce application built using AWS services with a focus on scalability, caching, asynchronous order processing, and monitoring.

**Implemented and Verified:**
- CloudFront with private S3 origin and Origin Access Control.
- CloudFront path-based routing for frontend and backend APIs.
- EC2-based Node.js backend behind an Application Load Balancer.
- EC2 Auto Scaling configuration.
- Amazon RDS MySQL for relational data storage.
- Amazon ElastiCache Redis for product caching.
- Amazon SQS for asynchronous order processing.
- AWS Lambda for event-driven order processing.
- Amazon DynamoDB for order tracking.
- Amazon SNS for email notifications.
- Amazon CloudWatch for monitoring and logs.

**Planned but Not Enabled:**
- AWS WAF – Not enabled due to cost considerations.
- Amazon OpenSearch Service – Not deployed due to cost considerations.

The project prioritizes practical AWS implementation while considering infrastructure costs and resource optimization.

flowchart TB

    C[Customer / Browser]

    subgraph EDGE["Frontend & Edge Security Layer"]
        WAF[AWS WAF]
        CF[Amazon CloudFront]
        S3[(Amazon S3<br/>Private Frontend Bucket)]
    end

    subgraph APP["Application Layer"]
        ALB[Application Load Balancer]
        ASG[Auto Scaling Group]
        EC2[Amazon EC2<br/>Nginx + Node.js API]
    end

    subgraph CACHE["Caching & Search Layer"]
        REDIS[(Amazon ElastiCache<br/>Redis)]
        OS[(Amazon OpenSearch Service)]
    end

    subgraph DATA["Database Layer"]
        RDS[(Amazon RDS<br/>MySQL)]
        DDB[(Amazon DynamoDB<br/>Order Tracking)]
    end

    subgraph ASYNC["Asynchronous Processing Layer"]
        SQS[Amazon SQS<br/>Order Queue]
        LAMBDA[AWS Lambda<br/>Order Processor]
        SNS[Amazon SNS<br/>Email Notifications]
    end

    CW[Amazon CloudWatch<br/>Logs, Metrics & Alarms]

    C --> WAF
    WAF --> CF

    CF -->|Default Behavior / Static Files| S3
    CF -->|/api/* Behavior| ALB

    ALB --> ASG
    ASG --> EC2

    EC2 -->|Product Cache| REDIS
    EC2 -->|Product Search| OS
    EC2 -->|Orders & Products| RDS

    EC2 -->|Order Created Event| SQS

    SQS -->|Event Source Mapping| LAMBDA

    LAMBDA --> DDB
    LAMBDA --> SNS

    SNS -->|Email| C

    EC2 -.-> CW
    ALB -.-> CW
    SQS -.-> CW
    LAMBDA -.-> CW
    RDS -.-> CW
    REDIS -.-> CW
    OS -.-> CW
