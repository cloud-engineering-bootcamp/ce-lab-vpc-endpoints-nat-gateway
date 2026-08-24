
# Lab M7.08 - VPC Endpoints and NAT Gateway Optimization

## What I Did

- Built VPC infrastructure with public/private subnets and a NAT Gateway
- Generated baseline S3 and DynamoDB traffic through the NAT Gateway
- Created Gateway VPC endpoints for S3 and DynamoDB
- Measured traffic reduction in CloudWatch NAT Gateway metrics
- Calculated cost savings from eliminating NAT Gateway data processing

## Key Findings

- S3 and DynamoDB Gateway endpoints are free and reduce NAT Gateway traffic immediately
- NAT Gateway data processing at $0.045/GB is one of the most overlooked cost drivers
- Gateway endpoints reduced NAT Gateway BytesOutToDestination by approximately XX%
- Projected annual savings: $XXX from data processing elimination alone

## Screenshots

- VPC endpoint configuration in console
- CloudWatch NAT Gateway metrics (before and after)
- Route table showing Gateway endpoint prefix list routes
- Cost analysis calculations
