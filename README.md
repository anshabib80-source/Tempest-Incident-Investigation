# Tempest – Digital Forensics & Incident Response Investigation

A hands-on Digital Forensics and Incident Response (DFIR) investigation of a compromised Windows workstation based on the **Tempest** room on TryHackMe.

This project documents the investigation process, forensic artifacts, endpoint telemetry, network traffic analysis, and attack progression using a structured SOC/DFIR workflow.

---

## Project Overview

The investigation focuses on analyzing a Windows endpoint compromise involving a malicious Microsoft Word document, suspicious process execution, network communication, internal reconnaissance, and privilege-related activity.

The goal is to reconstruct the attack timeline, investigate suspicious behavior, correlate endpoint and network evidence, and document the findings.

## Investigation Objectives

- Identify the initial access vector.
- Analyze suspicious process execution and parent-child relationships.
- Investigate malicious network communication.
- Examine command execution and internal reconnaissance activity.
- Investigate user account and privilege-related activity.
- Identify and document persistence-related evidence.
- Correlate forensic artifacts to reconstruct the incident.

## Tools & Technologies

- **Sysmon** – Endpoint telemetry and process monitoring.
- **Windows Event Logs** – Windows security and system event analysis.
- **EvtxECmd** – Windows Event Log parsing.
- **Timeline Explorer** – Event timeline investigation.
- **SysmonView** – Sysmon event visualization.
- **Wireshark** – Network traffic analysis.
- **Brim** – Network traffic investigation and querying.

## Investigation Structure

The investigation is organized into the following stages:

| Stage | Investigation |
|---|---|
| 01 | Incident Overview |
| 02 | Initial Access – Malicious Document |
| 03 | Stage 2 Execution |
| 04 | Malicious Network Traffic |
| 05 | Internal Reconnaissance |
| 06 | Privilege Escalation |
| 07 | Fully Owned Machine |

## Repository Structure

```text
Tempest-Incident-Investigation/
│
├── Evidence/
│   ├── 01-Preparation/
│   ├── 02-Initial-Access/
│   ├── 03-Stage-2-Execution/
│   ├── 04-Network-Traffic/
│   ├── 05-Internal-Reconnaissance/
│   ├── 06-Privilege-Escalation/
│   └── 07-Fully-Owned-Machine/
│
├── Investigation/
│   ├── 01-Incident-Overview/
│   ├── 01-Preparation/
│   ├── 02-Initial-Access/
│   ├── 03-Stage-2-Execution/
│   ├── 04-Malicious-Network-Traffic/
│   ├── 05-Internal-Reconnaissance/
│   ├── 06-Privilege-Escalation/
│   └── 07-Fully-Owned-Machine/
│
└── README.md
```

## Evidence & Investigation Reports

- [Incident Overview](Investigation/01-Incident-Overview/README.md)
- [Preparation – Tools and Artifacts](Investigation/01-Preparation/Tools-and-Artifacts.md)
- [Initial Access Analysis](Investigation/02-Initial-Access/analysis.md)
- [Stage 2 Execution Analysis](Investigation/03-Stage-2-Execution/analysis.md)
- [Malicious Network Traffic Analysis](Investigation/04-Malicious-Network-Traffic/analysis.md)
- [Internal Reconnaissance Analysis](Investigation/05-Internal-Reconnaissance/analysis.md)
- [Privilege Escalation Analysis](Investigation/06-Privilege-Escalation/analysis.md)
- [Fully Owned Machine Analysis](Investigation/07-Fully-Owned-Machine/analysis.md)

## Methodology

The investigation follows a structured DFIR approach:

1. **Preparation:** Identify available forensic artifacts and verify file integrity.
2. **Initial Access:** Investigate the malicious document and its execution.
3. **Execution Analysis:** Examine suspicious processes and execution activity.
4. **Network Analysis:** Investigate suspicious connections, URLs, and network indicators.
5. **Reconnaissance:** Analyze commands and attacker activity.
6. **Privilege Investigation:** Examine account and privilege-related evidence.
7. **Final Analysis:** Correlate findings and document the compromised system's activity.

## Learning Outcomes

Through this investigation, I practiced:

- Windows Event Log analysis.
- Sysmon-based process investigation.
- Parent-child process correlation.
- Network traffic analysis.
- DNS and HTTP investigation.
- Incident timeline reconstruction.
- Evidence documentation and correlation.
- DFIR investigation methodology.

## Disclaimer

This repository is intended for educational and defensive cybersecurity purposes.

The investigation is based on a TryHackMe lab environment. All analysis and conclusions should be interpreted in the context of the available lab evidence.
