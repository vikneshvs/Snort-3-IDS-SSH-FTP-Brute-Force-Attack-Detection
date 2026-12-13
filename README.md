# Snort 3 IDS: SSH & FTP Brute-Force Detection

![Project](./Brute-Force Detection Workflow Infographic.png)

A hands-on network security project implementing **Snort 3** on **Ubuntu Server 24.04 LTS** to monitor SSH and FTP service traffic and generate alerts for repeated connection attempts associated with brute-force activity.

> **Lab use only:** Run attack simulations only against systems you own or have explicit permission to test. Do not use this configuration on production systems without reviewing and adapting it.

## Project overview

This project demonstrates how a network-based Intrusion Detection System (IDS) can provide visibility into repeated connection attempts against remote-access and file-transfer services. Snort inspects network traffic using custom rules and writes alerts for security investigation.

### Objectives

- Install and configure Snort 3 on Ubuntu Server.
- Deploy OpenSSH and VSFTPD services in a controlled lab.
- Create custom Snort rules for SSH and FTP connection-attempt patterns.
- Generate controlled test traffic using THC-Hydra in an isolated, authorized lab.
- Review alerts and logs to support investigation.

## Lab environment

| Component | Used in the project |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| IDS | Snort 3 |
| Remote administration | OpenSSH |
| File transfer | VSFTPD |
| Test traffic generator | THC-Hydra |
| Network utility | Nmap |
| Example interface | `enp0s3` |

Hardware baseline described in the report: Intel Core i5, 8 GB RAM, 50 GB storage, and a network adapter.

## Architecture

![Snort IDS architecture](/architecture.png)

## Detection workflow

![Detection workflow](./detection-workflow.png)

1. A client initiates repeated connections to the lab SSH or FTP service.
2. Snort monitors the selected network interface.
3. The local rules evaluate packet direction, TCP flags, and source-based connection frequency.
4. Matching traffic produces an IDS alert.
5. The analyst reviews alert records and correlates them with service authentication logs.

## Repository contents

- `rules/local.rules` — example local Snort rules.
- `config/snort.lua.example` — minimal example showing where to include local rules and enable fast alerts.
- `config/sshd_config.example` — SSH port configuration example.
- `config/vsftpd.conf.example` — relevant FTP lab settings from the report.
- `docs/installation-guide.md` — setup and validation notes.
- `docs/detection-explanation.md` — what the rules detect and their limitations.
- `docs/project-report.pdf` — original project report.
- `resources/references.md` — official documentation and project references.
- `results/sample-alerts.log` — illustrative alert format, not captured evidence.

## Quick setup outline

Install the required services and Snort 3 using the official Snort installation guide. The original report builds Snort 3 and DAQ from source.

```bash
sudo apt update
sudo apt install openssh-server vsftpd nmap -y
```

Configure Snort to load the local rules in `rules/local.rules`. Review `docs/installation-guide.md` before running Snort.

Example Snort invocation (adjust interface and paths for your machine):

```bash
sudo snort -c /usr/local/etc/snort/snort.lua \
  -R /usr/local/etc/snort/rules/local.rules \
  -i enp0s3 -A alert_fast
```

Check the Snort command-line options supported by your installed build with:

```bash
snort --help
```

## Important configuration notes

1. **Keep the SSH port consistent.** The report's configuration section uses port `2222`, while its observed-results section mentions port `2026`. Choose one port for your lab and update `sshd_config`, the Snort rule, firewall rules, test commands, and documentation to match.
2. **The sample rules detect connection patterns, not proven failed logins.** The SSH and FTP examples use TCP SYN observations and a source-based threshold. They do not inspect whether a username/password was rejected.
3. **SSH is encrypted.** Snort cannot inspect SSH credentials in transit. Detection is based on observable connection behaviour.
4. **FTP control traffic is generally unencrypted unless protected by TLS.** Do not expose a test FTP service to the public internet. Prefer a private, isolated lab.
5. Validate rule syntax against your installed Snort 3 version before relying on alerts.

## Testing safely

Use a separate test machine on an isolated lab network. Generate a small number of controlled connection attempts only against your own test server. If using Hydra, use a dedicated test account and a small test wordlist. Never test public IP addresses or third-party systems without written authorization.

## Evidence to add

Replace the illustrative files or placeholders with your own genuine lab evidence:

- Snort startup and configuration-validation output.
- Snort alert output showing the custom rule message and SID.
- SSH and FTP service status.
- Test topology or VM network settings.
- Relevant timestamps and sanitized source/destination IP addresses.

Do not upload passwords, private keys, real user data, public IPs that should remain private, or unredacted authentication logs.

## Results

The submitted report states that Snort generated alerts for repeated SSH and FTP connection attempts and recorded event details for analysis. Add screenshots and sanitized logs from your own environment to substantiate the results in this repository.

## Limitations

- Snort in IDS mode alerts; it does not automatically block traffic.
- Threshold rules can produce false positives.
- High traffic volumes can increase resource usage.
- Rule quality and tuning affect detection accuracy.
- Encrypted SSH limits payload inspection; this project uses connection-pattern indicators.

## Skills demonstrated

Snort 3 installation, Linux service configuration, custom IDS rule writing, packet monitoring, alert analysis, network security testing, and basic incident-investigation documentation.

## References


# Project References

## 1. Snort IDS
- Snort 3 Official Documentation:
  https://docs.snort.org/
- Snort 3 Installation Guide:
  https://docs.snort.org/start/installation
- Snort 3 Rule Writing Guide:
  https://docs.snort.org/rules/
- Snort Detection Filter:
  https://docs.snort.org/rules/options/post/detection_filter
- Snort Official Downloads:
  https://www.snort.org/downloads

## 2. SSH Configuration
- Ubuntu OpenSSH Server Documentation:
  https://ubuntu.com/server/docs/service-openssh/
- OpenSSH Manual:
  https://man.openbsd.org/sshd_config

## 3. FTP Configuration
- Ubuntu FTP Server Documentation:
  https://ubuntu.com/server/docs/service-ftp/
- vsftpd Configuration Manual:
  https://manpages.ubuntu.com/manpages/noble/man5/vsftpd.conf.5.html

## 4. Brute-Force Attack Research
- MITRE ATT&CK - Brute Force (T1110):
  https://attack.mitre.org/techniques/T1110/
- MITRE ATT&CK - Password Guessing (T1110.001):
  https://attack.mitre.org/techniques/T1110/001/

## 5. Testing Tools
- THC Hydra Official GitHub Repository:
  https://github.com/vanhauser-thc/thc-hydra

## 6. Operating System
- Ubuntu Server Documentation:
  https://ubuntu.com/server/docs

---
These references were consulted for understanding Snort IDS,
custom detection rules, SSH and FTP configuration,
brute-force attack techniques, and authorized lab testing.

## Author

**Viknesh V S**

Cybersecurity | Network Security Monitoring | IDS | Threat Detection
