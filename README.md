# ch-roadmaps-cleared-labs

[![GitHub last commit](https://img.shields.io/github/last-commit/samar-navabi/aws-advanced-networking-labs)](https://github.com/samar-navabi/aws-advanced-networking-labs)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![AWS Certified](https://img.shields.io/badge/AWS-Specialist-orange)](https://aws.amazon.com/certification/certified-advanced-networking-specialty/)

## 🎯 Overview
In this repository I document all of my hands-ons, where i describe and explain the step-by-step to cleared them and each lab represents practical implementation of complex networking scenarios in AWS.

## 📊 Skills Demonstrated

| Category | Technologies & Services |
|----------|-------------------------|
| **Network Design** | VPC, Subnets, Route Tables, NACLs, Security Groups |
| **Hybrid Networking** | VPN, Direct Connect, Transit Gateway, Customer Gateway |
| **Routing** | BGP, Static Routing, Route Propagation, Route 53 |
| **Security** | VPC Endpoints, Network Firewall, WAF, Security Hub |
| **Monitoring** | CloudWatch, VPC Flow Logs, Transit Gateway Metrics |
| **Automation** | Terraform, CloudFormation, AWS CLI, Python Boto3 |

## 🧪 Labs & Projects

### 🔹 **Lab 1: Multi-Region VPC Architecture**
**Scenario**: Design and implement a fault-tolerant multi-region application with automated failover.
- **Services**: VPC Peering, Route 53, Network Load Balancer
- **Key Features**: Active-passive failover, health checks, DNS-based routing
- [View Lab Details →](labs/lab-1-multi-region/)

### 🔹 **Lab 2: Hub-and-Spoke with Transit Gateway**
**Scenario**: Centralized network connectivity for multiple VPCs and accounts.
- **Services**: Transit Gateway, RAM (Resource Access Manager), Network Manager
- **Key Features**: Cross-account sharing, route table segmentation, network visualization
- [View Lab Details →](labs/lab-2-transit-gateway/)

### 🔹 **Lab 3: Hybrid Cloud Connectivity**
**Scenario**: Secure connectivity between on-premises data center and AWS.
- **Services**: Site-to-Site VPN, Direct Connect, Virtual Interface, BGP
- **Key Features**: VPN backup for Direct Connect, BGP path selection, monitoring
- [View Lab Details →](labs/lab-3-hybrid-connectivity/)

### 🔹 **Lab 4: Network Security & Compliance**
**Scenario**: Implement layered security controls for PCI-DSS compliant environment.
- **Services**: Network Firewall, WAF, Security Groups, NACLs, Flow Logs
- **Key Features**: Deep packet inspection, web application protection, audit logging
- [View Lab Details →](labs/lab-4-network-security/)

## 📁 Repository Structure
