# Home SOC Lab — Caldera, Sysmon & Splunk

A practical three-VM Home SOC lab for adversary emulation, Windows endpoint telemetry collection, centralized SIEM monitoring, detection, alerting, and dashboards.

## Architecture

```mermaid
flowchart LR
    A["Kali Linux<br/>MITRE Caldera"] -->|"C2 / tasking"| B["Windows 10<br/>Sandcat Agent"]
    B --> C["Sysmon<br/>Endpoint Events"]
    C --> D["Splunk Universal Forwarder"]
    D -->|"Forward logs"| E["Ubuntu Linux<br/>Splunk Enterprise"]
    E --> F["SPL Detections"]
    E --> G["Alerts"]
    E --> H["SOC Dashboards"]
```

**Important:** Caldera-to-Sandcat command and control is a separate path from log forwarding. Caldera tasks the agent; Sysmon writes Windows events; Splunk Universal Forwarder independently ships the configured event logs to Splunk Enterprise.

## Lab Components

| VM | Role | Components |
|---|---|---|
| Kali Linux | Adversary emulation | MITRE Caldera 5.3.0 |
| Windows 10 (`WIN10-LAB`) | Victim / telemetry source | Sandcat agent, Sysmon, Splunk Universal Forwarder |
| Ubuntu Linux | SIEM | Splunk Enterprise, SPL searches, alerts, dashboards |

### Confirmed environment details

| Item | Value |
|---|---|
| Caldera version | `5.3.0` |
| Caldera directory | `/home/kali/caldera` |
| Caldera virtual environment | `/home/kali/caldera/.calderavenv/` |
| Caldera agent communication port used | `8888` |
| Additional Caldera port tested | `2222` |
| Splunk index | `main` |
| Host value used in searches | `WIN10-LAB` |
| Sysmon sourcetype | `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational` |

VM IP addresses changed during VirtualBox/network troubleshooting. They are deliberately not hard-coded here. Use the current reachable IP addresses in the configuration files.

---

## 1. Virtual Machine and Network Preparation

Each VM has one responsibility:

- Kali runs Caldera.
- Windows 10 runs the Sandcat agent and generates endpoint telemetry.
- Ubuntu runs Splunk Enterprise.

Check Linux addresses:

```bash
ip addr
```

Check Windows addresses:

```cmd
ipconfig /all
```

Test Windows-to-Kali connectivity (replace the placeholder with the current Kali IP):

```powershell
Test-NetConnection <KALI_IP> -Port 8888
Test-NetConnection <KALI_IP> -Port 2222
```

Test Windows-to-Ubuntu Splunk receiving connectivity:

```powershell
Test-NetConnection <UBUNTU_IP> -Port 9997
```

A successful TCP test proves that the port is reachable, not that the application or agent is fully operational.

## 2. Kali Linux — Caldera Setup

Caldera project path:

```text
/home/kali/caldera
```

Python virtual environment:

```text
/home/kali/caldera/.calderavenv/
```

The server was run from the Caldera directory using:

```bash
cd /home/kali/caldera
.calderavenv/bin/python server.py --insecure
```

The lab was also configured to run Caldera using systemd. The observed service process was:

```text
/home/kali/caldera/.calderavenv/bin/python /home/kali/caldera/server.py
```

Use the startup method configured on your own Kali VM. The `--insecure` option was used in this lab; keep the service restricted to the isolated lab network.

### Sandcat agent settings

The Windows agent configuration used these values:

| Setting | Value |
|---|---|
| Platform | Windows |
| Architecture | `amd64` |
| Contact URL format | `http://<KALI_IP>:8888` |
| Implant name | `caldera-sandcat` |
| Expected executable | `caldera-sandcat.exe` |

Replace `<KALI_IP>` with the current Kali address reachable from Windows.

### Agent verification

1. Open the Caldera web UI.
2. Go to **Agents**.
3. Deploy/configure the Windows Sandcat agent.
4. Wait for it to check in.
5. Confirm the agent is **Alive/Trusted**.
6. Confirm the hostname and group are the intended ones.
7. Target this agent when creating an operation.

The recorded lab agent was assigned to group `red`. Verify the actual group in your current Caldera UI.

---

## 3. Windows 10 — Sysmon

Sysmon provides endpoint telemetry for process, network, file, registry, and DNS activity.

Check the Sysmon service:

```powershell
Get-Service *Sysmon*
```

