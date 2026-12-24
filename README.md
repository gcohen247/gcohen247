# Hi, I'm Gabriel 👋

<a href="https://www.linkedin.com/in/gabriel-cohen-247gc/">
  <img src="https://img.shields.io/badge/-LinkedIn-0072B1?&style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

I'm an IT professional with approximately two years of experience in enterprise technical support, system administration, networking, and troubleshooting.

Currently working as an **IT Support Analyst at Deloitte**, I support enterprise systems across Windows, macOS, and Linux environments. My experience includes troubleshooting authentication issues, managing access restrictions, supporting endpoint security, and resolving hardware, software, and network problems.

Outside of work, I maintain a home lab where I develop practical skills in Linux administration, network security, encryption, remote authentication, and cybersecurity fundamentals.

## Objective

I'm transitioning from IT support into cybersecurity, with a particular interest in **Security Operations (SOC)** and **Identity and Access Management (IAM)**.

My goal is to apply my enterprise IT experience and hands-on technical skills to a dedicated security role focused on threat detection, incident investigation, identity security, and protecting enterprise systems.

I'm currently preparing for the **CompTIA Security+ certification** while continuing to expand my cybersecurity knowledge through hands-on projects.

## Skills

| Skill | Associated Project |
|-----------------------------------------------|----------------------------|
| Network Reconnaissance & Service Enumeration | [Network Security Assessment](projects/network-service-enumeration/README.md) |
| Linux Security & System Administration | [Encrypted Ubuntu Server](projects/ubuntu-encrypted-boot/README.md) |
| Encryption & SSH Key Authentication | [Secure Remote Server Access](projects/ubuntu-encrypted-boot/README.md) |
| DNS Security & Network Filtering | [Pi-hole DNS Security](projects/pihole-dns-security/README.md) |
| Endpoint Investigation & Troubleshooting | [Windows Endpoint Investigation](projects/windows-endpoint-policy/README.md) |
| Network Diagnostics & TCP/IP Troubleshooting | [Network Diagnostics](projects/network-diagnostics/README.md) |
| Containerization & Self-Hosted Infrastructure | [Docker & Self-Hosted Services](projects/self-hosted-services/README.md) |

## Tools

### Network & Security Analysis

<div>
  <img src="https://img.shields.io/badge/-Nmap-4682B4?&style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/-Kali_Linux-557C94?&style=for-the-badge&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/-TCP%2FIP-4A5568?&style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/-DNS-00599C?&style=for-the-badge&logoColor=white" />
</div>

### Identity & Access Management

<div>
  <img src="https://img.shields.io/badge/-Active_Directory-0078D4?&style=for-the-badge&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/-Microsoft_Azure-0078D4?&style=for-the-badge&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/-SSH_Authentication-4D4D4D?&style=for-the-badge&logo=openssh&logoColor=white" />
</div>

### Endpoint & Operating Systems

<div>
  <img src="https://img.shields.io/badge/-Windows_11-0078D4?&style=for-the-badge&logo=windows11&logoColor=white" />
  <img src="https://img.shields.io/badge/-Ubuntu-E95420?&style=for-the-badge&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/-Linux-FCC624?&style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/-macOS-000000?&style=for-the-badge&logo=apple&logoColor=white" />
  <img src="https://img.shields.io/badge/-Process_Monitor-0078D7?&style=for-the-badge&logoColor=white" />
</div>

### Infrastructure & Virtualization

<div>
  <img src="https://img.shields.io/badge/-Docker-2496ED?&style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/-VMware-607078?&style=for-the-badge&logo=vmware&logoColor=white" />
  <img src="https://img.shields.io/badge/-Pi--hole-96060C?&style=for-the-badge&logo=pihole&logoColor=white" />
  <img src="https://img.shields.io/badge/-CasaOS-1E90FF?&style=for-the-badge&logoColor=white" />
</div>

## Certifications

**CompTIA Security+ (SY0-701)** — Exam scheduled February 1, 2027

<div>
  <img src="https://img.shields.io/badge/-Security%2B_Exam_Scheduled-CC0000?&style=for-the-badge&logo=comptia&logoColor=white" />
</div>

## Projects

### 🔐 [Encrypted Ubuntu Server & Remote SSH Authentication](projects/ubuntu-encrypted-boot/README.md)

Built a Linux home server using repurposed hardware and implemented full-disk encryption with remote SSH-based unlocking.

- Installed and configured Ubuntu Server.
- Implemented LUKS disk encryption.
- Configured SSH public-key authentication using Ed25519.
- Deployed Dropbear SSH for remote unlocking during system startup.
- Configured early-boot networking and necessary drivers.
- Troubleshot authentication and networking issues.

**Technologies:** Ubuntu Server, LUKS, SSH, Dropbear, Ed25519

### 🔎 [Network Reconnaissance & Service Enumeration](projects/network-service-enumeration/README.md)

Investigated an unidentified device on my local network to identify exposed services and assess potential security concerns.

- Performed network scanning using Nmap.
- Identified exposed TCP ports and running services.
- Investigated an unencrypted Telnet service.
- Analyzed service banners and device characteristics.
- Researched potential security implications of exposed network services.

**Technologies:** Kali Linux, Nmap, TCP/IP, Telnet, RTSP

### 🖥️ [Windows Endpoint Policy Investigation](projects/windows-endpoint-policy/README.md)

Investigated an unexpected application restriction on a Windows computer and traced the problem to a restrictive system policy.

- Analyzed application behavior using Sysinternals Process Monitor.
- Investigated Windows process activity and system restrictions.
- Identified a restrictive Windows Registry policy.
- Tested configuration changes to determine the root cause.
- Restored normal application functionality.

**Technologies:** Windows, Sysinternals Process Monitor, Windows Registry

### 🌐 [Pi-hole DNS Security & Filtering](projects/pihole-dns-security/README.md)

Deployed and configured a DNS filtering solution on a self-hosted Ubuntu Server.

- Installed and configured Pi-hole.
- Investigated a DNS port 53 conflict.
- Resolved interference from systemd-resolved.
- Tested DNS resolution and domain filtering using nslookup.
- Verified successful blocking of unwanted domains.

**Technologies:** Ubuntu Server, Pi-hole, DNS, systemd-resolved

### 🐳 [Docker & Self-Hosted Infrastructure](projects/self-hosted-services/README.md)

Deployed and administered self-hosted services in a Linux environment.

- Installed and configured Docker-based applications.
- Worked with container management tools.
- Deployed services including Immich and CasaOS.
- Configured administrative interfaces and network connectivity.
- Troubleshot application deployment and service accessibility.

**Technologies:** Docker, Docker Compose, CasaOS, Portainer, Cockpit, Immich

### 📡 [Network Performance & Connectivity Investigation](projects/network-diagnostics/README.md)

Investigated intermittent network latency affecting online application performance.

- Performed network connectivity and latency testing.
- Compared Wi-Fi and Ethernet performance.
- Investigated network adapter settings.
- Modified network power-management configurations.
- Analyzed connectivity results to isolate possible causes.

**Technologies:** Windows, TCP/IP, Wi-Fi, Ethernet, Ping

---

## Currently Learning

- Security Information and Event Management (SIEM)
- Security Log Analysis
- Security Operations & Incident Response
- Endpoint Detection & Response (EDR)
- Microsoft Sentinel & KQL
- Identity & Access Management (IAM)
- Security Monitoring & Threat Detection

## Connect With Me

<a href="https://www.linkedin.com/in/gabriel-cohen-247gc/">
  <img src="https://img.shields.io/badge/-LinkedIn-0072B1?&style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
