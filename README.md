# Linux Web Server Deployment & Troubleshooting on AWS

## 📌 Project Overview

This project demonstrates the deployment, configuration, monitoring, and troubleshooting of a Linux-based web server hosted on **Amazon Web Services (AWS)**.

An Ubuntu Linux server was deployed using **Amazon EC2**, configured with **Nginx**, secured using **AWS Security Groups**, and used to host a simple static website.

The project also includes simulated infrastructure incidents to practice real-world **Cloud Support Engineer troubleshooting and incident resolution**.

---

## ☁️ AWS Architecture

```text
                    Internet
                       │
                       ▼
                 AWS Internet
                       │
                       ▼
                ┌─────────────┐
                │   AWS VPC   │
                │             │
                │   Security  │
                │    Group    │
                │             │
                │      │      │
                │      ▼      │
                │   EC2      │
                │  Ubuntu    │
                │     │      │
                │     ▼      │
                │   Nginx    │
                │     │      │
                │     ▼      │
                │   Website  │
                └─────────────┘
```

---

## 🛠️ Technologies & Services

### AWS

* Amazon EC2
* Amazon VPC
* Security Groups
* Internet Gateway

### Operating System

* Ubuntu Linux

### Web Server

* Nginx

### Networking

* TCP/IP
* HTTP
* SSH
* Ports 22 and 80

### Tools

* Bash
* Git
* GitHub
* Linux troubleshooting commands

---

## 🎯 Project Objectives

* Deploy a Linux server using Amazon EC2.
* Connect to the server using SSH.
* Install and configure Nginx.
* Host a custom static website.
* Configure AWS Security Group rules.
* Monitor Linux system resources.
* Troubleshoot common web server and connectivity issues.
* Document incidents using a structured troubleshooting approach.

---

## 🚀 Implementation

### 1. EC2 Instance Deployment

Created an Ubuntu Linux EC2 instance in AWS.

Configuration included:

* Ubuntu Linux AMI
* EC2 instance
* VPC
* Subnet
* Security Group
* Public IPv4 address
* SSH key pair

---

### 2. SSH Connection

Connected to the Ubuntu EC2 instance using SSH.

Example:

```bash
ssh -i "key.pem" ubuntu@<PUBLIC-IP>
```

> The private SSH key and actual IP address are not included in this repository for security reasons.

---

### 3. System Update

Updated the Ubuntu package repository and installed available updates.

```bash
sudo apt update
sudo apt upgrade -y
```

---

### 4. Nginx Installation

Installed the Nginx web server.

```bash
sudo apt install nginx -y
```

Checked the service status:

```bash
sudo systemctl status nginx
```

Verified the web server locally:

```bash
curl localhost
```

---

### 5. Custom Website

Created a custom HTML page and hosted it using Nginx.

The website was accessed through:

```text
http://<EC2-PUBLIC-IP>
```

The actual public IP address is not included in this repository.

---

### 6. Security Group Configuration

Configured the EC2 Security Group to allow required traffic.

| Protocol | Port | Purpose                      |
| -------- | ---: | ---------------------------- |
| SSH      |   22 | Remote server administration |
| HTTP     |   80 | Web traffic                  |

SSH access should ideally be restricted to a trusted IP address rather than allowing SSH from everywhere.

---

# 🔧 Troubleshooting & Incident Response

A major objective of this project was to simulate common Cloud Support incidents and troubleshoot them systematically.

## Incident 1 — Nginx Service Down

### Problem

The website became unavailable.

### Investigation

Checked the Nginx service:

```bash
sudo systemctl status nginx
```

Checked Nginx logs:

```bash
sudo journalctl -u nginx
```

### Root Cause

The Nginx service was stopped.

### Resolution

Started the Nginx service:

```bash
sudo systemctl start nginx
```

### Verification

```bash
sudo systemctl status nginx
curl localhost
```

The website became available again.

---