Check the Sysmon Operational channel:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10
```

Event IDs observed in the lab's collected data:

| Event ID | Event type | Use |
|---:|---|---|
| 1 | Process Create | Process execution and command-line review |
| 2 | File creation time changed | File timestamp changes |
| 3 | Network Connect | Network connections |
| 4 | Sysmon service state changed | Sysmon service state |
| 5 | Process Terminated | Process termination |
| 6 | Driver Loaded | Driver loading |
| 11 | File Create | File creation |
| 12 | Registry object create/delete | Registry activity |
| 13 | Registry value set | Registry modifications |
| 22 | DNS Query | DNS activity |

The available Event IDs depend on the Sysmon configuration deployed on the endpoint. The exact Sysmon XML and installation command were not retained in the conversation history. Add the actual configuration file used in your environment to the repository if you want others to reproduce it exactly.

---

## 4. Windows 10 — Splunk Universal Forwarder

The Universal Forwarder collects selected Windows event channels and forwards them to Splunk Enterprise on Ubuntu.

The configuration files involved in the lab were:

- `outputs.conf`
- `deploymentclient.conf`

### `outputs.conf` — forwarding destination

Example template:

```ini
[tcpout]
defaultGroup = splunk_receiver

[tcpout:splunk_receiver]
server = <UBUNTU_IP>:9997
```

Replace `<UBUNTU_IP>` with the current Ubuntu IP. Ensure Splunk Enterprise is listening on the same receiving port.

### `deploymentclient.conf` — deployment server (if used)

```ini
[target-broker:deploymentServer]
targetUri = <DEPLOYMENT_SERVER_IP>:8089
```

This setting is only needed if you actually use a Splunk deployment server. It is not required for basic forwarding to an indexer.

### `inputs.conf` — Sysmon channel (example)

The exact `inputs.conf` content used in the lab was not retained. This is an example input for the Sysmon Operational channel; adapt it to the installed Forwarder and your collection policy:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = main
renderXml = true
```

### Restart and verify the Forwarder

Run PowerShell as Administrator:

```powershell
Restart-Service SplunkForwarder
Get-Service SplunkForwarder
```

Test the Ubuntu receiving port:

```powershell
Test-NetConnection <UBUNTU_IP> -Port 9997
```

---

## 5. Ubuntu — Splunk Enterprise

Splunk Enterprise receives and indexes the Windows telemetry.

### Enable receiving

In Splunk Web:

1. Open **Settings**.
2. Open **Forwarding and receiving**.
3. Select **Configure receiving**.
4. Add the receiving port used in `outputs.conf` (example: `9997`).
5. Save.

The receiving port must match the destination in the Forwarder's `outputs.conf`.

### Index and sourcetype used

```text
index=main
```

```text
sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
```

The host value used in the searches was:

```text
WIN10-LAB
```

### Verify event ingestion

```spl
index=main
sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB"
| stats count
```

Break down events by Event ID:

```spl
index=main
sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB"
| stats count BY EventCode
| sort EventCode
```

---

## 6. Validate Sysmon Telemetry in Splunk

### Process creation — Event ID 1

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=1
| table _time Image ParentImage CommandLine ProcessId
| sort -_time
```

### Network connections — Event ID 3

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=3
| table _time Image DestinationIp DestinationPort
| sort -_time
```

### DNS queries — Event ID 22

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=22
| table _time Image QueryName
| sort -_time
```

### File creation — Event ID 11

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=11
| table _time Image TargetFilename
| sort -_time
```

### Registry value changes — Event ID 13

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=13
| table _time Image TargetObject Details
| sort -_time
```

---

## 7. Caldera — Custom Detection Validation

A small custom adversary profile and four benign abilities were added to validate the telemetry pipeline end-to-end.

### Ability actions

| Ability | Tactic | Test action | Expected telemetry |
|---|---|---|---|
| HomeSOC - Windows Network Configuration Discovery | Discovery | `ipconfig /all` and `arp -a` | Process Create (Event ID 1) |
| HomeSOC - DNS Lookup Test | Discovery | `nslookup example.com` | Process Create (Event ID 1); DNS Query (Event ID 22), if captured |
| HomeSOC - Long DNS Query Test | Command and Control | Query a long test name under `.example.invalid` | Process Create and DNS telemetry, if captured |
| HomeSOC - Test Archive Creation | Collection | Create a harmless text file and ZIP archive in the temporary directory | Process Create (Event ID 1), File Create (Event ID 11) |

### Ability file structure

The custom ability YAMLs were placed under:

```text
/home/kali/caldera/data/abilities/
```

The individual files were arranged by tactic:

```text
data/abilities/
├── discovery/
│   ├── 551bf90f-0f39-4b5d-b575-51f0e5eda62c.yml
│   └── d8f74b3e-8f4c-47cb-a2f0-9870ea82a3bb.yml
├── command-and-control/
│   └── b4c762c4-0f0a-457b-952d-2a2a86c7908d.yml
└── collection/
    └── ecd2a35c-ec2f-4495-af1a-7a7cc7a6529d.yml
