# Linux Web Server Deployment & Troubleshooting

## Overview

A hands-on Linux server project focused on web server deployment,
network configuration, system administration, and troubleshooting
common infrastructure issues.

## Technologies

- Ubuntu Linux
- Nginx
- SSH
- UFW Firewall
- TCP/IP
- HTTP
- Bash
- OCI Compute

## Project Architecture

Internet
   |
   v
OCI Compute Instance
   |
   +-- Ubuntu Linux
   |
   +-- UFW Firewall
   |
   +-- Nginx Web Server
   |
   +-- Static Website

## Implementation

1. Created an Ubuntu Linux Compute instance.
2. Connected to the server using SSH.
3. Updated the Linux system packages.
4. Installed and configured Nginx.
5. Hosted a custom static website.
6. Configured firewall rules using UFW.
7. Tested network connectivity and HTTP access.
8. Simulated common infrastructure failures.
9. Diagnosed and resolved the failures using Linux commands.

## Troubleshooting Scenarios

### 1. Nginx Service Failure

Simulated an unavailable website by stopping the Nginx service.

Commands used:

```bash
sudo systemctl status nginx
sudo journalctl -u nginx
sudo systemctl start nginx
