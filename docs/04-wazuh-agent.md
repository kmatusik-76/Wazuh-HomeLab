# 04 - Wazuh agent on the Windows endpoint

Date: 2026-12-11

## Goal
Install the Wazuh agent on the Windows 11 endpoint, register it with the manager and confirm that events reach the dashboard.

## What the agent does
- Collect Windows Event Log and sends it to the manager
- File Integrity Monitoring (FIM) of important files and registry keys
- Security Configuration Assessment (SCA) against the CIS Windows 11 benchmark
- System inventory (installed software, processes, open ports) used for 
vulnerability detection

## How the agent talks to the manager
| Port | Manager process | Purpose |
|---|---|---|
| 1515/tcp | `wazuh-authd` | One-time **enrollment**: the agent gets an ID and a unique key (TLS) |
| 1514/tcp | `wazuh-remoted` | Ongoing **event channel**, encrypted with the agent key; also used for config and active response |

Both ports were verified from the endpoint before the installation
(see [03-windows-endpoint.md](03-windows-endpoint.md)).

## Agent authentication and keys

- **Enrollment (1515, one-time):** the manager assigns an ID and a random
  secret key. Both sides store the same line in `client.keys`
  (`<ID> <name> <allowed IP> <key>`):
  - Manager: `/var/ossec/etc/client.keys` (keys of all agents)
  - Agent: `C:\Program Files (x86)\ossec-agent\client.keys` (its own key only)
- **Events (1514):** messages are encrypted with AES using the shared key.
  Successful decryption proves the sender; a message counter blocks replay attacks.
- **Re-enrollment** happens only when the agent has no valid key: agent deleted
  on the manager, agent/OS reinstalled, or key mismatch. Before rebuilding the
  endpoint, delete the old agent on the manager.
- **Hardening to do:** enrollment password (`authd.pass`), manager CA
  verification on the agent, bind the key to `192.168.56.20`.
- `client.keys` is never shown in screenshots, the repo or chat.

## Steps
1. Dashboard (`https://192.168.56.10`) -> **Deploy new agent**:
    - OS: Windows (MSI 32/64 bits)
    - Sever address: `192.168.56.10`
    - Agent name: `win11-endpoint`
    - Group: `default`
2. Final working installation, in an **elevated** PowerShell on the endpoint:
    ```powershell
    New-Item -ItemType Directory -Force C:\Temp
   Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile C:\Temp\wazuh-agent-4.14.11-1.msi
   Start-Process msiexec.exe -Wait -ArgumentList '/i C:\Temp\wazuh-agent-4.14.11-1.msi /q /l*v C:\Temp\wazuh-install.log WAZUH_MANAGER=192.168.56.10 WAZUH_AGENT_NAME=win11-endpoint'
   NET START Wazuh
   ```
    - `Start-Process -Wait`: PowerShell waits until the MSI finishes
    (plain `msiexec` returns immediately and runs in the background)
    - `/l*v`: verbose installer log, essential for troubleshooting

## Verification
| Check | Result |
|---|---|
| `Get-Service WazuhSvc` | Service exists and is running |
| `ossec.log` on the endpoint | Key received from the manager and connection to `192.168.56.10:1514/tcp` |
| Dashboard → Agents | `win11-endpoint`, status **Active**, IP `192.168.56.20`, version 4.14.11 |

```powershell
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.log" -Pattern "Connected to the server|Valid key|ERROR" | Select-Object -Last 10
```

![Wazuh dashboard with the win11-endpoint agent active](../screenshots/04-agent-active.png)

## Problems and fixes
### 1. DNS error when downloading the installer
| | |
|---|---|
| Symptom | `Invoke-WebRequest: The remote name could not be resolved: 'packages.wazuh.com'` |
| Investigation | `Get-NetIPConfiguration` on the endpoint: the `NAT` adapter had an APIPA address (`169.254.x.x`) and no gateway, so the VM had no internet access |
| Root cause | On the host, `VMware NAT Service` was **stopped**. The System and Application event logs showed `vmnat.exe` crashing three times with `0xc0000005` (access violation), after which Windows stopped restarting it |
| Fix | Started the service from an elevated PowerShell on the host (`Start-Service 'VMware NAT Service'`), then renewed the lease in the VM (`ipconfig /renew "NAT"`) |
| Lesson | A DNS error inside a VM can have its root cause on the host. Note: `ipconfig /renew "NAT"` must run in the VM, not on the host |

### 2. `NET START Wazuh` – "The service name is invalid"
| | |
|---|---|
| Cause | `msiexec` started from PowerShell returns immediately; the service did not exist yet |
| Fix | Use `Start-Process msiexec.exe -Wait ...` so the next command runs only after the installation finishes |

### 3. MSI installation failed with error 1603
| | |
|---|---|
| Symptom | No `WazuhSvc` service after installation; log ended with `Installation success or error status: 1603` (generic fatal error) |
| Investigation | Searched the verbose log for the failing action: `Select-String -Path <log> -Pattern "Return value 3" -Context 25,2` |
| Findings | `Note: 1: 2265 ... -2147287035` = `0x80030005` **STG_E_ACCESSDENIED** in `InstallFinalize`, followed by **Error 1925**: *"You do not have sufficient privileges to complete this installation for all users"* |
| Root cause | The PowerShell window was **not elevated**, even though the prompt showed `C:\WINDOWS\system32` |
| Fix | Reinstalled from a terminal started with **Run as administrator** (window title contains "Administrator") |
| Lesson | Error 1603 alone says nothing; the real cause is earlier in the verbose log. A reliable elevation check is the window title or `whoami /groups` (High Mandatory Level), not the prompt path |

## Security notes
- Enrollment on port 1515 currently **requires no password**: any host that
  can reach the manager could register an agent. Acceptable in an isolated
  lab. To do: enable an enrollment password (`authd.pass`).
- The agent key is stored in `client.keys` on both sides and must never be
  shared or committed.
- `C:\Temp` is writable by all users; in production, installers would be kept
  in a protected location or deployed with Intune/GPO.

## Snapshots
| Name | State |
|---|---|
| `win11-agent-installed` | Agent 4.14.11 installed and active, before Sysmon |

## Next steps
- Install Sysmon with a community configuration
- Forward Sysmon events to Wazuh
