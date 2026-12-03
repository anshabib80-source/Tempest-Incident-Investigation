# Fully-Owned Machine – Post-Exploitation Investigation

## 1. Investigation Overview

During the final stage of the investigation, the attacker successfully obtained administrative-level access to the compromised workstation, ultimately gaining `NT AUTHORITY\SYSTEM` privileges.

The investigation also identified unusual executions associated with the malicious C2 binary previously used during privilege escalation.

At this stage, the primary objective is to identify persistence mechanisms established by the attacker and investigate malicious activities performed after obtaining SYSTEM privileges.

## 2. Key Findings

The collected findings established that:

- The attacker successfully gained SYSTEM privileges.
- The security context of subsequent malicious executions appeared as `NT AUTHORITY\SYSTEM`.
- Unusual process executions were associated with the malicious C2 binary.
- The attacker established persistence mechanisms that require identification and documentation.

## 3. Understanding SYSTEM-Level Access

`NT AUTHORITY\SYSTEM` is a highly privileged built-in Windows security account used by the operating system.

Obtaining SYSTEM-level access represents a significant escalation because it provides extensive privileges over the local workstation.

In this incident, subsequent malicious executions must be investigated with particular attention to their security context.

The SYSTEM execution context is an important indicator when correlating process activity and identifying actions performed after privilege escalation.

## 4. Persistence Investigation

Persistence allows an attacker to maintain access to a compromised system even after events such as user logoff or system restart.

The investigation aims to identify all persistence mechanisms established during the attack.

Potential persistence locations and mechanisms to examine include:

- Registry Run Keys.
- Scheduled Tasks.
- Windows Services.
- Startup Folder entries.
- WMI Event Subscriptions.

These are investigation areas, not confirmed techniques in this incident. Each identified mechanism must be supported by forensic evidence.

## 5. Malicious C2 Binary Investigation

The investigation identified unusual executions associated with the malicious C2 binary used during privilege escalation.

The binary's child processes and related Sysmon events are important sources of evidence.

The analysis focuses on:

- Identifying the malicious binary.
- Determining its execution path.
- Identifying its child processes.
- Examining process creation events.
- Investigating associated file creation activity.
- Identifying suspicious registry modifications.
- Correlating its execution with network communication.

## 6. Sysmon Investigation

The following Sysmon events are particularly relevant:

| Event ID | Event Type | Investigation Purpose |
|---|---|---|
| 1 | Process Creation | Identify malicious executions and child processes. |
| 11 | File Creation | Identify files created by the malicious binary. |
| 12 | Registry Object Added/Deleted | Investigate registry key creation or deletion. |
| 13 | Registry Value Set | Identify registry modifications potentially associated with persistence. |

The investigation should prioritize events associated with the malicious C2 binary and its execution timeframe.

## 7. Windows Event Log Investigation

Windows Event Logs provide additional visibility into system and security-related activities.

They can help investigate:

- Account modifications.
- Security privilege changes.
- Service installation.
- Scheduled task creation.
- Other administrative activities.

Correlating these events with Sysmon telemetry helps establish whether suspicious system modifications were part of the attack.

## 8. Network Investigation with Brim

The packet capture remains an important source for investigating C2 communication after privilege escalation.

The following Brim filter can be used to retrieve HTTP requests associated with the identified malicious domain:

```text
_path=="http" "<replace domain>" id.resp_p==<replace port> | cut ts, host, id.resp_p, uri | sort ts
```

This allows investigators to examine:

- Communication timestamps.
- C2 hostnames.
- Destination ports.
- Requested URIs.
- Network activity associated with the malicious binary.

## 9. Evidence Correlation

The final investigation stage requires correlating three primary data sources:

**Sysmon:**
- Process execution.
- Child process relationships.
- File creation.
- Registry modifications.

**Windows Event Logs:**
- Security-related activities.
- Account and privilege changes.
- Service and scheduled task activity.

**Packet Capture:**
- C2 communication.
- HTTP requests.
- Network activity associated with the malicious binary.

Combining these sources helps reconstruct the attacker's post-exploitation activities and identify persistence mechanisms.

## 10. Investigation Status

**Confirmed Findings:**
- The attacker obtained SYSTEM privileges.
- Subsequent malicious executions appeared under the SYSTEM security context.
- Unusual executions were associated with the malicious C2 binary.
- Persistence mechanisms were identified as a primary investigation objective.

**Pending Detailed Documentation:**
- Exact persistence mechanisms.
- Registry keys and values.
- Scheduled task names, if applicable.
- Service names, if applicable.
- Malicious binary details.
- Child process execution chains.
- Related C2 communication.
- Exact forensic timestamps.

**Status:** SYSTEM-Level Compromise Confirmed – Persistence Investigation Required.

## 7. Evidence and Visual Analysis

The following screenshots document user account activity, command execution, and persistence-related findings investigated during the final stage of the incident.

### 7.1 User-Related Command Execution
![User Command Execution](../../Evidence/07-Fully-Owned-Machine/command.add.users.4.png)

### 7.2 Malicious User – Evidence 1
![Malicious User 1](../../Evidence/07-Fully-Owned-Machine/malicious.user.1.png)

### 7.3 Malicious User – Evidence 2
![Malicious User 2](../../Evidence/07-Fully-Owned-Machine/malicious.user.2.png)

### 7.4 Persistence Technique
![Persistence Technique](../../Evidence/07-Fully-Owned-Machine/persistent.technique.5.png)

### 7.5 User Accounts
![User Accounts](../../Evidence/07-Fully-Owned-Machine/users.accounts.3.png)

## 8. Evidence Correlation

These screenshots support the investigation of user account activity and potential persistence mechanisms.

The analysis should correlate:
- Commands used to create or modify user accounts.
- Account names and associated privileges.
- Relevant process creation events.
- Persistence-related artifacts.
- Execution timestamps and user security context.

The exact persistence mechanism and its impact should be confirmed from the underlying forensic evidence before drawing final conclusions.
