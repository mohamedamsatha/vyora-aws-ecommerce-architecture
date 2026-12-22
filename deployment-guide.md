# VYORA – AWS Deployment Guide

## 1. Project Overview

VYORA is an AWS-based e-commerce application deployed using managed cloud services, compute infrastructure, database services, caching and event-driven processing.

This guide explains the major deployment components and their integration.

## 2. AWS Services Required

| Layer | AWS Service | Purpose |
|---|---|---|
| Frontend | Amazon S3 | Store frontend files |
| CDN | Amazon CloudFront | Deliver frontend and route API requests |
| Application | Application Load Balancer | Distribute backend traffic |
| Compute | Amazon EC2 | Host Node.js backend |
| Scaling | EC2 Auto Scaling | Manage EC2 capacity |
| Database | Amazon RDS MySQL | Store application data |
| Cache | Amazon ElastiCache Redis | Cache frequently accessed data |
| Messaging | Amazon SQS | Queue order events |
| Processing | AWS Lambda | Process order events |
| NoSQL | Amazon DynamoDB | Store order-tracking data |
| Notifications | Amazon SNS | Send email notifications |
| Monitoring | Amazon CloudWatch | Monitor logs and metrics |

## 3. Deployment Architecture

```mermaid
flowchart TB
    USER(["Customer"])
    S3[("Private S3 Bucket")]
    CF["CloudFront"]
    ALB["Application Load Balancer"]
    EC2["EC2 - Nginx + Node.js"]
    RDS[("RDS MySQL")]
    REDIS[("ElastiCache Redis")]
    SQS[("SQS")]
    LAMBDA["Lambda"]
    DDB[("DynamoDB")]
    SNS["SNS"]
    EMAIL(["Customer Email"])

    USER --> CF
    CF --> S3
    CF -->|"/api/*"| ALB
    ALB --> EC2
    EC2 <--> RDS
    EC2 <--> REDIS
    EC2 --> SQS
    SQS --> LAMBDA
    LAMBDA --> DDB
    LAMBDA --> SNS
    SNS --> EMAIL
```

## 4. Deployment Steps

### Step 1 – Database Setup

1. Create an Amazon RDS MySQL database.
2. Configure database connectivity and security groups.
3. Create the required application tables.
4. Configure backend database connection settings securely.

### Step 2 – Backend Deployment

1. Launch the Amazon EC2 application environment.
2. Install the required Node.js runtime.
3. Deploy the VYORA backend source code.
4. Install application dependencies.
5. Configure environment variables.
6. Start the Node.js application.
7. Configure Nginx as a reverse proxy.

### Step 3 – Load Balancing and Auto Scaling

1. Create an Application Load Balancer.
2. Configure a Target Group.
3. Register backend EC2 instances.
4. Configure health checks.
5. Configure an EC2 Auto Scaling Group.
6. Verify target health and backend availability.

### Step 4 – Redis Caching

1. Configure an Amazon ElastiCache Redis deployment.
2. Configure network access from the backend.
3. Set the Redis connection URL securely.
4. Verify Redis connectivity and cache operations.

### Step 5 – Frontend Hosting

1. Build the frontend application.
2. Upload frontend files to a private S3 bucket.
3. Configure CloudFront Origin Access Control.
4. Connect CloudFront to the private S3 origin.
5. Configure the default behavior for frontend delivery.
6. Configure the `/api/*` behavior to forward requests to the ALB.
7. Verify HTTPS frontend delivery and API routing.

### Step 6 – Event-Driven Order Processing

1. Create an Amazon SQS queue.
2. Configure the backend to send order events to SQS.
3. Create an AWS Lambda processing function.
4. Configure SQS as the Lambda event source.
5. Configure Lambda permissions to write tracking data to DynamoDB.
6. Configure Lambda to publish notifications to SNS.
7. Confirm SNS email subscription and test notifications.

### Step 7 – Monitoring

1. Open Amazon CloudWatch.
2. Review backend and Lambda logs.
3. Check Lambda invocations and errors.
4. Review relevant service metrics.
5. Verify successful order-event processing.

## 5. Application Configuration

The backend requires environment-specific configuration for database connectivity, Redis, SQS and application settings.

Example configuration keys:

```env
PORT=5000
DB_HOST=<RDS_ENDPOINT>
DB_USER=<DATABASE_USER>
DB_PASSWORD=<DATABASE_PASSWORD>
DB_NAME=<DATABASE_NAME>
REDIS_URL=<REDIS_CONNECTION_URL>
SQS_QUEUE_URL=<SQS_QUEUE_URL>
CORS_ORIGINS=<FRONTEND_ORIGIN>
```

**Security note:** Never commit `.env` files, passwords, access keys, private keys or other credentials to GitHub. Use placeholders in documentation.

## 6. Deployment Verification

- Frontend loads through CloudFront HTTPS.
- S3 bucket remains private.
- CloudFront `/api/*` behavior reaches the backend.
- ALB Target Group reports healthy targets.
- Node.js backend connects to RDS and Redis.
- Product data loads successfully.
- Checkout creates an order.
- Backend sends an order event to SQS.
- Lambda processes the event.
- DynamoDB receives tracking information.
- SNS email notification is received.
- CloudWatch logs show relevant execution activity.

## 7. Implementation Status

The core VYORA architecture and the listed deployment integrations have been implemented and tested.

AWS WAF and Amazon OpenSearch Service were not deployed due to cost considerations.

## 8. Conclusion

VYORA demonstrates the deployment and integration of AWS infrastructure for an e-commerce application, including frontend delivery, scalable backend compute, relational database storage, caching and asynchronous order processing.
