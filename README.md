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
