# Example Basic FMEA: UAV Power System

> **Educational Disclaimer**: This example is educational only and is not legal, airworthiness, flight approval, or certification guidance.

## Project

- Beginner UAV power reliability review

## System / Subsystem

- Power system: battery, connector path, wiring, and power distribution

## FMEA Table

| ID | Function | Failure Mode | Cause | Effect | Severity | Occurrence | Detection | RPN | Current Control | Recommended Action | Owner | Status |
|---|---|---|---|---|---:|---:|---:|---:|---|---|---|---|
| F-001 | Supply power to flight system | Battery connector disconnects | Incomplete seating or vibration | Sudden power loss and possible crash | 10 | 3 | 4 | 120 | Visual connector check | Add retention strap and tug-test before flight | Power lead | Open |
| F-002 | Maintain voltage under load | Battery voltage sag | Aged battery or high current draw | Unstable thrust and forced landing | 8 | 4 | 4 | 128 | Preflight voltage check | Set conservative voltage alarms and reduce test duration | Power lead | Open |
| F-003 | Carry current safely | Wire overheats | Undersized wire or damaged insulation | Thermal hazard and power interruption | 9 | 3 | 5 | 135 | Bench idle temperature check | Verify wire gauge and inspect insulation every session | Build lead | Open |
| F-004 | Distribute power reliably | Power distribution fault | Solder/connection defect | Intermittent resets and loss of control | 9 | 3 | 6 | 162 | Basic continuity test | Add vibration check and rework weak joints | Electronics lead | Open |
| F-005 | Provide healthy energy source | Battery damaged before flight | Impact, swelling, or poor storage | Elevated failure risk during operation | 10 | 2 | 3 | 60 | Visual inspection | Quarantine damaged packs and enforce storage SOP | Safety lead | Mitigating |

## High-Risk Review

Rows with RPN >= 120 require corrective action before routine flight testing.

## Action Summary

Prioritize connector retention, voltage alarm tuning, and distribution integrity checks before next outdoor test.

## Review Decision

- Proceed with constraints (only controlled low-risk test after mitigations are verified).
- Reviewer(s): Safety lead, power lead
- Date: 2026-05-10
