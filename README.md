# Detection Labs

Small hands-on labs about detecting suspicious activity, each in its own folder with a README that has the steps, screenshots, and what the lab does not catch. Everything ran on my own machines or VMs.

| Lab | What it covers |
|---|---|
| [SSH Brute-Force Detector](SSH-Bruteforce-Detector/) | Running an SSH brute-force against my own Kali VM with Hydra, finding the failed logins in the journal, and flagging the attacker with a Python script. Includes a sample auth log to show what the script catches and misses |
| [Suricata IDS Lab](Suricata-IDS-Lab/) | Capturing my own ping and Nmap traffic, running it through Suricata offline, and writing a simple custom ICMP rule |
| [File Integrity Monitor](File-Integrity-Monitor/) | A Python script that saves SHA-256 hashes of a folder and reports files that were added, changed, or deleted |

Related projects in their own repos: [Wazuh SIEM Lab](https://github.com/AidenPalladino/wazuh-siem-lab) (the same SSH brute-force, caught by a full SIEM) and [Phishing Email Analyzer](https://github.com/AidenPalladino/phishing-analyzer).
