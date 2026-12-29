# 03 - Windows endpoint

Date: 2026-12-06

## Goal
Create a Windows 11 VM to act as the monitored endpoint and attack target, connected to the 
lab network with a static IP.

## VM specification
| Item | Value |
|---|---|
| Name | win11-endpoint |
| OS | Windows 11 Enterprise Evaluation (90 days) |
| Firmware | UEFI + Secure Boot + virtual TPM (Only TPM files encrypted) |
| vCPU / RAM / Disk | 4 / 6 GB / 60 GB (thin, single file) |
| Adapter `NAT` (Ethernet0) | DHCP (192.168.110.x) |
| Adapter `Lab` (Ethernet1) | Static `192.168.56.20/24`, no gateway |
| Account | Local account `labuser` |
| Extras | VMware Tools (shared clipboard, drivers) |

## Design decisions 
| Decision | Reason |
|---|---|
| Windows 11 Enterprise | Most common corporate endpoint and the main target in real attacks. Windows 10 is out of support. Enterprise has the auditing and security features used in companies |
| Evaluation licence | Free and legal. The endpoint is disposable anyway, and a rebuild after 90 days is a test of the setup script (planned) |
| UEFI, Secure Boot, TPM | Required by Windows 11 and standard in corporate environments |
| 6 GB RAM, 4 vCPU | Enough for Windows + agent + Sysmon + test tools within the host RAM budget |
| Local account (Domain join instead) | Keeps personal Microsoft account out of the lab |
| Privacy options disabled | Less background noise in the logs |
| English OS, Polish keyboard and region | Event names, errors and docs are in English |
| Static IP via PowerShell | Reproducible; the same commands will go into a setup script |

## Steps
1. Downloaded Windows 11 Enterprise Evaluation ISO (64-bit, English) from the
   Microsoft Evaluation Center.
2. Created the VM (Custom wizard, "install OS later"), with NAT + VMnet1
   adapters, printer removed.
3. Installed Windows; skipped updates during setup.
4. OOBE: Set up for work or school → Sign-in options → Domain join instead
   → local account `labuser`.
5. Installed VMware Tools and rebooted.
6. Configured networking in an elevated PowerShell:
   ```powershell
   Get-NetIPConfiguration | Select-Object InterfaceAlias, IPv4Address
   Rename-NetAdapter -Name "Ethernet0" -NewName "NAT"
   Rename-NetAdapter -Name "Ethernet1" -NewName "LAB"
   New-NetIPAddress -InterfaceAlias "LAB" -IPAddress 192.168.56.20 -PrefixLength 24
   ```
   The host-only adapter was identified by its APIPA address (`169.254.x.x`),
   because DHCP is disabled on VMnet1.

![Windows VM hardware summary](../screenshots/03-vm-hardware.png)

## Verification
```powershell
Test-NetConnection 192.168.56.10 -Port 1514   # agent events
Test-NetConnection 192.168.56.10 -Port 1515   # agent enrollment
```
Both returned `TcpTestSucceeded : True`, with `InterfaceAlias : LAB` and
`SourceAddress : 192.168.56.20`, so traffic uses the lab network.

![Port test from the Windows endpoint to Wazuh on 1514 and 1515](../screenshots/03-windows-port-test.png)

## Problems and fixes
_None so far._

## Next steps
- Windows Update, then snapshot
- Install the Wazuh agent and register it with the manager
- Install Sysmon with a community configuration

## Snapshots
| Name | State |
|---|---|
| `win11-clean-static-ip` | Windows installed, VMware Tools, static IP, no agent |