# Lab M7.08 - VPC Endpoints and NAT Gateway Optimization Solution

## Overview

This lab demonstrates how AWS Gateway VPC Endpoints for Amazon S3 and
DynamoDB reduce unnecessary NAT Gateway data processing costs. A VPC
environment was created with public and private subnets, a NAT Gateway,
an EC2 instance in the private subnet, and Gateway endpoints.

## Architecture Implemented

The following AWS resources were deployed:

- VPC: `ce-lab-vpc-endpoints`
- Public subnet
- Private subnet
- Internet Gateway
- NAT Gateway with Elastic IP
- Private EC2 instance using Systems Manager Session Manager
- S3 Gateway VPC Endpoint
- DynamoDB Gateway VPC Endpoint
- Private route table updated with endpoint prefix list routes

## Step 1 - VPC Infrastructure

The VPC was successfully created with CIDR range `10.0.0.0/16`.

Public and private subnets were configured:

- Public subnet: `ce-public-subnet`
- Private subnet: `ce-private-subnet`

The public subnet was connected to the Internet Gateway and hosted the
NAT Gateway. The private subnet routed external traffic through the NAT
Gateway.

![VPC Infrastructure](screenshots/01-setup-vpc-infrastructure.png)

## Step 2 - EC2 Private Instance

An EC2 instance was launched inside the private subnet.

Configuration:

- Instance type: `t3.micro`
- Amazon Linux 2023 AMI
- IAM role attached:
  - AmazonSSMManagedInstanceCore
  - AmazonS3FullAccess
  - AmazonDynamoDBFullAccess

The instance was accessed through AWS Systems Manager Session Manager.

![EC2 Instance](screenshots/02-launch-an-ec2-instance-in-the-private-subnet.png)

## Step 3 - Baseline NAT Gateway Traffic

Before deploying endpoints, S3 and DynamoDB traffic was generated from
the private EC2 instance.

Activities performed:

- Created S3 test bucket
- Uploaded 10 MB test file
- Downloaded S3 object multiple times
- Created DynamoDB table
- Inserted and scanned DynamoDB records

All AWS service traffic passed through the NAT Gateway because no VPC
endpoints existed.

![Baseline Traffic](screenshots/03-generate-baseline-nat-gateway-traffic.png)

## Step 4 - CloudWatch NAT Gateway Metrics

CloudWatch metrics were collected using:

- `AWS/NATGateway`
- `BytesOutToDestination`
- `BytesOutToSource`

Baseline measurements confirmed NAT Gateway data processing activity.

![CloudWatch Metrics](screenshots/04-check-nat-gateway-metrics-in-cloudwatch.png)

## Step 5 - S3 Gateway Endpoint

An S3 Gateway Endpoint was created and associated with the private route
table.

Benefits:

- No hourly charge
- No data processing charge
- Traffic remains inside AWS backbone
- NAT Gateway bypassed for S3 traffic

![S3 Endpoint](screenshots/05-create-an-s3-gateway-endpoint.png)

## Step 6 - DynamoDB Gateway Endpoint

A DynamoDB Gateway Endpoint was created.

Verification showed:

- Service: DynamoDB
- Type: Gateway
- State: Available

![DynamoDB Endpoint](screenshots/06-create-a-dynamodb-gateway-endpoint.png)

## Step 7 - Route Table Verification

The private route table contained AWS-managed prefix list routes
pointing to the Gateway endpoints.

This confirmed that S3 and DynamoDB traffic would no longer use the NAT
Gateway.

![Route
Table](screenshots/route-table-showing-gateway-endpoint-prefix-list-routes.png)

## Step 8 - Post Endpoint Traffic Comparison

The same workload was executed after endpoint deployment.

Expected result:

- S3 traffic bypassed NAT Gateway
- DynamoDB traffic bypassed NAT Gateway
- NAT Gateway metrics reduced significantly

![Post Endpoint
Metrics](screenshots/07-re-run-traffic-and-compare-nat-gateway-metrics.png)

## Results

---

  Area                    Before                  After

---

  S3 traffic path         EC2 → NAT Gateway → S3  EC2 → Gateway Endpoint
                                                  → S3

  DynamoDB traffic path   EC2 → NAT Gateway →     EC2 → Gateway Endpoint
                          DynamoDB                → DynamoDB

  NAT data processing     Applied                 Eliminated for endpoint
  charges                                         traffic

Endpoint cost           Not available           Free
----------------------------------------------------

## Key Findings

1. Gateway endpoints for S3 and DynamoDB are free and should be enabled
   in private subnet architectures.
2. NAT Gateway data processing charges can become significant for
   data-heavy workloads.
3. CloudWatch NAT Gateway metrics provide visibility into optimization
   opportunities.
4. Interface endpoints should be evaluated for services that do not
   support Gateway endpoints.

## Conclusion

The implementation successfully optimized VPC network architecture by
replacing NAT Gateway routing for S3 and DynamoDB traffic with free
Gateway VPC Endpoints. This reduces operational cost while improving
network efficiency.
