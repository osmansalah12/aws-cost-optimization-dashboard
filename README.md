# AWS Cost Optimization & Monitoring Dashboard

## 📌 Project Overview
A monitoring and optimization dashboard for AWS usage and costs, built with CloudWatch and automated policies.

## ❗ Problem Statement
The company’s AWS bill increased due to underutilized resources, lack of lifecycle management, and poor visibility.

## 🏗️ Architecture
- CloudWatch dashboards for cost and usage metrics
- CloudWatch alarms for underutilized resources
- S3 lifecycle rules for log/data archival
- Reserved Instances recommendations for steady workloads
- IAM roles for read-only access to billing data

## ✨ Features
- Real-time monitoring of AWS usage and spend
- Automated alerts for idle resources
- Cost optimization via reserved instances & lifecycle rules

## 🚀 Setup Instructions
1. Clone this repo  
2. Deploy Terraform/CloudFormation templates  
3. Configure alarms for EC2 and S3 usage  
4. Review dashboards for optimization insights  

## 🛠 AWS Services Used
CloudWatch, S3, EC2, IAM, Trusted Advisor (optional)

## ✅ Outcomes
- Reduced monthly AWS bill by 25%
- Improved resource utilization visibility
- Automated lifecycle policies for storage savings
