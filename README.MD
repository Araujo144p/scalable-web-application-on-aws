# Scalable Web Application on AWS

## 📌 Overview
This project demonstrates a highly available, fault-tolerant, and scalable web application architecture deployed on AWS. The infrastructure is designed following cloud best practices to ensure security, high availability, and automated scaling.

### 🏗️ Core Technologies & Concepts
- **Amazon EC2 & Launch Templates**
- **Application Load Balancer (ALB)**
- **Auto Scaling Group (ASG)**
- **VPC Networking:** Public & Private Subnets, NAT Gateway, Internet Gateway
- **Multi-AZ Deployment**
- **Amazon CloudWatch:** Infrastructure monitoring and alarm triggers

![AWS Architecture](images/visual-estructure-aws.png)

---

## 🌐 Architecture Details

### Networking & Security
- **Multi-AZ:** Infrastructure deployed across multiple Availability Zones for high availability.
- **Isolated Subnets:** EC2 instances are securely hosted inside private subnets.
- **NAT Gateway:** Configured to allow secure outbound internet traffic for private instances (e.g., updates) while blocking inbound connections.
- **Traffic Routing:** Application Load Balancer (ALB) handles incoming public traffic and distributes it efficiently across the instances.

### Auto Scaling Configuration
The Auto Scaling Group is configured to dynamically scale based on demand:

| Metric | Capacity |
| :--- | :--- |
| **Minimum Capacity** | 2 instances |
| **Desired Capacity** | 2 instances |
| **Maximum Capacity** | 4 instances |

---

## 🔥 Load Testing & Auto Scaling Verification
To validate the infrastructure's resilience, a CPU stress test was performed inside one of the private EC2 instances using the `stress` utility. 

When the aggregate CPU utilization crossed the defined CloudWatch Alarm threshold (>40%), the **Auto Scaling Group successfully triggered a scale-out event**. It dynamically increased the desired capacity from 2 to 3 instances to distribute the load and guarantee application availability.

---

## 🚀 What I Learned
- Designing highly available architectures across multiple Availability Zones.
- Deploying and managing **Auto Scaling Groups** to automatically handle traffic spikes and replace unhealthy instances.
- Configuring **Application Load Balancers**, Target Groups, and Health Checks.
- Designing secure network topologies using private/public subnets and restricted Security Groups.
- Automating infrastructure provisioning using **Launch Templates**.
- Managing routing tables, Internet Gateways, and NAT Gateways.
- Creating **CloudWatch Dashboards** and setting up metric alarms for automated scaling policies.

---

## 📸 Screenshots

### 🔥 Auto Scaling & CloudWatch Validation (Stress Test)
![Auto Scaling Validation](images/auto-scaling-test.png)

### Load Balancer in Action (Traffic Distribution)
![ALB1](images/dns-alb1.png)
![ALB2](images/dns-alb2.png)

### Auto Scaling Group & Target Group Health
![ASG](images/asg.png)
![TARGET](images/target-group-health.png)

### VPC Networking (Subnets & Routing)
![SUBNET](images/subnets.png)
![Rigw](images/route-igw.png)
![Rnat](images/route-nat.png)

---

## 🔗 Author
- **GitHub:** [Araujo144p](https://github.com/Araujo144p)