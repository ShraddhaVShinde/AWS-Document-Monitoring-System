# Automated Document Upload Monitoring and Notification System Using AWS

## Project Overview
This project implements an automated document monitoring and notification system using AWS serverless services.

It detects file uploads in Amazon S3, processes events using AWS Lambda and sends email notifications through Amazon SNS.

It also generates automated daily document upload reports using Amazon EventBridge Scheduler.

## AWS Services Used
- Amazon S3 – Document storage.
- Amazon EventBridge – Event detection and routing.
- Amazon EventBridge Scheduler – Daily report scheduling.
- AWS Lambda – Python-based event processing.
- Amazon SNS – Email notifications.
- AWS IAM – Access management.
- Amazon CloudWatch – Execution monitoring.

## Project Features
1. Automatic S3 file upload detection.
2. Instant email notifications.
3. Automated daily document upload reports.
4. PDF, image and other file categorization.
5. Daily upload summary generation.
6. CloudWatch execution monitoring.

## Architecture

### Instant Notification
S3 → EventBridge → Lambda → SNS → Email

### Daily Report
EventBridge Scheduler → Lambda → S3 → SNS → Email

## Technologies
- Python
- Boto3
- AWS Lambda
- Amazon S3
- Amazon EventBridge
- Amazon SNS
- AWS IAM
- Amazon CloudWatch

## Testing
- Successfully tested S3 upload event processing.
- Verified instant notification workflow.
- Successfully tested daily report generation.
- Verified SNS email notification.
- Configured daily report scheduling at 6:00 PM IST.

## Future Enhancements
- DynamoDB integration for upload history.
- Duplicate document detection.
- File validation.
- Document approval workflow.
- Monitoring dashboard.

## Author
Developed as a Python and AWS serverless project.
