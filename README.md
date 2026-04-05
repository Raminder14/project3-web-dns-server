# Project 3 - Web & DNS Server

## Overview
Production-grade Web & DNS Server deployment on Ubuntu 22.04 VPS
using Apache, BIND DNS, and SSL/TLS certificates.

## Live Website
🌐 [https://sabar25.in](https://sabar25.in)

## Environment
- **Control Node:** Linux Mint (Local Machine)
- **Managed Node:** Ubuntu 22.04.5 LTS VPS (159.13.46.139)
- **Domain:** sabar25.in (Hostinger)

## What Was Done

### 1. Apache Web Server
- Installed and configured Apache2
- Created Virtual Host for sabar25.in
- Configured custom website
- Enabled Apache through UFW firewall

### 2. DNS Configuration
- Configured BIND DNS Server
- Created DNS zone file for sabar25.in
- Added A records for domain and subdomains
- Tested DNS resolution with dig

### 3. SSL/TLS Certificate
- Installed Certbot (Let's Encrypt)
- Obtained free SSL certificate
- Enabled HTTPS on sabar25.in
- Configured auto-renewal

## Screenshots
### Website Live
![Website](screenshots/website-live.png)

### SSL Certificate
![SSL](screenshots/ssl-certificate.png)

### DNS Resolution
![DNS](screenshots/dns-resolution.png)

### Apache Status
![Apache](screenshots/apache-status.png)

### BIND Status
![BIND](screenshots/bind-status.png)

## Technologies Used
- Apache2
- BIND DNS (named)
- Let's Encrypt (Certbot)
- UFW Firewall
- Ansible (for automation)

## Skills Demonstrated
- Web Server Configuration
- Virtual Host Setup
- DNS Zone Configuration
- SSL/TLS Certificate Management
- Firewall Management
- Domain Management

## Contact
- 📧 Email: raminderjitsingh59@gmail.com
- 💼 LinkedIn: [Raminderjeet Dhillon](https://www.linkedin.com/in/raminderjeet-dhillon-220445136/)
- 🐙 GitHub: [Raminder14](https://github.com/Raminder14)
