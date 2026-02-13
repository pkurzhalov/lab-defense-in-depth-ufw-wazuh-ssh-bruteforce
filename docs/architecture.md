# Lab Architecture

## Network Overview

All systems are located within the same subnet: 192.168.110.0/24

- Attacker (Kali)        → 192.168.110.101
- Victim (web01)         → 192.168.110.100
- SOC / Wazuh (soc01)    → 192.168.110.161
- Host / Management      → 192.168.110.1

## Logical Flow (Before Mitigation)

Kali (192.168.110.101)
        |
        v
SSH Service (web01:22)
        |
        v
Authentication Logs (/var/log/auth.log)
        |
        v
Wazuh SIEM Detection (soc01)

Result:
- SSH reachable from attacker
- Brute-force attempts logged
- SIEM alerts triggered

## Logical Flow (After Mitigation)

Firewall Policy (UFW on web01):
- Default deny incoming
- Allow SSH from 192.168.110.161 (SOC)
- Allow SSH from 192.168.110.1 (Host / Management)

Traffic Flow:

Kali (192.168.110.101)
        |
        v
UFW Firewall (default deny)
        |
      BLOCKED

SOC (192.168.110.161)
        |
        v
SSH Service (Allowed)

Host / Management (192.168.110.1)
        |
        v
SSH Service (Allowed)

## Security Controls Implemented

- Host-based firewall (UFW)
- Default deny incoming policy
- Explicit allowlist (SOC + Management host)
- Centralized log monitoring (Wazuh SIEM)
- Network-level attack surface reduction

## Key Security Concept

Even within the same subnet, hosts are not implicitly trusted.
Access is enforced via explicit allow rules, implementing micro-segmentation.
