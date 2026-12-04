# 0004 xlerobot_rust is the producer

Status: accepted. Date: 2026-12-04.

## Context

Calibration and teleop both need bus access; teleop also needs camera access. Giving each repo its own serial or
V4L2 code would copy the register map, the EEPROM lock rules and the by-path selection into three places.

## Decision

Only `xlerobot_rust` crates open a serial port or a camera. `xlerobot_calibrate` and `xlerobot_teleops` depend on
`xlerobot_bus`, `xlerobot_camera` and `xlerobot_ipc` (git dependency now, crates.io later). A capability they lack is
added upstream with a test, then used downstream.

## Consequences

- Register addresses, lock handling and camera settings have one home.
- Downstream repos stay small and may lag a release while a producer change lands.
- The private `orin` tools follow the same rule by relative path.
