🔐 Linux Server Hardening Project – SSH Security & Fail2ban
📌 Project Overview

This project demonstrates a practical implementation of Linux server hardening focused on securing SSH access and mitigating brute-force attacks using key-based authentication and Fail2ban.
The lab was built on Ubuntu Server 22.04 running in VirtualBox, simulating a realistic on-prem / cloud VM environment.

🏗️ Environment Setup

OS: Ubuntu Server 22.04 LTS

Hypervisor: VirtualBox

Network Configuration:

Adapter 1: NAT (Outbound access)

Adapter 2: Host-Only Adapter (Secure management access)

Access Method: SSH (key-based)

🔒 Security Hardening Phases
Phase 1 – Network & Access Validation

Dual network interface configuration (NAT + Host-only)

Verified routing and IP assignment

Ensured SSH accessibility only from trusted host network

Phase 2 – SSH Access Control

Disabled root login (PermitRootLogin no)

Restricted SSH access using AllowUsers

Validated SSH service listening on intended interface only

Phase 3 – SSH Authentication Hardening & Protection
Step 1: SSH Key-Based Authentication

Generated SSH key pair on host

Configured authorized_keys on server

Validated key permissions and ownership

Step 2: Disable Password-Based SSH Login

Disabled password authentication directives

Enforced key-only authentication using:

AuthenticationMethods publickey


Ensured PAM remained enabled for sudo functionality

Performed negative testing to confirm password login failure

Step 3: Brute-Force Protection with Fail2ban

Installed and configured Fail2ban

Enabled SSH jail with systemd backend

Configured retry thresholds and ban duration

Validated service health and logging behavior

🛡️ Security Controls Implemented

Key-based SSH authentication

Password-based SSH login effectively disabled

Root SSH access blocked

User-based SSH access restriction

Brute-force detection and automatic IP banning

Enhanced SSH audit logging

📊 Validation & Monitoring

SSH authentication logs verified via journalctl

Fail2ban service and jail status validated

Manual ban/unban tested safely

🎯 Learning Outcomes

Practical Linux server hardening

Understanding SSH ↔ PAM interaction

Defense-in-depth approach for remote access security

Log-based detection and automated response

Security-focused system administration mindset

🚀 Next Improvements (Planned)

UFW firewall hardening

SSH access restriction by IP

Log forwarding to Wazuh / SIEM

Mapping controls to MITRE ATT&CK & CIS Benchmarks
