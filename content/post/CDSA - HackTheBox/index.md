---
title: "Hack The Box - CDSA Cheatsheet"
description: "Elastic, Splunk and DFIR queries for threat hunting & incident response"
date: 2026-12-18T12:00:00-05:00
draft: false
license: false
image: banner.png
categories:
    - Cheatsheets
tags:
    - htb
    - cdsa
    - blue team
    - soc
    - splunk
    - elastic
---

## Cheatsheet

Below are the queries and commands I relied on the most while preparing for the CDSA. They are written generically, so you will need to adapt field names, indexes and time ranges to your own environment.

> [!IMPORTANT]
> Nothing here comes from the exam itself. These are standard threat-hunting queries for Elastic, Splunk and common DFIR tools.

> [!WARNING]
> Lines starting with `#` are **my comments**, not part of the query. Neither KQL nor SPL accepts `#` comments, so copy only the query line.

### Methodology

Before writing a single query, it helps to follow the same loop every time:

1. **Start from the alert.** Note the timestamp, host, user and event ID.
2. **Narrow the time window.** ±1–3 hours around the alert removes most of the noise.
3. **Find the first suspicious process.** Look at `Image`, `ParentImage` and `CommandLine`.
4. **Pivot on the process.** Follow everything it did: files, network, registry, child processes.
5. **Map each finding to the kill chain / MITRE ATT&CK.** It makes the report much easier to write.
6. **Write down every query as you go.** The report needs each detection explained step by step.

> [!TIP]
> Windows reuses Process IDs. When Sysmon is available, pivot on `ProcessGuid` / `ParentProcessGuid` instead of the PID: it is unique for each process.

## Event ID reference

### Sysmon

| Event ID | Meaning | Typical use |
|---:|---|---|
| 1 | Process creation | Command lines, parent-child chains |
| 3 | Network connection | C2, LDAP, SMB, port scans |
| 7 | Image loaded | Suspicious or unsigned DLLs |
| 8 | CreateRemoteThread | Process injection |
| 10 | Process access | LSASS access, injection |
| 11 | File created | Dropped tools and payloads |
| 12 / 13 / 14 | Registry create / set / rename | Persistence, UAC bypass |
| 17 / 18 | Pipe created / connected | Named pipes (PsExec, C2 frameworks) |
| 22 | DNS query | Domains contacted by malware |

### Windows Security, System and PowerShell

| Event ID | Log | Meaning | Typical use |
|---:|---|---|---|
| 1102 | Security | Audit log cleared | Anti-forensics |
| 104 | System | Event log cleared | Anti-forensics |
| 4624 | Security | Successful logon | Logon types (3 network, 9 NewCredentials, 10 RDP) |
| 4625 | Security | Failed logon | Brute force / password spraying |
| 4648 | Security | Logon with explicit credentials | `runas`, lateral movement |
| 4662 | Security | Operation on an AD object | DCSync, ACL abuse |
| 4688 | Security | Process creation (native) | When Sysmon is not available |
| 4698 | Security | Scheduled task created | Persistence |
| 4720 | Security | User account created | Persistence |
| 4728 / 4732 / 4756 | Security | Member added to global / local / universal group | Privilege escalation |
| 4768 | Security | Kerberos TGT requested | AS-REP roasting |
| 4769 | Security | Kerberos service ticket requested | Kerberoasting |
| 7045 | System | Service installed | PsExec-style lateral movement, persistence |
| 4104 | PowerShell/Operational | Script block logging | Full PowerShell content, even obfuscated |
| 5857 | WMI-Activity/Operational | WMI provider started | WMI activity, correlate with process and network events |

## Elastic (KQL)

### Basics

```python
# Exact value
event.code : "1"

# Wildcards
winlog.event_data.CommandLine : *invoke*

# Combine conditions
host.name : "HOST01" and event.code : "3"

# Exclude
event.code : "1" and not winlog.event_data.User : *SYSTEM*

# Field exists
winlog.event_data.ParentCommandLine : *

# Backslashes must be escaped
winlog.event_data.Image : *\\AppData\\*
```

