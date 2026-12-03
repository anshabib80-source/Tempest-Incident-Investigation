# Evidence Integrity Verification

## Objective

Verify the integrity of the collected forensic artefacts by calculating their SHA256 hashes before conducting the investigation.

## Evidence Files

Three primary artefacts were identified:

| File | Description |
|---|---|
| `capture.pcapng` | Network traffic capture |
| `sysmon.evtx` | Sysmon event logs |
| `windows.evtx` | Windows event logs |

## SHA256 Hashes

The following hashes were calculated using PowerShell:

| File | SHA256 |
|---|---|
| capture.pcapng | `CB3A1E6ACFB246F256FBFEFDB6F494941AA30A5A7C3F5258C3E63CFA27A23DC6` |
| sysmon.evtx | `665DC3519C2C235188201B5A8594FEA205C3BCBC75193363B87D2837ACA3C91F` |
| windows.evtx | `D0279D5292BC5B25595115032820C978836878F4333B725998CEF9253E186D60` |

## Verification Notes

SHA256 hashes provide a unique digital fingerprint for each file.

These values were recorded to support evidence integrity checks throughout the investigation.

**Note:** Hash calculation alone does not confirm authenticity. A trusted reference hash is required for comparison.

## Status

Completed.
