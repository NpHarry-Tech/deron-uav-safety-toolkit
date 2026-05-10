# Example Risk Register: Beginner UAV Hover Test

> **Educational Disclaimer**: This example is educational only and is not legal, airworthiness, flight approval, or certification guidance.

## Project

- Beginner quadcopter hover test (low altitude, controlled open area)

## Scope

- Preflight through short hover validation and landing review.

## Risk Register

| ID | Hazard/Risk | Cause | Effect | Severity | Likelihood | Risk Level | Existing Control | Mitigation | Owner | Status |
|---|---|---|---|---:|---:|---:|---|---|---|---|
| R-001 | Propeller injury | Operator too close during arming/disarming | Laceration injury | 5 | 2 | 10 | Arming discipline and marked pilot zone | Add prop awareness briefing and spotter callouts | Test lead | Mitigating |
| R-002 | Flyaway | Link loss or incorrect failsafe setup | Loss of control, public hazard | 5 | 2 | 10 | Bench failsafe check | Verify failsafe response each test day; define abort area | Flight operator | Mitigating |
| R-003 | Battery sag | Battery aged or insufficient charge | Sudden power loss, hard landing | 4 | 3 | 12 | Voltage precheck | Enforce minimum voltage and short initial hover duration | Power owner | Monitoring |
| R-004 | Wind drift | Gusts exceed beginner control margin | Drift into unsafe zone | 4 | 3 | 12 | Basic weather check | Set conservative wind limit and postpone when exceeded | Safety lead | Open |
| R-005 | Loose propeller | Incomplete tightening or vibration loosening | Thrust loss and instability | 5 | 2 | 10 | Preflight prop inspection | Add torque mark and second-person check | Mechanic | Mitigating |

## Summary

Top near-term risks are battery sag and wind drift. The team should enforce conservative weather and power thresholds before each hover attempt.
