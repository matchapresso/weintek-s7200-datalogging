### Trigger-Based Data Logging with Weintek MT8106iP and Siemens S7-200 SMART

Every press of a physical Pause button records exactly one row (counter value, pause count, timestamp) on the HMI. Resume and Reset are operated from the HMI screen.

### Overview

On a sheet folding machine for superabsorbent polymer sheet, a metal detector stops the folding process and the system shows the meter position where the metal was detected. In the existing system, the recorded data had two problems that affected reports sent to Quality Assurance and Product Development:

- The displayed data was delayed. For example, metal detected at 15:30:24 was logged with the meter value from 15:31:00.
- Some events were recorded more than once.

This project reworks the logging logic in the PLC ladder so that each detection event is logged exactly once, with the meter value at the moment of detection.

### System architecture

- HMI: Weintek MT8106iP, programmed in EasyBuilder Pro
- PLC: Siemens S7-200 SMART, programmed in STEP7-MicroWIN SMART
- Link: Ethernet, native Siemens driver in EasyBuilder Pro
- Physical input: Pause button on I0.0 (momentary, sinking input)
- Virtual inputs: Resume and Reset buttons and the pause lamp on the HMI

### Key features

- One log row per Pause press using rising-edge detection, so holding the button never creates duplicate rows.
- Resume keeps the log; Reset clears only the counter.
- Automatic reset when the counter reaches a set value.
- Lamp turns on while paused.
- Log table shown with the History Data Display object.

Log format:

| No | Timestamp | Counter | Pause count |
| --- | --- | --- | --- |
| 1 | dd-mm-yy hh:mm:ss | (VALUE IN NUMBERS) | 1 |

### PLC logic

| Network | Function |
| --- | --- |
| 1 | Start/resume (top) and pause (bottom) |
| 2 | Counter in VW100, driven by a timer (PT 10, +5 per second) |
| 3 | Reset |

Additional addresses: pause counter in VW102, pause lamp on M11.0.

### Address map

| Address | Type | Purpose |
| --- | --- | --- |
| I0.0 | Physical input | Pause button |
| VW100 | 16-bit unsigned | Counter |
| VW102 | 16-bit unsigned | Pause count |
| M1.1 | Bit | Pause lamp |
| M0.1  | Bit | Resume (HMI) |
| M0.3  | Bit | Reset (HMI) |


### Technical decisions

- Native Siemens driver instead of Modbus: the HMI uses the same VW/VB/VD and M addresses as the ladder, so no separate Modbus address table is needed. Modbus RTU over a serial cable was tested first.
- Ethernet instead of RS-485: the MT8106iP has an Ethernet port.
- 16-bit unsigned for all values: counter, reset value, and log columns stay consistent between PLC and HMI.
- Rising edge for logging: one trigger per press regardless of how long the button is held.
- HMI designed and tested first with a simulated counter on local HMI addresses (LW/LB), then switched to the PLC addresses.

### Challenges and solutions

- **Challenge: Logged meter values were out of date.**
  The recorded meter did not match the detection time, so the reported location of the metal was not reliable.
  **Solution:** the meter value is captured and held in the PLC at the moment of detection, and the HMI logs that held value instead of the live value.

- **Challenge: Duplicate records for a single detection.**
  One detection could produce several log entries.
  **Solution:** Triggered logging with rising-edge detection in the ladder, so one signal change produces one log row no matter how long the signal stays on.

- **Challenge: Verifying the logic without stopping the machine.**
  The detector signal could not be triggered at will on a running line.
  **Solution:** Simulated the detector with a momentary NO push button wired as PNP to an S7-200 SMART sinking input (European style), and tested pressing it briefly, holding it, and pressing it repeatedly.

### Folder structure

```
02-weintek-s7200-datalogging/
├── README.md
├── ladder/          (PDF export, project file if allowed)
├── address-map/     (xlsx and csv)
├── hmi/             (EasyBuilder Pro project)
└── docs/
    ├── flowchart.png
    └── images/      (screenshots, demo video or GIF)
```

### Tools and versions

EasyBuilder Pro, STEP 7-Micro/WIN SMART, Weintek MT8106iP, Siemens S7-200 SMART

