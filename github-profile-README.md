# Cybersecurity Portfolio | SOC & Identity Security

**IT Support Analyst | Linux & Windows | Networking | Security+ Candidate**

I am an IT support professional with approximately two years of experience supporting enterprise systems, user access, authentication troubleshooting, endpoints, and networks. I am working toward an initial role in **Security Operations (SOC)** or **Identity and Access Management (IAM)**.

This portfolio documents practical projects I completed using my own equipment and guided troubleshooting. I describe what I actually tested and distinguish completed results from future improvements.

**Certification:** CompTIA Security+ (SY0-701) — exam scheduled February 1, 2027. *Not yet certified.*

## Featured hands-on projects

| Project | What I demonstrated | Relevance | Status |
|---|---|---|---|
| [Encrypted Ubuntu Server & Remote LUKS Unlock](projects/ubuntu-encrypted-boot/README.md) | Linux deployment, LUKS disk encryption, SSH keys, Dropbear in initramfs, early-boot network troubleshooting | IAM / SecOps | Successfully demonstrated; later key-maintenance issue |
| [Network Service Enumeration & Telnet Exposure](projects/network-service-enumeration/README.md) | Nmap service/version detection, protocol analysis, insecure-service identification | SOC | Completed reconnaissance; device identity unconfirmed |
| [Windows Endpoint Policy Investigation](projects/windows-endpoint-policy/README.md) | Process Monitor investigation, registry policy root-cause analysis, resolution testing | SOC / Endpoint Security | Resolved in testing |
| [Pi-hole DNS Filtering & Port 53 Troubleshooting](projects/pihole-dns-security/README.md) | DNS infrastructure, service-conflict resolution, DNS blocking verification | SOC / Network Security | Local DNS blocking verified |
| [Docker & Self-Hosted Services](projects/self-hosted-services/README.md) | Docker Compose, containerized services, local administrative interfaces and accounts | SecOps / IAM-adjacent | Deployed and accessed; hardening not claimed |
| [Wi-Fi vs Ethernet Network Diagnostics](projects/network-diagnostics/README.md) | Network baselining, ping latency measurements, wireless configuration troubleshooting | SOC / IT Operations | Troubleshooting completed |

## Technical experience demonstrated in these labs

**Linux and infrastructure:** Ubuntu Server, LUKS, SSH/Ed25519, Dropbear, BusyBox, initramfs, USB-Ethernet drivers, Docker, Docker Compose, CasaOS, Cockpit, Portainer.

**Network and security analysis:** Nmap, service enumeration, TCP/IP, DNS, DHCP, Telnet exposure, troubleshooting with `ping`, `nslookup`, and client/server testing.

**Windows troubleshooting:** Sysinternals Process Monitor, Windows registry policy inspection, endpoint restriction diagnosis.

**Identity and access concepts:** SSH public-key authentication, privileged access during encrypted boot, local application account administration. *These labs are not equivalent to an enterprise IAM deployment.*

## Career direction

I am currently preparing for Security+ and building toward hands-on security monitoring and identity-security work. **Not yet completed:** SIEM alert investigation, EDR incident response, Windows/Entra identity governance lab, KQL detection engineering, and Wireshark analysis. Those will be added only after I complete and verify them.

## How I document projects

Each repository explains: **objective → environment → actions taken → observed evidence → troubleshooting → security relevance → limitations**.

> All work shown is from my own devices and authorized local-network testing. Public documentation omits passwords, private keys, personal files, corporate data, and identifying network details. Any missing screenshots or raw logs are clearly marked as evidence to add, not fabricated.
