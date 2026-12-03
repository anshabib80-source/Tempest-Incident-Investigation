# Log Preparation and Parsing

## Objective
Prepare the Windows forensic artefacts for analysis by converting EVTX files into CSV format using EvtxECmd.

## 1. Windows Event Log

- Input: `windows.evtx`
- Output: `windows.csv`
- Total records: 198
- Records included: 198
- Errors: 0
- Events dropped: 0

## 2. Sysmon Event Log

- Input: `sysmon.evtx`
- Output: `sysmon.csv`
- Total records: 2,559
- Records included: 2,559
- Errors: 0
- Events dropped: 0

## 3. Sysmon Event ID Distribution

| Event ID | Count |
|---|---:|
| 1 | 238 |
| 2 | 2 |
| 3 | 92 |
| 5 | 3 |
| 8 | 3 |
| 11 | 1,024 |
| 12 | 186 |
| 13 | 869 |
| 15 | 6 |
| 22 | 136 |

## Status
Log conversion completed successfully. The generated CSV files are ready for timeline analysis.
