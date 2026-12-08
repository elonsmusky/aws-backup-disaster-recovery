# AWS Automated Backup & Disaster Recovery System

## Project Overview

This project demonstrates a cloud-based automated backup
and disaster recovery solution for Summit Business Solutions,
a fictional consulting company.

The solution is designed to protect critical business documents
against accidental deletion, modification and data loss.

## Business Problem

Businesses require reliable backup and recovery systems
to minimize data loss and maintain operational continuity.

## Business Requirements

- Secure cloud storage for business documents
- Automated daily backups
- Seven-day backup retention
- Recovery of accidentally deleted documents
- Backup and restore monitoring
- Recovery Time Objective (RTO): 4 hours
- Recovery Point Objective (RPO): 24 hours

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon S3 | Secure document storage |
| AWS Backup | Automated backup and recovery |
| AWS IAM | Access management and permissions |
| Amazon CloudWatch | Monitoring and visualization |

## Architecture Diagram

![Architecture Diagram](architecture-diagram.png)

## Project Configuration

| Configuration | Value |
|---|---|
| AWS Region | us-west-1 |
| Backup Frequency | Daily |
| Backup Retention | 7 days |
| S3 Versioning | Enabled |
| Encryption | SSE-S3 |
| Public Access | Blocked |

## Implementation

### Phase 1: Secure S3 Storage

Created a secure S3 bucket containing five categories
of fictional business documents.

### Phase 2: S3 Versioning and Data Recovery

Simulated accidental document deletion and recovered
the document using S3 object versioning.

### Phase 3: Automated Backup

Configured an IAM service role, backup vault,
daily backup plan and S3 resource assignment.

### Phase 4: Disaster Recovery

Configured a separate S3 recovery bucket and initiated
a restore operation using AWS Backup.

### Phase 5: Monitoring

Configured backup and recovery monitoring using
Amazon CloudWatch.

## Recovery Test Results

| Test | Result |
|---|---|
| S3 versioning | Enabled |
| Accidental deletion recovery | Successful |
| On-demand backup | Completed |
| Restore job | [Enter actual result] |
| Documents recovered | [Enter actual number] |
| Recovery duration | [Enter actual time] |
| RTO target | 4 hours |
| RPO target | 24 hours |
| Scheduled backup verified | [Yes/No] |

## Project Screenshots

[View Implementation Screenshots](screenshots/)

## Troubleshooting

During implementation, a regional mismatch was
identified between the original S3 bucket in Northern
California and the recovery bucket in Northern Virginia.

An earlier restore operation also reported that no
objects matched the restore request.

Corrective actions included selecting the correct
source bucket and creating a recovery destination
in Northern California.

[View Troubleshooting Report](documentation/troubleshooting.md)

## Security Features

- S3 Block Public Access
- Server-side encryption
- S3 object versioning
- IAM service role permissions
- Encrypted backup recovery points

## Project Limitations

This project demonstrates same-region backup and
recovery rather than full regional disaster recovery.

## Future Improvements

- Cross-region backup copies
- Cross-account backup protection
- Automated backup failure notifications
- Backup immutability
- Infrastructure as Code using Terraform

## Skills Demonstrated

- AWS Cloud Architecture
- Cloud Security
- Backup and Disaster Recovery
- Identity and Access Management
- Cloud Monitoring
- Technical Troubleshooting
- Business Continuity
- Technical Documentation

## Disclaimer

This project was created for educational and portfolio
purposes. All business documents contain fictional data.
