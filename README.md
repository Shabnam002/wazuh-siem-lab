# Wazuh SIEM Home Lab

A hands-on Security Information and Event Management (SIEM) lab built using Wazuh, deployed on a Kali Linux VM, demonstrating real-time threat detection capabilities.

## Overview

This project simulates a mini SOC (Security Operations Center) environment. Wazuh was installed in all-in-one mode (manager + indexer + dashboard) and configured to detect security events in real time, including brute-force login attempts and unauthorized file modifications.

## Architecture

- **Host:** Windows (VirtualBox)
- **Guest VM:** Kali Linux (6GB RAM, 2 CPU cores, 60GB disk)
- **SIEM:** Wazuh 4.9.2 (Manager, Indexer, Dashboard — single-node deployment)

## What Was Implemented

### 1. SSH Brute-Force Detection
- Installed and configured OpenSSH server on the monitored host
- Simulated failed login attempts to trigger authentication failure alerts
- Verified successful login tracking alongside failure detection
- Alerts visible in the **Threat Hunting** dashboard, categorized by rule severity level

### 2. File Integrity Monitoring (FIM)
- Enabled real-time monitoring on `/etc`, `/usr/bin`, and `/usr/sbin` directories
- Modified a test file (`/etc/test-fim-file.txt`) to simulate unauthorized change
- Wazuh detected the modification in real time via checksum comparison
- Alert automatically mapped to compliance frameworks: PCI-DSS, GDPR, HIPAA, NIST 800-53

## Key Configuration Change

Enabled real-time FIM by modifying `ossec.conf`:
```xml
<directories realtime="yes">/etc,/usr/bin,/usr/sbin</directories>
```

## Skills Demonstrated

- SIEM deployment and configuration (Wazuh)
- Linux system administration (VM resource management, disk/partition resizing)
- Log analysis and alert triage
- Understanding of detection rules and severity scoring
- Compliance framework mapping (PCI-DSS, GDPR, HIPAA)
- Troubleshooting (hardware requirements, real-time monitoring config)

## Screenshots
### Dashboard Overview
-[Overview](Screenshot_2026-07-21_13_10_15.png)
### SSH Brute-Force Detection — Threat Hunting
-[Threat Hunting](Screenshot_2026-07-21_14_01_16.png)
### File Integrity Monitoring — Detected Change
-[FIM Alert](Screenshot_2026-07-21_14_01_39.png)

## Author

Shabnam Sharma
