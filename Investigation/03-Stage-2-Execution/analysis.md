# Stage 2 Execution – Malicious Command Analysis

## 1. Investigation Overview

Following the initial investigation of the malicious Word document, additional findings revealed that the document successfully executed a Base64-encoded command.

This discovery indicates that the initial document execution triggered an additional execution stage, requiring further investigation to uncover the actual commands and subsequent system activity.

## 2. Key Findings

The initial findings established the following:

- The malicious document successfully executed a Base64-encoded command.
- Decoding the Base64 string reveals the command chain executed by the document.
- The identified Autostart execution reflects `explorer.exe` as its parent process.
- Child processes associated with `explorer.exe` during the relevant timeframe may provide evidence of subsequent execution activity.

## 3. Base64 Command Analysis

Base64 encoding can be used to represent commands in an encoded format rather than displaying their contents directly.

In this incident, the malicious document successfully executed an encoded Base64 command.

The decoded content is essential for understanding the attacker's execution strategy and identifying the commands triggered by the document.

**Investigation Objective:**

- Identify the encoded command.
- Decode the Base64 content.
- Examine the resulting command chain.
- Identify the processes and execution mechanisms involved.

The exact encoded string and decoded command will be documented once their corresponding forensic evidence is available.

## 4. Process Investigation

The investigation identified `explorer.exe` as the parent process associated with the Autostart execution.

This finding provides an important starting point for investigating subsequent process activity.

The following investigation steps are required:

1. Identify the relevant execution timeframe.
2. Filter Sysmon Process Creation events.
3. Search for processes associated with `explorer.exe`.
4. Examine their command-line arguments.
5. Correlate process identifiers and parent process identifiers.
6. Identify suspicious child processes and their execution relationships.

## 5. Relevant Sysmon Events

Two Sysmon event types are particularly important during this stage.

| Event ID | Event Type | Investigation Purpose |
|---|---|---|
| 1 | Process Creation | Identify processes executed after the malicious document activity. |
| 11 | File Creation | Identify files created during subsequent execution stages. |

### Event ID 1 – Process Creation

This event provides information about process execution, including:

- Image: Executable file path.
- CommandLine: Command-line arguments.
- ProcessId: Identifier of the created process.
- ParentProcessId: Identifier of the parent process.
- ParentImage: Parent executable path.

These fields help reconstruct the process execution chain.

### Event ID 11 – File Creation

This event helps identify files created during the execution stage.

The investigation should correlate file creation timestamps and file paths with suspicious process activity.

## 6. Investigation Significance

The findings suggest that the malicious document execution involved an additional command execution stage.

Investigating the decoded command, process relationships, and newly created files can help reveal the attacker's next actions.

The relationship between `explorer.exe` and its child processes is particularly important for understanding the observed Autostart execution.

## 7. Investigation Status

**Confirmed Findings:**
- Successful execution of a Base64-encoded command.
- `explorer.exe` identified as the parent process associated with the Autostart execution.

**Pending Analysis:**
- Decoded command chain.
- Specific child processes.
- Suspicious command-line arguments.
- Files created during this stage.
- Correlation with subsequent network activity.

**Status:** Stage 2 Execution Identified – Detailed Process Analysis Pending.
## Evidence and Visual Analysis

The following screenshots document process execution activity and DNS-related observations during the Stage 2 execution phase.

### 1. Child Process Investigation – First Observation

![Child Process Investigation 1](../../Evidence/03-Stage-2-Execution/childprocess1.png.png)

### 2. Child Process Investigation – Additional Observation

![Child Process Investigation 2](../../Evidence/03-Stage-2-Execution/childprocess2.png.png)

These screenshots support the investigation of child processes associated with the execution chain.

### 3. DNS Resolver Domain

![Resolver Domain](../../Evidence/03-Stage-2-Execution/resolver.domain4.png)

This evidence is relevant to investigating DNS activity observed during the execution stage.

### 4. Malicious Domain Resolution

![Malicious Domain Resolution](../../Evidence/03-Stage-2-Execution/resolver.malicious.domain3.png.png)

This screenshot documents a DNS-related observation associated with the suspected malicious domain.

## Evidence Correlation

Process execution and DNS observations should be correlated using timestamps and available process information to reconstruct the Stage 2 execution chain.

The exact decoded command and confirmed domain indicators should be documented separately using the
