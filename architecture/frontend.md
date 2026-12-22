# VYORA – Frontend Architecture

## Overview

VYORA uses Amazon S3 and Amazon CloudFront to host and deliver its frontend application securely.

The frontend files are stored in a private S3 bucket. Amazon CloudFront delivers these files to customers using Origin Access Control (OAC).

CloudFront also routes API requests to the backend Application Load Balancer using a separate `/api/*` behavior.

## Architecture Diagram

```mermaid
flowchart TB
    USER(["Customer Browser"])

    subgraph FRONTEND["Frontend Delivery"]
        CF["Amazon CloudFront"]
        OAC["Origin Access Control"]
        S3[("Private Amazon S3 Bucket")]
    end

    subgraph BACKEND["Backend Routing"]
        ALB["Application Load Balancer"]
        EC2["EC2 - Nginx + Node.js"]
    end

    USER --> CF
    CF -->|"Default Behavior - Static Files"| S3
    OAC -.->|"Secure S3 Origin Access"| S3
    CF -->|"/api/* Behavior"| ALB
    ALB --> EC2
```

## AWS Services Used

### 1. Amazon S3

- Stores frontend HTML, CSS, JavaScript and static assets.
- Bucket remains private.
- Public access is not required.

### 2. Amazon CloudFront

- Acts as the Content Delivery Network (CDN).
- Delivers frontend files to users.
- Routes `/api/*` requests to the backend ALB.
- Supports HTTPS delivery.

### 3. Origin Access Control (OAC)

- Allows CloudFront to access the private S3 origin.
- Prevents users from accessing the S3 origin directly.
- S3 bucket policy grants the required CloudFront distribution access.

## CloudFront Behaviors

| Setting | Configuration |
|---|---|
| Default behavior | S3 origin |
| API behavior | `/api/*` |
| API origin | Application Load Balancer |
| Viewer protocol | Redirect HTTP to HTTPS |
| API caching | Disabled |
| S3 access | Origin Access Control |

## Request Flow

### Frontend Request

1. Customer opens the VYORA website.
2. Request reaches CloudFront.
3. CloudFront forwards the request to the private S3 origin.
4. OAC authorizes CloudFront access to S3.
5. Frontend files are delivered to the customer.

### API Request

1. Customer performs an action, such as loading products or placing an order.
2. Frontend sends a request to `/api/*`.
3. CloudFront identifies the API behavior.
4. Request is forwarded to the Application Load Balancer.
5. ALB forwards traffic to the backend EC2 instance.
6. Node.js backend processes the request and communicates with the required AWS services.

## Security Benefits

- S3 bucket is not publicly accessible.
- CloudFront uses OAC to access the S3 origin.
- HTTPS is used for customer-facing traffic.
- API requests are routed through CloudFront to the ALB.

## Implementation Status

**Implemented:** Private S3 frontend hosting, CloudFront distribution, OAC integration and `/api/*` routing to ALB.

## Key Takeaway

Amazon S3 stores the frontend files, CloudFront securely delivers them, and CloudFront API behavior connects the frontend to the backend without exposing the S3 bucket publicly.
