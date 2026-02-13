## Victim (web01) commands

Baseline (no firewall):
sudo ufw status

Observe authentication failures:
sudo tail -n 30 /var/log/auth.log

Enable firewall:
sudo ufw enable

Set default deny:
sudo ufw default deny incoming

Allow SSH only from SOC and management host:
sudo ufw allow from 192.168.110.161 to any port 22 proto tcp
sudo ufw allow from 192.168.110.1 to any port 22 proto tcp

Verify policy:
sudo ufw status verbose
sudo ufw status numbered