> [!WARNING]
> - **No spaces inside a wildcard.** `*net user*` breaks the query. Split it into separate conditions instead.
> - **Keyword fields are case-sensitive.** `*WINWORD.EXE` does not match `winword.exe`. When in doubt, add both: `(*WINWORD.EXE or *winword.exe)`.

> [!TIP]
> In Discover, add the columns `ProcessId`, `ParentProcessId`, `Image`, `ParentImage`, `CommandLine` and `User`. Reading the process tree becomes much faster.

### Initial access and execution

```python
# Office documents opened from the command line
winlog.event_data.CommandLine : (*.doc* or *.xls* or *.docm*)

# Office spawning a shell
event.code : "1" and winlog.event_data.ParentImage : (*WINWORD.EXE or *winword.exe or *EXCEL.EXE or *excel.exe) and winlog.event_data.Image : (*powershell.exe or *cmd.exe or *wscript.exe or *mshta.exe)

# Download cradle PowerShell
winlog.event_data.CommandLine : (*downloadstring* or *DownloadString* or *IEX*)

# Hidden PowerShell
winlog.event_data.CommandLine : *-nop* and winlog.event_data.CommandLine : *hidden*

# Encoded PowerShell
winlog.event_data.CommandLine : (*-enc* or *-EncodedCommand*)

# PowerShell script blocks (full script content)
event.code : "4104" and powershell.file.script_block_text : (*Invoke-* or *DownloadString* or *FromBase64String*)
```

### LOLBins

```python
# Living-off-the-land binaries used to download or execute payloads
event.code : "1" and winlog.event_data.Image : (*certutil.exe or *bitsadmin.exe or *mshta.exe or *regsvr32.exe or *rundll32.exe)

# certutil used as a downloader
winlog.event_data.CommandLine : *certutil* and winlog.event_data.CommandLine : *urlcache*

# rundll32 loading a DLL from an unusual path
winlog.event_data.Image : *rundll32.exe and winlog.event_data.CommandLine : (*\\AppData\\* or *\\ProgramData\\* or *\\Temp\\* or *\\Users\\Public\\*)
```

### Follow a process

```python
# Everything a process did
winlog.event_data.ProcessId : "1234"

# Its children
winlog.event_data.ParentProcessId : "1234"

# Better: pivot on the GUID
winlog.event_data.ProcessGuid : "{GUID}" or winlog.event_data.ParentProcessGuid : "{GUID}"

# Files it created
winlog.event_data.ProcessId : "1234" and event.code : "11"

# Network connections it made
winlog.event_data.ProcessId : "1234" and event.code : "3"

# DNS queries it made
winlog.event_data.ProcessId : "1234" and event.code : "22"
```

### Discovery

```python
# Local enumeration
winlog.event_data.CommandLine : (*whoami* or *nltest* or *systeminfo* or *ipconfig*)

# net.exe / net1.exe (users, groups, shares)
event.code : "1" and winlog.event_data.Image : (*\\net.exe or *\\net1.exe)

# AD collection tools dropped to disk
event.code : "11" and winlog.event_data.TargetFilename : (*SharpHound* or *BloodHound* or *AdFind*)

# LDAP traffic (389/636)
event.code : "3" and winlog.event_data.DestinationPort : ("389" or "636")

# SilkETW / SilkService telemetry (LDAP queries captured through ETW)
winlog.provider_name : "SilkService Collector"

# SilkService events from a specific host
winlog.provider_name : "SilkService Collector" and host.name : "HOST01"

# WMI activity: provider started (Event 5857)
host.name : "HOST01" and event.code : "5857"
```

