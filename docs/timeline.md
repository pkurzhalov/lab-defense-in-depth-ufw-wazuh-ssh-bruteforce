# Lab Timeline

## Phase 1 – Baseline Exposure
- Verified UFW inactive
- Confirmed SSH (22/tcp) open via Nmap
- Simulated brute-force attack with Hydra
- Observed authentication failures in auth.log
- Confirmed Wazuh SIEM alerts triggered

## Phase 2 – Mitigation Implementation
- Enabled UFW
- Set default deny incoming
- Allowed SSH only from SOC (192.168.110.161)
- Allowed SSH from management host (192.168.110.1)

## Phase 3 – Validation
- Verified port 22 filtered from attacker
- Confirmed Hydra connection refused / timeout
- Confirmed SOC SSH access still functional
- Confirmed reduction in authentication failure events