```

Each YAML file contained a list with one ability object, following the format used by the installed Caldera ability library.

The adversary profile was stored under:

```text
/home/kali/caldera/data/adversaries/
```

Its `atomic_ordering` referenced the four ability IDs above.

### Run and validate the operation

1. Confirm the four abilities appear in the Caldera UI.
2. Confirm the adversary profile resolves all abilities (no `Undefined Ability` entries).
3. Confirm the Windows agent is Alive/Trusted.
4. Start an operation against the intended Windows agent.
5. Review the operation output and confirm the abilities completed.
6. Search for the resulting telemetry in Splunk.

### Search for the validation commands

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=1
| search CommandLine="*ipconfig*" OR CommandLine="*arp -a*" OR CommandLine="*nslookup*" OR CommandLine="*Compress-Archive*"
| table _time Image ParentImage CommandLine ProcessId
| sort -_time
```

DNS validation:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=22
| search QueryName="*example.com*" OR QueryName="*homesoc-validation*"
| table _time Image QueryName
| sort -_time
```

Archive/file validation:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=11
| search TargetFilename="*homesoc-validation*"
| table _time Image TargetFilename
| sort -_time
```

A process event does not guarantee a matching DNS or file event. Results depend on the Sysmon configuration, Windows behavior, and the events actually collected.

---

## 8. Splunk Classic Dashboard

A Classic Splunk dashboard was built to provide a monitoring overview and investigation views.

| Dashboard section | Panel | Visualization |
|---|---|---|
| Overview | Total Sysmon Events | Single Value |
| Overview | Process Creation Events | Single Value |
| Overview | Network Connections | Single Value |
| Overview | DNS Queries | Single Value |
| Security Activity | Sysmon Event Distribution | Bar Chart |
| Security Activity | Process Execution Trend | Line Chart |
| Adversary Behavior | Top Executed Processes | Horizontal Bar Chart |
| Adversary Behavior | MITRE ATT&CK Discovery Activities | Bar Chart |
| Network Intelligence | Top DNS Queries | Horizontal Bar Chart |
| Network Intelligence | Destination Ports | Column Chart |
| Network Intelligence | Top Network Destinations | Horizontal Bar Chart |
| File Intelligence | File Types Created | Donut Chart |
| File Intelligence | Recent File Creations | Table |
| Registry Intelligence | Top Registry Value Changes | Horizontal Bar Chart |
| Registry Intelligence | Registry Changes by Process | Bar Chart |
| Caldera Monitoring | Caldera Agent Activity | Line Chart |
| Investigation | Suspicious Process Activity | Table |
| Investigation | Network Connection Details | Table |

### Example panel — File Types Created (Donut)

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=11
| eval FileType=case(
    like(lower(TargetFilename),"%.dll"),"DLL",
    like(lower(TargetFilename),"%.exe"),"EXE",
    like(lower(TargetFilename),"%.zip"),"ZIP",
    true(),"Other"
)
| stats count AS Files BY FileType
| sort -Files
```

Visualization: Pie Chart → Donut style. Label: `FileType`. Value: `Files`.

### Example panel — Sysmon Event Distribution

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB"
| stats count AS Events BY EventCode
| eval EventName=case(
    EventCode=1,"Process Creation",
    EventCode=2,"File Time Changed",
    EventCode=3,"Network Connection",
    EventCode=4,"Sysmon Service State",
    EventCode=5,"Process Terminated",
    EventCode=6,"Driver Loaded",
    EventCode=11,"File Creation",
    EventCode=12,"Registry Create/Delete",
    EventCode=13,"Registry Value Set",
    EventCode=22,"DNS Query",
    true(),"Other"
)
| sort -Events
| fields EventName Events
```