> [!NOTE]
> **SilkService** (the service version of SilkETW) collects ETW events, such as the LDAP queries sent by each process, and forwards them to the SIEM. Add the process ID, host, user and query fields: the process sending the most LDAP queries is usually the AD enumeration tool.
>
> **Event 5857** comes from the `Microsoft-Windows-WMI-Activity/Operational` log and is recorded when a WMI provider is loaded. Read its provider name and host process ID before drawing conclusions, and correlate it with network events (Sysmon 3) to confirm activity such as scanning.

### Privilege escalation and persistence

```python
# ms-settings / fodhelper UAC bypass
winlog.event_data.TargetObject : *ms-settings\\Shell\\Open\\command*
winlog.event_data.CommandLine : *reg* and winlog.event_data.CommandLine : *DelegateExecute*

# Run keys
event.code : "13" and winlog.event_data.TargetObject : *\\CurrentVersion\\Run*

# Scheduled tasks
event.code : "4698" or winlog.event_data.CommandLine : *schtasks*

# New services
event.code : "7045"

# Executables running from user-writable paths
event.code : "1" and winlog.event_data.Image : (*\\AppData\\* or *\\ProgramData\\* or *\\Temp\\*)

# New accounts and group changes
event.code : ("4720" or "4728" or "4732" or "4756")
```

### Credential access

```python
# Process accessing LSASS
event.code : "10" and winlog.event_data.TargetImage : *lsass.exe

# LSASS access with rights typical of credential dumping
event.code : "10" and winlog.event_data.TargetImage : *lsass.exe and winlog.event_data.GrantedAccess : ("0x1010" or "0x1410" or "0x1fffff")

# Kerberoasting: RC4 service tickets for non-machine accounts
event.code : "4769" and winlog.event_data.TicketEncryptionType : "0x17" and not winlog.event_data.ServiceName : *$

# Service accounts
event.code : "4769" and winlog.event_data.ServiceName : *svc*

# AS-REP roasting: TGT requested without pre-authentication
event.code : "4768" and winlog.event_data.PreAuthType : "0"
```

### Process injection

```python
# Remote thread creation
event.code : "8"

# Injection from a specific source process
winlog.event_data.SourceProcessId : "1234"

# Process access whose call stack goes through unbacked memory
event.code : "10" and winlog.event_data.CallTrace : *UNKNOWN*
```

> [!NOTE]
> `UNKNOWN` in a `CallTrace` means the call came from memory that does not belong to any DLL on disk, a strong sign of injected shellcode. For the report, always document the **source** process, the **target** process, and whether the target was a **sacrificial** process (spawned only to be injected).

### Lateral movement

```python
# Explicit credentials towards a server
event.code : "4648" and winlog.event_data.TargetServerName : *dc*

# Admin shares and remote execution
winlog.event_data.CommandLine : (*ADMIN$* or *C$*) or winlog.event_data.ParentCommandLine : *ADMIN$*

# PsExec: service, process and pipe
event.code : "7045" and winlog.event_data.ServiceName : *PSEXESVC*
winlog.event_data.ParentImage : *PSEXESVC.exe
event.code : ("17" or "18") and winlog.event_data.PipeName : *PSEXESVC*

# WMI remote execution
event.code : "1" and winlog.event_data.ParentImage : (*WmiPrvSE.exe or *wmiprvse.exe)

# WinRM / PowerShell Remoting
event.code : "1" and winlog.event_data.ParentImage : *wsmprovhost.exe

# RDP logons
event.code : "4624" and winlog.event_data.LogonType : "10"

# Any named pipe
event.code : ("17" or "18")
```

### Defense evasion

```python
# Logs cleared
event.code : ("1102" or "104")

# Defender being disabled
winlog.event_data.CommandLine : *Set-MpPreference* or winlog.event_data.CommandLine : *DisableRealtimeMonitoring*

# Lookalike system binaries outside System32
event.code : "1" and winlog.event_data.Image : (*svchost.exe or *explorer.exe or *RuntimeBroker.exe or *lsass.exe) and not winlog.event_data.Image : C\:\\Windows\\*
```

