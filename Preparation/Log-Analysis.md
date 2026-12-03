# Preparation – Log Analysis

## Objective

The objective of this phase is to prepare the Windows forensic artefacts and understand the available event logs before starting the incident investigation.

## Evidence Overview

The investigation includes the following artefacts:

| Artefact | Description |
|---|---|
| `capture.pcapng` | Network traffic capture used to investigate suspicious communications. |
| `sysmon.evtx` | Sysmon event logs containing endpoint activity and process-related events. |
| `windows.evtx` | Windows Event Logs containing system and security-related events. |

## Investigation Approach

The collected artefacts will be examined to identify suspicious activities and reconstruct the attack chain.

The analysis will focus on:

- Windows Event Log analysis.
- Sysmon event investigation.
- Process execution and file activity.
- Network communication analysis.
- Correlation of events across different evidence sources.

## Status

Preparation phase – In Progress.
