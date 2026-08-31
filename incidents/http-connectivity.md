# Incident: HTTP Connectivity Issue

## Problem

The Nginx web server was running successfully on the AWS EC2 instance, but the website could not be accessed from a web browser using the EC2 public IP address.

## Environment

- AWS EC2
- Ubuntu Linux
- Nginx
- AWS Security Groups
- HTTP/TCP
- Port 80

## Symptoms

The website could not be loaded from:

```text
http://<EC2-PUBLIC-IP>