## Splunk (SPL)

### Basics

```python
# See what you have
index=* | stats count by index, sourcetype

# Which event codes exist
index="windows" | stats count by EventCode | sort - count

# Table and sort
index="windows" EventCode=1 | table _time, ComputerName, User, ParentImage, Image, CommandLine | sort _time

# Rare values (great for spotting odd binaries)
index="windows" EventCode=1 | rare limit=20 Image

# Activity over time
index="windows" EventCode=1 Image="*\\powershell.exe" | timechart span=10m count by ComputerName
```

> [!TIP]
> `stats count by` is your best friend. Grouping by `Image`, `ParentImage` and `CommandLine` quickly shows the one process that does not belong.

### Advanced commands

```python
# rex: extract a URL from a download cradle
index="windows" EventCode=1 CommandLine="*DownloadString*" | rex field=CommandLine "(?i)downloadstring\('(?<url>[^']+)'\)" | stats count by url

# eval + where: very long command lines (often obfuscated)
index="windows" EventCode=1 | eval cmd_len=len(CommandLine) | where cmd_len > 500 | table _time, Image, cmd_len, CommandLine

# bin + stats: failed logons per account in 5-minute windows
index="windows" EventCode=4625 | bin _time span=5m | stats count by _time, Account_Name | where count > 10

# streamstats: running count of events per host
index="windows" EventCode=1 | sort _time | streamstats count as n by ComputerName | table _time, ComputerName, n, Image

# transaction: group events of the same host that happened close together
index="windows" (EventCode=1 OR EventCode=3) ComputerName="HOST01" | transaction ComputerName maxspan=5m | table _time, duration, eventcount, Image

# Pivot on a process GUID
index="windows" (ProcessGuid="{GUID}" OR ParentProcessGuid="{GUID}") | table _time, EventCode, ParentImage, Image, CommandLine
```

### Process hunting (Sysmon)

```python
# Process creation
index="windows" sourcetype="WinEventLog:Sysmon" EventCode=1

# Group by process chain
index="windows" sourcetype="WinEventLog:Sysmon" EventCode=1 | stats count by ParentImage, Image, CommandLine

# Shells and their parents
index="windows" sourcetype="WinEventLog:Sysmon" EventCode=1 (Image="*\\cmd.exe" OR Image="*\\powershell.exe") | table _time, ComputerName, User, ParentImage, Image, CommandLine

# Lookalike system binaries outside C:\Windows (masquerading)
index="windows" EventCode=1 (Image="*\\RuntimeBroker.exe" OR Image="*\\svchost.exe" OR Image="*\\explorer.exe") NOT Image="C:\\Windows\\*"

# Unusual parent for PowerShell
index="windows" sourcetype="WinEventLog:Sysmon" EventCode=1 Image="*\\powershell.exe" NOT ParentImage IN ("*\\explorer.exe", "*\\cmd.exe") | stats count by ParentImage

# Download cradles and offensive frameworks
index="windows" EventCode=1 (CommandLine="*DownloadString*" OR CommandLine="*IEX*" OR CommandLine="*Invoke-*") | table _time, User, CommandLine

# LOLBins
index="windows" EventCode=1 (Image="*\\certutil.exe" OR Image="*\\bitsadmin.exe" OR Image="*\\mshta.exe" OR Image="*\\regsvr32.exe") | table _time, ComputerName, User, CommandLine

# PowerShell script blocks
index="windows" EventCode=4104 (ScriptBlockText="*Invoke-*" OR ScriptBlockText="*FromBase64String*") | table _time, ComputerName, ScriptBlockText
```

### Network

