# Malicious Document Traffic – Network Forensics

## 1. Investigation Overview

Following the discovery of the Base64-encoded command executed by the malicious document, further investigation revealed that the attacker retrieved the Stage 2 payload from a remote infrastructure.

The investigation identified multiple network indicators through Sysmon telemetry, including domains and IP addresses associated with the malicious document and its subsequent execution stage.

This stage focuses on correlating endpoint telemetry with network traffic to understand how the payload was retrieved.

## 2. Key Findings

The initial investigation identified:

- A domain and IP address invoked during the malicious document activity.
- A second domain and IP address associated with the Stage 2 payload.
- Network-related artifacts recorded in Sysmon logs.
- A packet capture available for further network investigation.

These findings suggest that external network communication played a role in the execution chain.

The exact domains, IP addresses, and their relationships will be documented using the corresponding forensic evidence.

## 3. Network Investigation Methodology

Two tools were used to investigate the collected network traffic:

### 3.1 Brim

Brim was used to search and investigate network events within the provided packet capture.

The following filter was used as an example:

```text
_path=="http" "<malicious domain>"
```

**Filter Explanation:**

- `_path=="http"`: Restricts the search to HTTP events.
- `"<malicious domain>"`: Searches for events containing the identified domain.

This filtering approach helps locate HTTP activity associated with suspicious domains.

### 3.2 Wireshark

Wireshark was used for deeper packet-level inspection.

The investigation focuses on identifying:

- Source and destination IP addresses.
- HTTP requests and responses.
- HTTP Host headers.
- Requested URIs.
- Payload transfer activity, when available.
- Communication timestamps.

## 4. Endpoint and Network Correlation

An important objective of this stage is to correlate Sysmon network-related events with the packet capture.

Sysmon provides endpoint-level visibility into network activity, while the PCAP provides packet-level information.

Combining these sources helps establish a clearer picture of the communication associated with the malicious document and Stage 2 payload.

The correlation process focuses on:

1. Identifying suspicious domains in Sysmon logs.
2. Extracting associated IP addresses.
3. Searching for the identified indicators in Brim.
4. Inspecting matching network events.
5. Examining relevant packets in Wireshark.
6. Comparing timestamps and network endpoints.

## 5. Investigation Significance

The discovery of multiple domains and IP addresses indicates that different stages of the attack may have communicated with separate external infrastructure.

Investigating these communications is important for understanding the payload delivery mechanism and identifying potential command-and-control or download infrastructure.

However, domain and IP identification alone does not establish the exact purpose of each server. Their roles must be validated using process information, network requests, responses, and transferred content.

## 6. Investigation Status

**Confirmed Findings:**
- External network indicators were identified through Sysmon.
- Multiple domains and IP addresses were associated with the investigated execution stages.
- A packet capture was available for network analysis.

**Pending Analysis:**
- Exact domain names and IP addresses.
- HTTP request and response details.
- Requested resource paths.
- Stage 2 payload transfer evidence.
- Correlation between endpoint processes and network connections.

**Status:** Network Indicators Identified – Packet-Level Investigation Required.
## 7. Evidence and Visual Analysis

The following screenshots document network indicators and traffic characteristics associated with the malicious document and its Stage 2 payload.

### 7.1 Malicious Connection

![Malicious Connection](../../Evidence/04-Network-Traffic/malicious.connection.1.png.png)

This evidence is used to examine the network connection associated with the malicious activity.

### 7.2 Malicious URL

![Malicious URL](../../Evidence/04-Network-Traffic/malicious.URL.2.png.png)

This screenshot documents a suspicious URL identified during the network investigation.

### 7.3 Malicious URL – Wireshark Analysis

![Malicious URL Wireshark](../../Evidence/04-Network-Traffic/malicious.URL.Wireshark.3.png.png)

Wireshark provides packet-level visibility that helps investigate the suspicious URL and its associated network communication.

### 7.4 Binary Parameters

![Binary Parameters](../../Evidence/04-Network-Traffic/binary.paramter.4.png.png)

This screenshot documents parameters associated with the binary. These details can help investigate how the payload was accessed or executed.

### 7.5 Malicious User-Agent – First Observation

![Malicious User Agent 1](../../Evidence/04-Network-Traffic/malicious.user.agent.5.png.png)

This evidence is relevant to examining the HTTP User-Agent value associated with suspicious network requests.

### 7.6 Malicious User-Agent – Second Observation

![Malicious User Agent 2](../../Evidence/04-Network-Traffic/malicious.user.agent.6.png)

This additional screenshot provides further evidence for comparing HTTP User-Agent information during the investigation.

## 8. Evidence Correlation

The network evidence should be correlated with Sysmon events to establish relationships between endpoint activity and external communication.

The investigation focuses on:

- Suspicious URLs.
- Network connections.
- Binary-related parameters.
- HTTP User-Agent values.
- Communication timestamps.
- Relevant domains and IP addresses.

Actual IOC values should be documented in the IOC List after verification.
