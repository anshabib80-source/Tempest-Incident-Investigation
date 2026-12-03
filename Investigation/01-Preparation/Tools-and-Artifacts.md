# Preparation – Tools and Forensic Artifacts

## 1. Overview

Before starting the investigation, the forensic artifacts and required analysis tools were prepared.

The objective of this stage was to verify the integrity of the collected evidence, understand the available data sources, and prepare the environment for endpoint and network forensic analysis.

## 2. Collected Forensic Artifacts

The investigation environment contained the following files:

| Artifact | File Size | Description |
|---|---:|---|
| `capture.pcapng` | 17,479,060 bytes | Network packet capture |
| `sysmon.evtx` | 3,215,360 bytes | Sysmon operational logs |
| `windows.evtx` | 1,118,208 bytes | Windows Event Logs |

These artifacts provide two primary sources of investigation data:

- Endpoint telemetry from Windows and Sysmon.
- Network activity captured in the PCAP file.

## 3. Evidence Integrity Verification

### SHA256 Hash Calculation

Evidence integrity is an essential part of digital forensics. Hash values can be used to identify files and verify whether their contents have changed.

The following PowerShell command was used to calculate the SHA256 hash of the network capture:

```powershell
Get-FileHash -Algorithm SHA256 .\capture.pcapng
```

### Captured Hash

| Attribute | Value |
|---|---|
| File | `capture.pcapng` |
| Algorithm | SHA256 |
| Hash | `CB3A1E6ACFB246F256FBFEFDB6F494941AA30A5A7C3F5258C3E63CFA27A23DC6` |

**Forensic Significance:**

SHA256 hashing provides a unique fingerprint for the collected artifact. Recalculating and comparing the hash at different investigation stages helps verify that the evidence has not been modified.

Only the PCAP hash is documented here because it is the only hash value provided in the collected results.

## 4. Investigation Toolset

The tools were divided into two categories based on the data sources they analyze.

### 4.1 Endpoint Forensics Tools

| Tool | Purpose |
|---|---|
| EvtxECmd | Parse Windows Event Logs into structured formats. |
| Timeline Explorer | Filter, search, and investigate exported event data. |
| SysmonView | Visualize and correlate Sysmon events. |
| Event Viewer | Inspect Windows Event Logs and export Sysmon logs into XML format. |

### 4.2 Network Forensics Tools

| Tool | Purpose |
|---|---|
| Wireshark | Inspect and analyze network packets and protocols. |
| Brim | Search and investigate network activity using structured network logs. |

## 5. Sysmon Log Parsing with EvtxECmd

EvtxECmd, developed by Eric Zimmerman, was used to parse the original Sysmon EVTX file into CSV format.

### Command Executed

```powershell
.\EvtxECmd.exe -f 'C:\Users\user\Desktop\Incident Files\sysmon.evtx' --csv 'C:\Users\user\Desktop\Incident Files' --csvf sysmon.csv
```

### Command Breakdown

- `-f`: Specifies the source EVTX file.
- `--csv`: Specifies the output directory.
- `--csvf`: Defines the output CSV filename.

### Parsing Results

The parsing operation completed successfully.

| Metric | Result |
|---|---:|
| Total Event Records | 2,559 |
| Records Included | 2,559 |
| Errors | 0 |
| Events Dropped | 0 |

### Event Distribution

| Event ID | Count | Event Description |
|---|---:|---|
| 1 | 238 | Process Creation |
| 2 | 2 | File Creation Time Changed |
| 3 | 92 | Network Connection |
| 5 | 3 | Process Terminated |
| 8 | 3 | CreateRemoteThread |
| 11 | 1,024 | File Created |
| 12 | 186 | Registry Object Added/Deleted |
| 13 | 869 | Registry Value Set |
| 15 | 6 | File Stream Created |
| 22 | 136 | DNS Query |

### Important Observations

The collected Sysmon logs contain several event types relevant to the investigation.

Particular attention will be given to:

- **Event ID 1:** Identifying process execution and parent-child relationships.
- **Event ID 3:** Investigating network connections initiated by processes.
- **Event ID 11:** Tracking files created during the incident.
- **Event ID 13:** Identifying suspicious registry modifications.
- **Event ID 22:** Investigating DNS queries and potential suspicious domain resolution.

These events will help reconstruct the execution chain and correlate endpoint activity with network behavior.

## 6. Timeline Analysis

After parsing the EVTX file, the resulting `sysmon.csv` file was imported into Timeline Explorer.

Timeline Explorer provides a graphical interface for navigating and filtering large volumes of event records.

Its main capabilities include:

- Filtering individual columns.
- Searching for specific process names or strings.
- Reviewing events chronologically.
- Identifying related activities across different event records.

This approach makes it easier to investigate suspicious processes and reconstruct the sequence of events.

## 7. SysmonView Analysis

SysmonView was used to visualize events associated with specific processes.

### Preparation Steps

1. Open Windows Event Viewer.
2. Export the Sysmon event log into XML format.
3. Launch SysmonView.
4. Navigate to `File > Import Sysmon Event Logs`.
5. Import the exported XML file.
6. Search for a specific process using the left sidebar.
7. Select the image path and session GUID to visualize the related events.

### Investigation Value

SysmonView simplifies process-related investigations by presenting correlated Sysmon events in a visual format.

This is particularly useful when investigating processes such as `explorer.exe` and, later in this incident, `WinWord.exe` and its child processes.

## 8. Preparation Summary

The preparation stage established the forensic environment required for the investigation.

The following activities were completed:

- Identified the available forensic artifacts.
- Calculated the SHA256 hash of the network capture.
- Prepared endpoint and network investigation tools.
- Parsed 2,559 Sysmon event records successfully.
- Identified relevant Sysmon event types.
- Prepared CSV and XML-based workflows for event analysis.
- Established the tools required for process correlation and timeline reconstruction.

**Investigation Status:** Preparation Completed – Ready for Initial Access Investigation.
## 11. Investigation Evidence

The following screenshots document the forensic preparation and initial log analysis process.

### 11.1 Incident Files

![Incident Files](../../Evidence/01-Preparation/Incident-Files.png.png)

### 11.2 PCAP Integrity Verification

![PCAP SHA256](../../Evidence/01-Preparation/PCAP-SHA256.png.png)

### 11.3 EvtxECmd Analysis – Screenshot 1

![EvtxECmd Results](../../Evidence/01-Preparation/EvtxECmd-Results.png%20(2).png)

### 11.4 EvtxECmd Analysis – Screenshot 2

![EvtxECmd Results](../../Evidence/01-Preparation/EvtxECmd-Results.png.png)

### 11.5 Timeline Analysis

![Timeline Explorer](../../Evidence/01-Preparation/Timeline-Analysis.png.png)