```python
# PowerShell making network connections
index="windows" sourcetype="WinEventLog:Sysmon" EventCode=3 Image="*\\powershell.exe" | stats count by DestinationIp, DestinationPort

# LDAP from a non-standard process
index="windows" EventCode=3 DestinationPort=389 NOT Image="C:\\Windows\\System32\\lsass.exe" | table _time, SourceIp, SourceHostname, User, Image, DestinationIp, DestinationHostname

# Possible port scan: one source, many ports
index="windows" EventCode=3 | stats dc(DestinationPort) as ports by SourceIp, DestinationIp | where ports > 20

# DNS queries by process
index="windows" EventCode=22 | stats count by Image, QueryName | sort - count
```

### Authentication

```python
# Logon types overview
index="windows" EventCode=4624 | stats count by Logon_Type

# NewCredentials logons (runas /netonly, some PtH tooling)
index="windows" source="WinEventLog:Security" EventCode=4624 Logon_Type=9 Logon_Process=seclogo | table _time, ComputerName, Account_Name

# RDP logons
index="windows" EventCode=4624 Logon_Type=10 | table _time, ComputerName, Account_Name, Source_Network_Address

# Failed logons per account (spraying / brute force)
index="windows" EventCode=4625 | stats count by Account_Name, Source_Network_Address | sort - count

# Kerberoasting
index="windows" EventCode=4769 Ticket_Encryption_Type=0x17 NOT Service_Name="*$" | stats count by Account_Name, Service_Name

# AS-REP roasting
index="windows" EventCode=4768 Pre_Authentication_Type=0 | table _time, Account_Name, Client_Address
```

> [!WARNING]
> Logon Type 9 with `seclogo` alone does **not** prove Pass-the-Hash. It only shows alternate credentials were used. Correlate it with the process, the host and what happened next before calling it PtH.

### Persistence, privilege escalation and evasion

```python
# New services
index="windows" EventCode=7045 | table _time, ComputerName, Service_Name, Service_File_Name

# Scheduled tasks
index="windows" EventCode=4698 | table _time, ComputerName, Account_Name, Task_Name

# New accounts and group changes
index="windows" EventCode IN (4720, 4728, 4732, 4756) | table _time, EventCode, ComputerName, Account_Name, Group_Name

# Logs cleared
index="windows" EventCode IN (1102, 104) | table _time, ComputerName, Account_Name
```

### DCSync and AD rights

```python
# Directory service access
index="windows" EventCode=4662

# Control Access operations grouped by account
index="windows" EventCode=4662 Access_Mask=0x100 | stats count by Account_Name

# Replication rights requested by a non-DC account
index="windows" EventCode=4662 ("1131f6aa-9c07-11d1-f79f-00c04fc2dcd2" OR "1131f6ad-9c07-11d1-f79f-00c04fc2dcd2" OR "89e95b76-444d-4c62-991a-0facbeda640c") NOT Account_Name="*$" | table _time, Account_Name, ComputerName, Properties
```

| GUID | Right |
|---|---|
| `1131f6aa-9c07-11d1-f79f-00c04fc2dcd2` | DS-Replication-Get-Changes |
| `1131f6ad-9c07-11d1-f79f-00c04fc2dcd2` | DS-Replication-Get-Changes-All |
| `89e95b76-444d-4c62-991a-0facbeda640c` | DS-Replication-Get-Changes-In-Filtered-Set |

> [!NOTE]
> Domain controllers replicate all the time, so those GUIDs appear legitimately for machine accounts (ending in `$`). A **user** account requesting them is the red flag.

## Network analysis

### Wireshark / tshark

```python
# Display filters (Wireshark and tshark -Y)
http.request
http.request.method == "POST"
dns.qry.name contains "example"
ip.addr == 10.0.0.5 && tcp.port == 445
smb2 || dcerpc
kerberos
ldap
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

```powershell
# Requested URLs
tshark -r capture.pcap -Y "http.request" -T fields -e ip.src -e http.host -e http.request.uri

# DNS queries
tshark -r capture.pcap -Y "dns.flags.response == 0" -T fields -e ip.src -e dns.qry.name

