# AWS Network Design for UIT Multi-Campus Examination and E-Learning Center

Academic network design project for a multi-campus online examination and training center using AWS-based infrastructure components.

## Project Summary
This project designs a cloud-based network architecture for a multi-campus examination and online training system. The proposed solution combines AWS networking, security, connectivity, backup, and monitoring services to support reliable and controlled inter-site communication.

## Core Design Areas
- AWS VPC-based network segmentation
- public and private subnet design
- route tables and internet gateway integration
- security group and network ACL policy design
- VPC peering between sites
- NAT instance design for private subnet egress
- WireGuard VPN for secure connectivity
- S3-based backup strategy
- CloudWatch-based monitoring and alerting

## Included Artifacts
- Final report in `report/final-report.pdf`
- Project notes in `docs/`
- Reserved folders for diagrams and supporting artifacts

## Repository Structure
```text
.
|-- README.md
|-- report/
|   `-- final-report.pdf
|-- docs/
|-- diagrams/
`-- artifacts/
```

## Project Scope
The design targets a centralized but segmented environment for online examination and training services with attention to:
- secure campus-to-branch communication
- layered network protection
- backup and monitoring
- practical AWS cost awareness

## Technologies
AWS VPC, EC2, S3, CloudWatch, WireGuard, NAT instance design, subnetting, network security policy design

## Notes
This repository currently packages the final report and high-level project documentation. Additional architecture diagrams, IP plans, and deployment artifacts can be added later if available.
