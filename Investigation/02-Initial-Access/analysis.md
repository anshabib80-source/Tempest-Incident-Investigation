# Initial Access – Malicious Document Analysis

## 1. Investigation Overview

The initial investigation focused on identifying how the attacker gained access to the compromised workstation.

The incident involved a malicious Microsoft Word document downloaded through Google Chrome. The document was subsequently executed and initiated a chain of suspicious processes.

## 2. Investigation Objectives

- Identify the malicious document.
- Examine how the document was executed.
- Investigate the process creation events associated with Microsoft Word.
- Identify suspicious child processes.
- Establish the initial execution chain.

## 3. Evidence Analysis

### 3.1 Malicious Document

The investigation identified a malicious document involved in the initial compromise.

![Malicious Document](../../Evidence/02-Initial-Access/Malicious-Document1.png.png)

### 3.2 Microsoft Word Execution

The document was opened using Microsoft Word. Its execution is an important starting point for investigating the subsequent process activity.

![Word Execution](../../Evidence/02-Initial-Access/Word-Execution2.png.png)

### 3.3 Sysmon Process Creation Events

Sysmon Event ID 1 records process creation activity. These events help identify the processes launched during the document execution.

![Sysmon Process Creation](../../Evidence/02-Initial-Access/Sysmon-Process-Creation3.png.png)

### 3.4 Additional Process Creation Evidence

Additional process creation events were examined to investigate the execution chain and identify suspicious activity.

![Additional Sysmon Events](../../Evidence/02-Initial-Access/Sysmon-Process-Creation4.png.png)

## 4. Key Observations

- A malicious Microsoft Word document was involved in the initial access stage.
- Google Chrome was associated with downloading the document.
- Microsoft Word executed the document.
- Sysmon process creation events provide evidence for investigating the subsequent execution chain.

## 5. Investigation Status

**Initial Access:** Malicious document execution identified.

Further analysis of the process chain is documented in the Stage 2 Execution investigation.
