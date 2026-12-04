# Wazuh-HomeLab

## Goal
A home lab for a blue team career path (SOC analyst / security engineer).
Outcome: a working Wazuh deployment collecting Windows + Sysmon logs,
custom detections mapped to MITRE ATT&CK, documentation and screenshots.

## Architecture (plan)
- One laptop (32 GB RAM) as the host; everything runs in VMs
- Wazuh VM (all-in-one: manager + indexer + dashboard): 4 vCPU / 8 GB RAM / 50 GB disk, installed
with `wazuh-install.sh -a`
- Windows VM (endpoint): Wazuh agent + Sysmon, 4-6 GB RAM, used as the test target
- Optional Linux VM as an "attacker" or second endpoint
- Network: host-only network (e.g. 192.168.56.0/24) between the VMs plus NAT for downloading packages; static IPs
- Take a snapshot before every experiment

## Approach
- Built step by step, with every step documented in `docs/` (dated, with screenshots)
- No secrets in the repo: `.gitignore` + `*.example` config files

## Repository structure

```
Wazuh-HomeLab/
├── README.md          # Project overview, architecture, results
├── .gitignore         # Keeps secrets and local files out of the repo
├── docs/              # Step-by-step notes of what was actually done (dated)
├── detections/        # Custom Wazuh rules/decoders mapped to MITRE ATT&CK
├── scripts/           # Helper scripts (setup, attack simulation, checks)
├── configs/           # Sanitized config files (*.example, no secrets)
└── screenshots/       # Dashboard and alert screenshots
```