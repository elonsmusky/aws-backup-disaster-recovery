# AWS Backup Troubleshooting Report

## Project
AWS Automated Backup & Disaster Recovery System

## Issue 1: Restore Completed With Issues

### Error
There are no objects that match the restore request.

### Investigation
The initial recovery point appeared to reference
the recovery bucket instead of the original
business storage bucket.

### Corrective Action
Initiated a backup of the correct source bucket
containing the business documents.

## Issue 2: AWS Region Mismatch

### Findings
The original S3 bucket was located in Northern
California, while the initial recovery bucket
was located in Northern Virginia.

### Corrective Action
Created a new recovery bucket in Northern
California to support same-region recovery.

## Issue 3: Backup Dashboard Showing Zero Jobs

### Findings
Individual backup jobs appeared in the Jobs
section, but the aggregated Jobs dashboard
displayed zero completed jobs.

### Investigation
Reviewed regional configuration and considered
a possible reporting delay.

### Resolution
Continued monitoring through individual job
records and configured CloudWatch monitoring.
The aggregated dashboard issue was not confirmed
as resolved.

## Lessons Learned

- Verify AWS resource regions before deployment.
- Confirm the correct source bucket.
- Validate backup recovery points.
- Test backup restoration and data integrity.
- Understand the difference between individual
  job records and aggregated monitoring data.

## Future Improvements

- Cross-region backup copies
- Automated backup failure notifications
- Scheduled recovery testing
- Cross-account backup protection
- Infrastructure as Code using Terraform
