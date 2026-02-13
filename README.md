# Defense in Depth: Blocking SSH Brute Force with UFW + Wazuh

## Objective
Demonstrate how layered controls (host firewall + SIEM monitoring) reduce attack surface and stop an SSH brute-force attempt.

## Lab Environment
- Victim (Ubuntu): `web01` — `192.168.110.100`
- Attacker (Kali): `kali` — `192.168.110.101`
- SOC / SIEM (Wazuh): `soc01` — `192.168.110.161`

## Scenario Summary
**Phase 1 (Baseline):**
- SSH (22/tcp) is reachable from attacker.
- Brute-force attempts generate authentication failures in `/var/log/auth.log`.
- Wazuh detects SSH authentication failures / brute-force behavior.

**Phase 2 (Mitigation):**
- Enable UFW with default deny incoming.
- Allow SSH **only** from SOC server (`192.168.110.161`) and management host (`192.168.110.1`).
- Attacker can no longer reach SSH (port becomes filtered).
- Brute-force attempts fail at the network layer and do not reach `sshd`.

## Evidence
See: `evidence/screenshots/`

Key highlights:
- Baseline: SSH reachable, failed password attempts logged.
- Detection: Wazuh alerts triggered.
- Mitigation: UFW policy enforced (deny by default, allow only SOC).
- After: Nmap shows filtered, Hydra times out, SOC SSH still succeeds.

## Commands Used (high level)
### Attacker (Kali)
- `nmap -sS -p 22 192.168.110.100`
- `hydra -l analyst -P passwords.txt -t 4 ssh://192.168.110.100`

### Victim (web01)
- `sudo tail -n 30 /var/log/auth.log`
- `sudo ufw enable`
- `sudo ufw default deny incoming`
- `sudo ufw allow from 192.168.110.161 to any port 22 proto tcp`
- `sudo ufw allow from 192.168.110.1 to any port 22 proto tcp`
- `sudo ufw status verbose`

## Security Concepts Demonstrated
- Defense in depth (prevention + detection)
- Attack surface reduction
- Micro-segmentation within the same subnet via explicit firewall policy
- Reduced alert fatigue by blocking malicious traffic before authentication

## MITRE ATT&CK
- **T1110** — Brute Force
