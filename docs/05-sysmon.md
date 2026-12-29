# 05 - Sysmon on the Windows endpoint

Date: 2026-12-13

## Goal
Collect detailed process, network and file activity from the Windows endpoint and forward it to Wazuh

## Why Sysmon
Default Windows logs say little about what programs actually do. Sysmon runs as a service and wrties detailed events to its own log, `Microsoft-Windows-Sysmon/Operational`.

| Event ID | Meaning |
|---|---|
| 1 | Process created (command line, parent process, hash) |
| 3 | Network connection made by a process |
| 10 | Process accessed another process (e.g. LSASS) |
| 11 | File created |
| 13 | Registry value set |

## Configuration
[SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config):
an XML filter that decides which events are recorded. Chosen because it is
widely used, well commented and removes most of the normal Windows noise.

## Steps
### 1. Install Sysmon (endpoint, elevated PowerShell)
```powershell
New-Item -ItemType Directory -Force C:\Tools\Sysmon
Invoke-WebRequest https://download.sysinternals.com/files/Sysmon.zip -OutFile C:\Tools\Sysmon\Sysmon.zip
Expand-Archive C:\Tools\Sysmon\Sysmon.zip -DestinationPath C:\Tools\Sysmon -Force

# Check the digital signature before running it
Get-AuthenticodeSignature C:\Tools\Sysmon\Sysmon64.exe

Invoke-WebRequest https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile C:\Tools\Sysmon\sysmonconfig.xml
C:\Tools\Sysmon\Sysmon64.exe -accepteula -i C:\Tools\Sysmon\sysmonconfig.xml
```

### 2. Forward Sysmon events to Wazuh (manager)
The agent does not read the Sysmon log by default. It was added centrally, in
the shared configuration of the `default` agent group:
`/var/ossec/etc/shared/default/agent.conf`

```xml
<agent_config os="Windows">
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</agent_config>
```

The manager sends this file to every agent in the group, so each new Windows
agent in `default` will also forward Sysmon events (if Sysmon is installed).

```bash
sudo /var/ossec/bin/verify-agent-conf    # check the syntax
```
```powershell
Restart-Service WazuhSvc                 # on the endpoint, to apply it sooner
```

## Verification
| Check | Result |
|---|---|
| `Get-Service Sysmon64` | TODO |
| `Get-WinEvent -ListLog *sysmon*` | Log exists |
| Wazuh → Threat Hunting → Events | Sysmon-based alerts from `win11-endpoint` received |

Dashboard filter:
```
agent.name:win11-endpoint and data.win.system.channel:"Microsoft-Windows-Sysmon/Operational"
```

![Sysmon events from win11-endpoint in Wazuh](../screenshots/05-sysmon-events.png)

## First alert
| Field | Value |
|---|---|
| Rule | 92213, level 15 |
| Description | Executable file dropped in folder commonly used by malware |
| File (`targetFilename`) | TODO |
| Process (`image`) | TODO |
| Verdict | TODO |

## Problems and fixes
| Problem | Cause | Fix |
|---|---|---|
| `Get-WinEvent -ListLog *sysmon*`: "Attempted to perform an unauthorized operation" | PowerShell was not elevated; the Sysmon log is not readable by standard users | Opened PowerShell as administrator |

## Next steps
- Snapshot of the endpoint with Sysmon installed
- First custom rule: detect discovery commands (`whoami`, `net user`, `systeminfo`)