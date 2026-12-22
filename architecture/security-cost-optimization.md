# VYORA – Security Architecture & Cost Optimization

## Overview

Security and cost awareness are important considerations in the VYORA AWS e-commerce application.

The project uses private S3 hosting, CloudFront Origin Access Control and AWS monitoring services. Some additional services were evaluated but intentionally not deployed due to cost considerations.

## 1. Security Architecture

### Amazon S3 – Private Bucket Access

- Frontend files are stored in a private S3 bucket.
- S3 Block Public Access is maintained.
- CloudFront uses Origin Access Control (OAC) to access the S3 origin.
- Direct public access to the S3 bucket is not required.

### Amazon CloudFront – HTTPS Delivery

- CloudFront delivers frontend content to customers.
- HTTP requests are redirected to HTTPS.
- API requests are routed through the `/api/*` behavior to the Application Load Balancer.

### Application Load Balancer

- Receives backend API traffic from CloudFront.
- Forwards requests to registered healthy EC2 targets.
- Performs target health checks.

### AWS Monitoring

- Amazon CloudWatch provides application and service logs.
- Lambda execution logs help troubleshoot background order processing.
- Monitoring helps identify application errors and processing issues.

## 2. Additional Security Services Evaluated

### AWS WAF

AWS WAF can help protect web applications against common web exploits and unwanted HTTP traffic.

**Project status:** Not enabled due to cost considerations.

### Security Improvement – Future Scope

- Enable AWS WAF when the project budget allows.
- Configure appropriate managed rules and rate-based rules.
- Review IAM permissions and security group access regularly.
- Consider additional security monitoring as the application grows.

## 3. Cost Optimization Considerations

Cost was an important factor while selecting and deploying AWS services.

### Services Implemented

- S3 for frontend storage.
- CloudFront for content delivery.
- EC2 Auto Scaling for backend capacity management.
- RDS MySQL for relational data.
- ElastiCache Redis for application caching.
- SQS and Lambda for asynchronous processing.
- DynamoDB for order tracking.
- SNS for email notifications.
- CloudWatch for monitoring.

### Amazon OpenSearch Service

OpenSearch can provide advanced search capabilities, indexing and analytics.

**Project status:** Not deployed due to cost considerations.

### Cost Optimization – Future Improvements

- Monitor AWS spending through AWS Budgets.
- Review EC2 and RDS instance sizing.
- Remove unused AWS resources.
- Review CloudWatch log retention.
- Evaluate OpenSearch deployment only when search requirements and budget justify it.
- Review CloudFront and data transfer costs.

## 4. Security and Cost Status

| Service / Feature | Status |
|---|---|
| Private S3 bucket | Implemented |
| CloudFront OAC | Implemented |
| HTTPS delivery | Configured |
| CloudWatch monitoring | Checked |
| AWS WAF | Not enabled – cost considerations |
| Amazon OpenSearch | Not deployed – cost considerations |

## 5. Conclusion

VYORA demonstrates practical AWS architecture using security-conscious frontend delivery, scalable backend infrastructure, event-driven processing and monitoring.

Additional services such as AWS WAF and Amazon OpenSearch remain future enhancements because of project cost considerations.

The project prioritizes implementing and validating its core architecture while keeping deployment costs under control.
