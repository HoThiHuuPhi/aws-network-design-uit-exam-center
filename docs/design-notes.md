# Design Notes

## Main Architectural Elements
- Campus and branch network segmentation using AWS VPC constructs
- CIDR planning for subnets and VPN ranges
- traffic control using route tables, internet gateway, and NAT instance
- layered access control using security groups and network ACLs
- VPC peering for inter-network connectivity
- WireGuard for secure remote or branch connectivity
- S3 for backup storage
- CloudWatch for operational monitoring and alerting

## Evaluation Focus
The report emphasizes requirement analysis, logical design, security policy verification, and projected system cost.
