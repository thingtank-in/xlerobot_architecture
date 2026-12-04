# 0008 Auto calibration is a port of LeRobot pull request 4826, not 3282

Status: accepted. Date: 2026-12-04.

## Context

Manual calibration needs a person at the arm and gives ranges that depend on where they stopped. LeRobot has two
attempts at finding the end stops automatically for Feetech STS3215 arms:

| | Pull request 3282 | Pull request 4826 |
|---|---|---|
| State on 2026-12-04 | closed unmerged (2026-10-21) | open, supersedes 3282 |
| Drive | velocity mode, `Goal_Velocity` 1000, torque 80 % | position mode, goal stepped 200 steps/s, at most 12 deg ahead, torque 50 % |
| Stall | near-zero velocity and `Moving` 0 twice, or overload flag | goal 4 deg ahead and under 0.5 deg of motion for 0.3 s |
| Timeout | accepted as the limit | abort, nothing written |
| Registers | changed in EEPROM during the run | `Lock` 1 throughout, every changed register restored in `finally` |
| Checks | none | plausibility spans, minimum travel, contact check on held joints, start-pose checks |
| Tests | none | 52, on a simulated arm with the firmware 3.10 quirks |

3282 was closed because firmware 3.10 reports `Present_Position` without the offset in velocity mode, a servo can
stay in velocity mode while `Operating_Mode` reads 0, and an aborted run left offsets and limits wiped in EEPROM. An
XLeRobot owner reported stalls until the velocity was cut to 100.

## Decision

`xlerobot_calibrate auto` ports 4826: its plan for the SO-101 follower, its stall detector, move verdicts, reframing
near the encoder wrap, contact check, formulas and restore list, with the same defaults as flags. The user chose
this over 3282 and over carrying both.

## Consequences

- The push against an end stop is bounded by a 12 degree lead and 50 % torque, and a dead process leaves a goal at
  most 12 degrees ahead.
- A crash or Ctrl-C restores the previous registers; a power cycle restores them anyway, because EEPROM was locked.
- The plausibility spans come from one follower each; XLeRobot arms may need them widened after the first runs.
- 4826 is still open upstream, so our port may diverge from what LeRobot finally merges. The ADR is revisited when
  that happens.