### Example panel — Top Executed Processes

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=1
| where NOT like(lower(Image),"%splunkuniversalforwarder%")
| stats count AS Executions BY Image
| sort -Executions
| head 10
```

Dashboard layout principles:

- Put KPI cards at the top.
- Put charts before detailed investigation tables.
- Use a consistent time range across panels.
- Keep tables limited to a manageable number of rows.
- Treat keyword matches as investigation leads, not proof of malicious activity.
- Exclude known Forwarder noise from selected visualizations only when appropriate; do not discard the original events.

---

## 9. Detection and Alerting

The lab's detection use cases included:

- Process execution monitoring.
- Network and domain discovery command review.
- DNS query monitoring and long-query review.
- Outbound network connection monitoring.
- Archive and file creation monitoring.
- Registry modification monitoring.
- Caldera Sandcat agent activity monitoring.

Example PowerShell process search:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=1
| search Image="*powershell.exe"
| table _time Image ParentImage CommandLine User
| sort -_time
```

Example long DNS query review:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB" EventCode=22
| eval QueryLength=len(QueryName)
| where QueryLength > 50
| table _time Image QueryName QueryLength
| sort -QueryLength
```

Example Sandcat activity:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
host="WIN10-LAB"
| search Image="*sandcat.exe" OR CommandLine="*sandcat*"
| table _time Image ParentImage CommandLine ProcessId
| sort -_time
```

Save a search as an alert only after validating it manually. Configure its schedule and trigger condition based on the use case. A keyword match alone is not proof of compromise.

---

## Troubleshooting Notes

### Caldera agent does not appear

- Confirm Caldera is running.
- Check the Sandcat contact URL and current Kali IP.
- Test Windows-to-Kali connectivity on the configured port.
- Confirm the agent process is running.
- Check the Agents page for Alive/Trusted status.

### Windows cannot reach Caldera

- Re-check the current Kali IP.
- Check the listener and firewall.
- Test the configured TCP port.
- Do not reuse an old VM address after changing VirtualBox networking.

### Splunk receives no Windows events

- Confirm Sysmon is running and generating events.
- Confirm the Sysmon Operational channel is enabled in Forwarder inputs.
- Check `outputs.conf` and the current Ubuntu IP.
- Confirm Splunk receiving is enabled on the matching port.
- Test Windows-to-Ubuntu connectivity.
- Verify the index, host, and sourcetype in the search.

### A dashboard panel has no results

- Check the selected time range.
- Run the SPL search directly in Search & Reporting.
- Verify field names such as `EventCode`, `Image`, `CommandLine`, `QueryName`, and `TargetFilename`.
- Confirm the relevant Event ID is being collected.
- Check filters for the host and index.

### VM IP addresses changed

Update the current addresses in:

- The Sandcat contact URL.
- Forwarder `outputs.conf`.
- `deploymentclient.conf`, if a deployment server is used.
- Firewall rules and connectivity tests.

---

## Security Notes

- Run the lab only on systems you own or are authorized to test.
- Keep the environment isolated from production networks.
- Do not expose Caldera's insecure interface to the public internet.
- Do not commit credentials, tokens, passwords, private keys, or sensitive event logs.
- Review screenshots and configuration files before publishing.
- Use snapshots before major VM/network changes.

## Skills Demonstrated

- MITRE Caldera adversary emulation.
- Windows endpoint monitoring with Sysmon.
- Centralized log collection using Splunk Universal Forwarder.
- SIEM ingestion and indexing with Splunk Enterprise.
- SPL searches for process, DNS, network, file, and registry events.
- Detection engineering and alert validation.
- Classic Splunk dashboard design and security visualization.
- End-to-end validation: **Caldera → Windows telemetry → Splunk → Detection → Alert / Dashboard**.

## Suggested Repository Structure

```text
Home-SOC-Lab/
├── README.md
├── diagrams/
│   └── home-soc-architecture.png
├── caldera/
│   ├── abilities/
│   │   ├── discovery/
│   │   ├── command-and-control/
│   │   └── collection/
│   └── adversaries/
├── sysmon/
│   └── README.md
├── splunk/
│   ├── inputs.conf.example
│   ├── outputs.conf.example
│   ├── deploymentclient.conf.example
│   └── searches/
└── screenshots/
    ├── caldera-agents.png
    ├── caldera-operation.png
    ├── splunk-events.png
    └── home-soc-dashboard.png
```

Only include files and settings that match your actual lab. Replace placeholders with your own current configuration before publishing, and remove secrets or sensitive machine-specific data.
