# Internal Reconnaissance – C2 Traffic Analysis

## 1. Investigation Overview

Following the identification of external network indicators, further investigation revealed that the malicious binary continuously communicated with the attacker's Command and Control (C2) infrastructure.

Analysis of the captured network traffic revealed encoded data containing commands executed by the attacker and their corresponding outputs.

This discovery indicates that the compromised workstation was being used for remote command execution and information gathering.

## 2. Key Findings

The investigation identified the following:

- The malicious binary maintained repeated communication with the identified C2 infrastructure.
- Encoded strings were present within the captured network traffic.
- Decoding the captured data revealed attacker-issued commands and their execution outputs.
- The network traffic provided evidence of internal reconnaissance activity.

## 3. Understanding Command and Control Communication

Command and Control (C2) refers to communication between a compromised system and infrastructure controlled by an attacker.

In this incident, the C2 communication provided a channel through which the attacker could send commands to the compromised workstation and receive execution results.

The observed communication can be represented as follows:

```text
Attacker
   |
   v
C2 Infrastructure
   |
   | Commands
   v
Compromised Workstation
   |
   | Command Execution
   v
Command Output
   |
   v
C2 Infrastructure
```

## 4. Network Traffic Investigation with Brim

Brim was used to investigate HTTP traffic associated with the identified malicious C2 domain.

### Investigation Filter

```text
_path=="http" "<replace domain>" id.resp_p==<replace port> | cut ts, host, id.resp_p, uri | sort ts
```

### Filter Breakdown

| Expression | Purpose |
|---|---|
| `_path=="http"` | Select HTTP network events. |
| `"<replace domain>"` | Filter events containing the identified domain. |
| `id.resp_p==<replace port>` | Restrict results to the specified destination response port. |
| `cut ts, host, id.resp_p, uri` | Display relevant HTTP fields. |
| `sort ts` | Sort events chronologically. |

### Investigation Objectives

The resulting HTTP events can help identify:

- Communication timestamps.
- C2 hostnames.
- Destination ports.
- Requested URIs.
- Repeated communication patterns.

## 5. Encoded Command Analysis

The captured network traffic contained encoded strings that could be decoded to reveal the commands sent by the attacker and the corresponding command outputs.

The analysis focuses on:

1. Locating network events containing encoded data.
2. Extracting the encoded strings.
3. Identifying the encoding format.
4. Decoding the captured content.
5. Examining the recovered commands.
6. Analyzing the returned execution output.

The decoded commands are important forensic evidence because they reveal the attacker's activities on the compromised workstation.

## 6. Internal Reconnaissance Investigation

Since the attacker had already established access to the workstation, the investigation focused on identifying endpoint enumeration activity.

Relevant areas of investigation include:

- System information discovery.
- Current user identification.
- User and group enumeration.
- Network configuration discovery.
- Internal network enumeration.
- Running process discovery.

These activities help determine what information the attacker attempted to collect after gaining access.

## 7. Endpoint and Network Correlation

The investigation uses two primary data sources:

**Packet Capture:**
- Identifies C2 communication.
- Reveals encoded commands and returned output.
- Establishes communication timestamps and network indicators.

**Sysmon Logs:**
- Identifies process execution.
- Correlates suspicious processes with network activity.
- Helps reconstruct the attacker's execution sequence.

Combining these sources provides a more complete understanding of the reconnaissance activity.

## 8. Investigation Significance

The continuous C2 communication and recovered command data provide evidence that the attacker was actively interacting with the compromised workstation.

This stage is particularly important because it helps distinguish initial payload execution from subsequent attacker-controlled activities.

## 9. Investigation Status

**Confirmed Findings:**
- Repeated communication with malicious C2 infrastructure.
- Encoded command data present in network traffic.
- Network traffic contains attacker commands and execution output.
- Internal reconnaissance activity identified.

**Pending Detailed Documentation:**
- Exact decoded commands.
- Corresponding command outputs.
- Specific enumeration techniques.
- Related process identifiers.
- Communication timestamps.

**Status:** Internal Reconnaissance Identified – Command-Level Analysis Required.
## 7. Evidence and Visual Analysis

The following screenshots document command execution and encoded data observed during the internal reconnaissance stage.

### 7.1 Command Execution – First Observation

![Command 1](../../Evidence/05-Internal-Reconnaissance/command.1.png.png)

### 7.2 Command Execution – Second Observation

![Command 2](../../Evidence/05-Internal-Reconnaissance/command.2.png.png)

### 7.3 Encoded Command – Evidence 1

![Encoded Command 1](../../Evidence/05-Internal-Reconnaissance/encodded.command.3.png)

### 7.4 Encoded Command – Evidence 2

![Encoded Command 2](../../Evidence/05-Internal-Reconnaissance/encodded.command.4.png)

### 7.5 Encoded Command – Evidence 3

![Encoded Command 3](../../Evidence/05-Internal-Reconnaissance/encodded.command.5.png)

### 7.6 Encoded Command – Evidence 4

![Encoded Command 4](../../Evidence/05-Internal-Reconnaissance/encodded.command.6.png)

### 7.7 Encoded Command – Evidence 5

![Encoded Command 5](../../Evidence/05-Internal-Reconnaissance/encodded.command.7.png)

### 7.8 Encoded Command – Evidence 6

![Encoded Command 6](../../Evidence/05-Internal-Reconnaissance/encodded.command.8.png)

## 8. Evidence Correlation

The command execution screenshots and encoded data provide evidence for investigating the attacker's internal reconnaissance activity.

The analysis should correlate:

- Commands observed in network traffic.
- Encoded command data.
- Decoded command content.
- Command execution timestamps.
- Related Sysmon process events.

The exact commands and their outputs should be documented based on the verified forensic evidence.
