# Disaster Recovery Architecture with Cross-Region Replication and Automated Failover

## Project Overview
This project demonstrates a Disaster Recovery (DR) architecture using AWS cloud services. The solution ensures high availability, automated failover, and near-zero data loss during regional outages.

## Objective
- Cross-region replication
- Automated failover
- Disaster recovery testing
- High availability architecture

## AWS Services Used
- Amazon EC2
- Amazon RDS
- Amazon S3
- Route 53
- IAM

## Architecture
Primary Region → Replication → Secondary Region (DR)

## Implementation Steps

### Step 1 — Infrastructure Setup
- Created EC2 instance
- Configured networking
- Connected RDS database

### Step 2 — Replication
- Enabled S3 replication
- Configured RDS read replica

### Step 3 — Disaster Recovery Testing
- Simulated regional failure
- Promoted secondary database
- Tested failover routing

## RTO & RPO
- RTO: 5–10 minutes
- RPO: Near zero

## Benefits
- High availability
- Data protection
- Fast recovery
- Business continuity

## Screenshots
Project screenshots uploaded in repository.

## Conclusion
This project demonstrates a reliable AWS disaster recovery strategy with automated failover and cross-region replication.
