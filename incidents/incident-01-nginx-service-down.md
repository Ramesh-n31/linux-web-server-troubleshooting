# Incident 01 — Nginx Web Server Down

## Incident Summary

The Nginx web server became unavailable, causing the hosted website to become inaccessible.

## Environment

- Cloud Provider: AWS
- Service: Amazon EC2
- Operating System: Ubuntu Linux
- Web Server: Nginx
- Protocol: HTTP
- Port: 80

## Symptoms

The website was initially accessible through the EC2 public IP.

After the incident occurred, the website became unavailable.

## Investigation

### 1. Checked Nginx service status

```bash
systemctl status nginx

```
The service was found to be inactive.
```
### 2. Checked service logs

```bash
sudo journalctl -u nginx --no-pager -n 20

```
The logs were reviewed to identify the service state and recent events.
```
### 3. Verified local connectivity

```bash
curl localhost
```
The HTTP service was unavailable while Nginx was stopped.

Root Cause

The Nginx service had been stopped, causing the web server to become unavailable.

Resolution

Started the Nginx service:

```
bash
sudo systemctl start nginx
```
Verified the service:
```
bash
systemctl status nginx
```
The service returned to:
```
bash
Active: active (running)
```
Verification

Tested the web server locally:
```
bash
curl localhost
```
The Nginx HTML response was returned successfully.

The website was also verified through the EC2 public IP.

# Skills Demonstrated
- AWS EC2
- Linux troubleshooting
- Nginx
- systemd
- Service management
- Log analysis
- HTTP troubleshooting
- Incident investigation
- Root-cause analysis
- Service recovery