# Top talkers
tshark -r capture.pcap -q -z conv,ip

# Export files transferred over HTTP
tshark -r capture.pcap --export-objects http,.\exported
```

### Zeek

```bash
# Connections: who talked to whom, and how much
cat conn.log | zeek-cut id.orig_h id.resp_h id.resp_p proto duration orig_bytes resp_bytes

# Long connections (possible C2)
cat conn.log | zeek-cut id.orig_h id.resp_h id.resp_p duration | sort -k4 -nr | head

# DNS queries
cat dns.log | zeek-cut query | sort | uniq -c | sort -nr | head

# HTTP requests and user agents
cat http.log | zeek-cut host uri user_agent
```

### Suricata

```bash
# Alerts grouped by signature
jq -r 'select(.event_type=="alert") | .alert.signature' eve.json | sort | uniq -c | sort -nr

# Alerts with source and destination
jq -r 'select(.event_type=="alert") | [.timestamp, .src_ip, .dest_ip, .dest_port, .alert.signature] | @tsv' eve.json
```

## DFIR tools

### Volatility 3

```powershell
# Process list and tree
python vol.py -q -f memory.raw windows.pslist
python vol.py -q -f memory.raw windows.pstree

# Command line of each process
python vol.py -q -f memory.raw windows.cmdline

# Network connections
python vol.py -q -f memory.raw windows.netscan

# Injected code (RWX regions, missing PE on disk)
python vol.py -q -f memory.raw windows.malfind

# Handles of a process (files, pipes, registry keys)
python vol.py -q -f memory.raw windows.handles --pid 1234

# DLLs loaded by a process
python vol.py -q -f memory.raw windows.dlllist --pid 1234

# Dump a process memory to search it later
python vol.py -q -f memory.raw -o .\dump windows.memmap --pid 1234 --dump
```

> [!TIP]
> A handle like `\Device\Mup\<IP>\pipe\<name>` means the process is talking to a **remote named pipe**, a common sign of lateral movement or C2.

### Strings

```powershell
# Search a memory dump for known tools
.\strings.exe -n 8 .\dump\pid.1234.dmp | findstr /i "rubeus mimikatz sharphound"
```

### Chainsaw

```powershell
# Search all event logs for a keyword
.\chainsaw.exe search 'keyword' C:\Logs\

# Case-insensitive search
.\chainsaw.exe search -i 'rundll32.exe' C:\Logs\

# Hunt with Sigma rules
.\chainsaw.exe hunt C:\Logs\ -s .\sigma\ --mapping .\mappings\sigma-event-logs-all.yml
```

### Registry Explorer: where to look

| Location | Why |
|---|---|
| `SYSTEM\ControlSet001\Services` | Malicious services (persistence, lateral movement) |
| `SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Autostart for all users |
| `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Run` | Autostart for one user |
| `NTUSER.DAT\Software\Classes\ms-settings\Shell\Open\command` | fodhelper / ms-settings UAC bypass |
| `SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache` | Scheduled tasks |

> [!NOTE]
> If Registry Explorer says a hive is "dirty", load its transaction logs (`.LOG1` / `.LOG2`) when asked. It will replay them and save a clean hive.

## Tips for the exam

- **Write the report while you investigate**, not at the end. Screenshot every query and its result.
- **Explain the "why" of each query**, not only the query itself. The report is graded on reproducibility.
- **Cover every phase of the kill chain**, even to say that it was not observed.
- **For process injection**, always document the source process, the target process and whether the target was a sacrificial process.
- **Do not over-claim.** "Consistent with Pass-the-Ticket" is better than "Pass-the-Ticket confirmed" if you cannot prove it.
- **Field names change between environments.** Check one raw event first and adapt the queries to the names you actually see.
- **Keep a timeline table** (time, host, user, process, action). It makes the technical timeline section trivial.
