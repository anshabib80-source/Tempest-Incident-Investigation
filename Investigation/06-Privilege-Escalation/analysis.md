# Privilege Escalation – Reverse SOCKS Proxy Investigation

## 1. Investigation Overview

Following the internal reconnaissance stage, the investigation revealed that the attacker established a stable shell through a Reverse SOCKS Proxy.

This development indicates that the compromised workstation was being used as an access point for remote interaction and potentially for reaching additional network resources.

The investigation now focuses on identifying activities performed after the successful execution of the proxy tool, particularly potential privilege escalation attempts.

## 2. Key Findings

The collected findings established that:

- The attacker successfully executed a Reverse SOCKS Proxy tool.
- A stable remote access channel was established.
- The attacker maintained a low-privilege access context.
- Subsequent network and endpoint activities require investigation to identify potential privilege escalation attempts.

## 3. Understanding Reverse SOCKS Proxy

A SOCKS proxy allows network traffic to be forwarded through an intermediary system.

In a reverse SOCKS proxy scenario, the compromised workstation establishes an outbound connection that allows the attacker to route selected network traffic through the victim machine.

This can provide the attacker with:

- A persistent communication path.
- Access to network resources reachable from the compromised workstation.
- An opportunity to investigate internal services.
- A potential pivot point for further intrusion activities.

The presence of a Reverse SOCKS Proxy indicates remote access capabilities but does not independently prove privilege escalation.

## 4. Investigation Methodology

The investigation uses two primary data sources.

### 4.1 Sysmon – Endpoint Investigation

Sysmon events are examined to identify activities occurring after the successful execution of the proxy tool.

The investigation focuses on:

- Newly created processes.
- Parent-child process relationships.
- Process command-line arguments.
- Suspicious executable paths.
- Unexpected process execution contexts.
- Activities potentially associated with privilege escalation.

Process Creation events (Event ID 1) are particularly important for reconstructing the execution sequence.

### 4.2 Packet Capture – Network Investigation

The packet capture is examined to identify network activities following the establishment of the proxy connection.

The investigation focuses on:

- Connections associated with the proxy tool.
- Communication patterns after proxy execution.
- Connections to internal network resources.
- Unusual network destinations.
- Traffic potentially associated with exploitation attempts.

## 5. Privilege Escalation Investigation

Since the attacker initially maintained low-privilege access, the next objective is to determine whether additional actions were performed to obtain higher privileges.

Potential areas of investigation include:

- Exploitation of vulnerable services.
- Abuse of misconfigured permissions.
- Suspicious process execution.
- Unauthorized account or group modifications.
- Execution of processes under elevated security contexts.

All suspected techniques must be validated against the collected endpoint and network evidence.

## 6. Endpoint and Network Correlation

To reconstruct this stage:

1. Identify the timestamp of the proxy tool execution.
2. Establish the relevant process identifiers.
3. Review subsequent Sysmon Process Creation events.
4. Investigate suspicious processes and their parent processes.
5. Examine network activity occurring during the same timeframe.
6. Correlate endpoint events with packet-level evidence.
7. Determine whether an actual privilege escalation occurred.

## 7. Investigation Significance

The establishment of a Reverse SOCKS Proxy represents an important development in the attack chain.

It demonstrates that the attacker achieved a stable remote access mechanism and potentially gained the ability to use the compromised workstation as a network pivot.

Investigating subsequent endpoint and network events is essential to determine whether this access was used for privilege escalation or additional malicious activities.

## 8. Investigation Status

**Confirmed Findings:**
- Successful execution of a Reverse SOCKS Proxy tool.
- Establishment of a stable remote access channel.
- Initial low-privilege access context.

**Pending Analysis:**
- Exact proxy tool identification.
- Proxy execution timestamp.
- Subsequent process execution.
- Potential privilege escalation technique.
- Evidence of elevated privileges.
- Related network connections.

**Status:** Reverse SOCKS Proxy Identified – Privilege Escalation Investigation in Progress.

## 7. Evidence and Visual Analysis

The following screenshots document executable-related activity investigated during the privilege escalation phase.

### 7.1 Malicious Final Executable – Evidence 1
![Malicious Final Executable 1](../../Evidence/06-Privilege-Escalation/malicious.final.exe.2.png)

### 7.2 Malicious Final Executable – Evidence 2
![Malicious Final Executable 2](../../Evidence/06-Privilege-Escalation/malicious.final.exe.3.png)

### 7.3 SPF Executable – Evidence
![SPF Executable](../../Evidence/06-Privilege-Escalation/malicious.spf.exe.1.png)

### 7.4 SPF Executable Execution
![SPF Executable Execution](../../Evidence/06-Privilege-Escalation/spf.exe.execution.4.png)

## 8. Evidence Correlation

These screenshots support the investigation of executable-related activity during this phase.

The analysis should correlate:
- Executable names and file paths.
- Process creation events.
- Parent and child process relationships.
- Execution timestamps.
- User context and privilege level.

Executable names alone do not confirm privilege escalation. The actual process details and security context must support any conclusion.
