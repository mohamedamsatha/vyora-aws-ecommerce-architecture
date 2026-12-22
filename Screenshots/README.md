# VYORA – AWS Implementation & Testing Evidence

This folder documents the AWS infrastructure configuration and validation performed for the VYORA E-Commerce project.

## 1. Amazon CloudFront

### CloudFront Default Behavior

The default behavior delivers the frontend from the private Amazon S3 bucket using Origin Access Control (OAC).

![CloudFront Default Behavior](cloudfront-default-behavior.png)

### CloudFront API Behavior

The `/api/*` behavior routes API requests to the Application Load Balancer.

![CloudFront API Behavior](cloudfront-api-behavior.png)

### CloudFront OAC

OAC provides secure access from CloudFront to the private S3 origin.

![CloudFront OAC](cloudfront-oac.png)

## 2. Application Load Balancer

### ALB Listeners

![ALB Listeners](alb-listeners.png)

### Target Group Healthy Targets

![Target Group Healthy Targets](target-group-healthy-targets.png)

## 3. EC2 Auto Scaling

![Auto Scaling Group](autoscaling-group.png)

## 4. Amazon RDS

![RDS Database Overview](rds-database-overview.png)

## 5. Amazon ElastiCache Redis

![Redis Connectivity](redis-connectivity.png)

## 6. Amazon SQS

![SQS Queue Details](sqs-queue-details.png)

## 7. AWS Lambda

![Lambda Execution Logs](lambda-execution-logs.png)

## 8. Amazon DynamoDB

![Order Tracking Records](order-tracking-records.png)

## 9. Amazon SNS

### Topic and Subscription

![SNS Topic Subscription](sns-topic-subscription.png)

### Order Notification Received

![Order Notification Received](order-notification-received.png)
