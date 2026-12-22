# VYORA – Testing & Validation Guide

## 1. Overview

This document describes the testing and validation performed on the VYORA AWS e-commerce application.

The objective is to verify frontend delivery, backend connectivity, database operations, caching and event-driven order processing.

## 2. Application Testing

| Test | Expected Result | Status |
|---|---|---|
| Frontend access through CloudFront | Website loads successfully | Verified |
| API routing through CloudFront | API requests reach backend | Verified |
| ALB Target Group health check | Backend target is healthy | Verified |
| Product listing | Products load from backend | Verified |
| Checkout operation | Order is created successfully | Verified |

## 3. Database and Caching Tests

| Test | Expected Result | Status |
|---|---|---|
| RDS connectivity | Backend connects to MySQL | Verified |
| Product data retrieval | Product records are returned | Verified |
| Redis connection | Redis connection succeeds | Verified |
| Redis cache miss | Data is fetched when cache is empty | Verified |
| Redis cache hit | Cached data is returned on repeat request | Verified |

## 4. Event-Driven Processing Tests

| Test | Expected Result | Status |
|---|---|---|
| Backend to SQS | Order event is sent to queue | Verified |
| SQS to Lambda | Lambda processes queued event | Verified |
| Lambda to DynamoDB | Order-tracking record is stored | Verified |
| Lambda to SNS | Notification is published | Verified |
| SNS email delivery | Email notification is received | Verified |

## 5. Monitoring Validation

Amazon CloudWatch was used to inspect application and Lambda execution activity.

Validation included:
- Lambda execution logs.
- Processing activity.
- Service monitoring information.

## 6. End-to-End Order Flow

1. Customer opens the VYORA website.
2. Customer views available products.
3. Customer submits a checkout request.
4. Backend creates the order in RDS.
5. Backend sends the order event to SQS.
6. Lambda processes the event.
7. DynamoDB stores order-tracking information.
8. SNS sends an email notification.
9. CloudWatch provides execution visibility.

## 7. Testing Summary

The core application workflow and event-driven integrations were tested successfully.

The project demonstrates integration between frontend delivery, backend compute, relational storage, caching, asynchronous messaging, serverless processing and email notifications.

## 8. Future Testing Improvements

- Load testing under concurrent user traffic.
- Auto Scaling behavior under increased load.
- Lambda retry and failure handling.
- SQS Dead-Letter Queue validation.
- Security testing and AWS WAF evaluation.
- Application performance testing.

## Conclusion

Testing and validation confirm that the major VYORA application components and order-processing integrations work together as expected.
