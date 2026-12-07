# 01 - Host and lab network

Date: 2026-12-07

## Goal
Prepare the host and an isolated virtual network for the lab, so that all VMs
can talk to each other without exposing lab traffic to the home network.

## Host
| Item | Value |
|---|---|
| OS | Windows 11 Pro |
| CPU | AMD Ryzen AI 7 PRO 350 (8 cores / 16 threads) |
| RAM | 32 GB installed (~23.6 GB visible to Windows, the rest is reserved for the integrated GPU) |
| Disk | 1 TB NVMe SSD |
| Hypervisor | VMware Workstation 17.6.4 |
| Virtualization in firmware | Enabled |

## Network design
| VMware network | Type | Subnet | DHCP | Purpose |
|---|---|---|---|---|
| VMnet1 | Host-only | 192.168.56.0/24 | Disabled | Lab traffic (agents → Wazuh, attacker → endpoint, host → dashboard) |
| VMnet8 | NAT | 192.168.110.0/24 | Enabled | Internet access for package downloads and updates only |

# 01 – Host and lab network

Date: 2026-12-05

## Goal
Prepare the host and an isolated virtual network for the lab, so that all VMs
can talk to each other without exposing lab traffic to the home network.

## Host
| Item | Value |
|---|---|
| OS | Windows 11 Pro |
| CPU | AMD Ryzen AI 7 PRO 350 (8 cores / 16 threads) |
| RAM | 32 GB installed (~23.6 GB visible to Windows, the rest is reserved for the integrated GPU) |
| Disk | 1 TB NVMe SSD |
| Hypervisor | VMware Workstation 17.6.4 |
| Virtualization in firmware | Enabled |

Note: WSL2 is installed, so Hyper-V is active. VMware runs on top of the
Windows Hypervisor Platform, which is slightly slower but fine for this lab.

## Network design
| VMware network | Type | Subnet | DHCP | Purpose |
|---|---|---|---|---|
| VMnet1 | Host-only | 192.168.56.0/24 | Disabled | Lab traffic (agents → Wazuh, attacker → endpoint, host → dashboard) |
| VMnet8 | NAT | 192.168.110.0/24 | Enabled | Internet access for package downloads and updates only |

### IP plan
| Host / VM | IP (VMnet1) |
|---|---|
| Host (VMware Network Adapter VMnet1) | 192.168.56.1 |
| Wazuh server | 192.168.56.10 |
| Windows endpoint | 192.168.56.20 |
| Kali (attacker, planned) | 192.168.56.30 |

### Design decisions
- **Host-only for lab traffic**: the network exists only inside the laptop,
  so simulated attacks cannot reach the home network.
- **NAT as a second adapter**: outbound only. VMs can download packages,
  but nothing outside can initiate a connection to them. Useful mainly for the intial configurations of the machines
- **No Bridged network**: bridged VMs would be visible on the home LAN.
- **Static IPs, DHCP disabled on VMnet1**: addresses never change, so agent
  configuration, alerts and documentation stay consistent.
- **No default gateway on host-only adapters**: the default route goes through
  NAT only. Two default gateways would break routing. 
- **Before attack simulations**: take a snapshot and disconnect the NAT adapter
  so the lab is fully isolated.

## Steps
1. VMware → Edit → Virtual Network Editor → Change Settings (admin).
2. Selected VMnet1 (Host-only).
3. Unchecked "Use local DHCP service to distribute IP address to VMs".
4. Set Subnet IP `192.168.56.0`, mask `255.255.255.0`.
5. Apply → OK. VMnet8 (NAT) left unchanged.

## Problems and fixes
| Problem | Cause | Fix |
|---|---|---|
| A new network VMnet0 was created instead of modifying VMnet1 | Used "Add Network" by mistake | Removed VMnet0 and reconfigured VMnet1 |
| Host adapter for VMnet0 had `169.254.x.x` | APIPA address: the adapter was not configured properly | Fixed by the above. VMnet0 is reserved for Bridged in VMware, so it should not be used for host-only |

## Verification

![Host VMware adapters: VMnet1 192.168.56.1/24, VMnet8 192.168.110.1/24](../screenshots/01-host-vmnet-adapters.png)

![VMware Virtual Network Editor with VMnet1 set to 192.168.56.0/24 and DHCP disabled](../screenshots/01-vmnet-editor.png)