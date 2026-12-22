# VYORA – Backend Architecture

## Overview

VYORA uses an AWS-based backend architecture with an Application Load Balancer, EC2 Auto Scaling Group, Nginx reverse proxy and Node.js application.

The backend handles customer requests, product operations, checkout processing and database communication.

## Architecture Diagram

```mermaid
flowchart TB
    USER(["Customer"])
    CF["Amazon CloudFront"]
    ALB["Application Load Balancer"]
    TG["Target Group"]

    subgraph COMPUTE["Application Compute Layer"]
        ASG["EC2 Auto Scaling Group"]
        EC2["Amazon EC2"]
        NGINX["Nginx Reverse Proxy"]
        NODE["Node.js / Express Backend"]
    end

    subgraph DATA["Data Layer"]
        RDS[("Amazon RDS MySQL")]
        REDIS[("Amazon ElastiCache Redis")]
    end

    USER --> CF
    CF -->|"/api/*"| ALB
    ALB --> TG
    TG --> EC2
    ASG -.->|"Manages EC2 capacity"| EC2
    EC2 --> NGINX
    NGINX --> NODE
    NODE <--> RDS
    NODE <--> REDIS
```

## AWS Services Used

### 1. Application Load Balancer (ALB)

- Receives incoming backend traffic from CloudFront.
- Distributes requests to healthy registered EC2 targets.
- Performs health checks on registered targets.

### 2. EC2 Auto Scaling Group

- Manages the backend EC2 capacity.
- Can launch or terminate instances according to scaling policies.
- Helps maintain application availability.

### 3. Amazon EC2

- Hosts the VYORA backend application.
- Runs the Node.js server and Nginx reverse proxy.

### 4. Nginx

- Acts as a reverse proxy.
- Receives traffic on port 80.
- Forwards requests to the Node.js application on port 5000.

### 5. Node.js and Express

- Handles API requests.
- Manages product and checkout operations.
- Communicates with RDS, Redis and SQS.

### 6. Amazon RDS MySQL

- Stores application data.
- Stores product, order and order-item information.

### 7. Amazon ElastiCache Redis

- Provides in-memory caching.
- Reduces repeated database queries for cached data.
- Improves application response time.

## Backend Request Flow

1. Customer sends an API request.
2. CloudFront routes `/api/*` traffic to ALB.
3. ALB forwards the request to a healthy EC2 target through the Target Group.
4. Nginx receives the request on port 80.
5. Nginx forwards it to Node.js on port 5000.
6. Node.js processes the request.
7. Backend accesses RDS or Redis when required.
8. Response returns to the customer through the same request path.

## Implementation Status

**Implemented and verified:** ALB, Target Group, EC2, Auto Scaling Group, Nginx reverse proxy, Node.js backend, RDS MySQL and Redis caching.

## Key Takeaway

The backend architecture separates traffic distribution, compute management, application processing, database storage and caching to support a scalable e-commerce application.