## Incident 2 — HTTP Connectivity Issue

### Problem

The website could not be accessed from a web browser.

### Investigation

Checked whether Nginx was listening on port 80:

```bash
sudo ss -tulnp | grep :80
```

Tested the web server locally:

```bash
curl localhost
```

Checked the AWS Security Group configuration.

### Root Cause

HTTP traffic on port 80 was not permitted by the Security Group.

### Resolution

Added an inbound HTTP rule:

```text
Type: HTTP
Port: 80
Protocol: TCP
```

### Verification

Accessed the website through the EC2 public IP.

---

## Incident 3 — High Disk Utilization

### Problem

The server reported high disk usage.

### Investigation

Checked disk utilization:

```bash
df -h
```

Identified large directories:

```bash
sudo du -sh /var/*
```

### Resolution

Identified unnecessary test files and removed them.

### Verification

```bash
df -h
```

Confirmed that disk utilization had decreased.

---

## Incident 4 — SSH Connectivity Troubleshooting

### Problem

Unable to connect to the EC2 instance using SSH.

### Investigation

Checked:

* EC2 instance status
* Public IP address
* Security Group
* SSH port 22
* SSH service

Commands used:

```bash
sudo systemctl status ssh
```

```bash
sudo ss -tulnp | grep :22
```

### Troubleshooting Approach

```text
Client
  ↓
Internet Connectivity
  ↓
EC2 Public IP
  ↓
Security Group
  ↓
Port 22
  ↓
SSH Service
  ↓
Linux Server
```

---

# 🧰 Linux Commands Used

| Command      | Purpose                               |
| ------------ | ------------------------------------- |
| `systemctl`  | Manage system services                |
| `journalctl` | Analyze system logs                   |
| `df -h`      | Check disk utilization                |
| `du -sh`     | Identify directory sizes              |
| `ss`         | Check listening ports and connections |
| `curl`       | Test HTTP connectivity                |
| `ping`       | Test network connectivity             |
| `top`        | Monitor processes and CPU usage       |
| `free -h`    | Check memory utilization              |
| `ip addr`    | View network interfaces               |
| `ls`         | List files and directories            |
| `cd`         | Navigate directories                  |

---

# 📸 Project Screenshots

Screenshots demonstrating the project are included in the `screenshots` directory.

### EC2 Instance

Shows the deployed Ubuntu EC2 instance.

### Nginx Running

Shows the Nginx service running successfully.

### Custom Website

Shows the custom website hosted on the EC2 instance.

### Security Group

Shows the configured inbound rules.

### Troubleshooting

Shows Linux commands and troubleshooting results.

---

# 📚 Key Learning Outcomes

Through this project, I gained hands-on experience with:

* AWS EC2 administration
* Linux server administration
* Nginx configuration
* SSH remote administration
* AWS Security Groups
* Basic cloud networking
* HTTP and TCP/IP troubleshooting
* Linux log analysis
* Service troubleshooting
* Disk and system resource investigation
* Incident response
* Root cause analysis
* Technical documentation

---

# 🔍 Troubleshooting Methodology

The troubleshooting process followed this general approach:

```text
Identify the Problem
        ↓
Collect Symptoms
        ↓
Check System / Cloud Configuration
        ↓
Analyze Logs & Metrics
        ↓
Identify Root Cause
        ↓
Apply Resolution
        ↓
Verify Service
        ↓
Document the Incident
```

---

# 🔐 Security Notes

Sensitive information has not been included in this repository.

The following information is intentionally excluded:

* SSH private keys
* AWS access keys
* Passwords
* Actual sensitive IP addresses
* AWS account identifiers
* Other credentials or secrets

---

# 👨‍💻 Project Purpose

This project was created as a hands-on learning project to develop practical skills required for **Cloud Support Engineer / Cloud Support Associate** roles.

It focuses on both **cloud infrastructure deployment and real-world troubleshooting** rather than only theoretical knowledge.
