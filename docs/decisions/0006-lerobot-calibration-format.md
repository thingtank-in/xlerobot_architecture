# 0006 Keep LeRobot's calibration file format and homing scheme

Status: accepted. Date: 2026-12-04.

## Context

XLeRobot was calibrated with LeRobot (`lerobot-calibrate` for the arms, the XLeRobot plugin for the whole robot).
The result is one JSON per robot with `id`, `drive_mode`, `homing_offset`, `range_min` and `range_max` per motor,
and the homing offset written into each STS3215's EEPROM. Poses, home files and recorded datasets from the Python
stack are expressed in that frame. The Rust runtime needs a calibration too, and could define its own format.

## Decision

The Rust stack reads and writes the LeRobot file unchanged, at the same path, with the same field meanings and the
same normalisation formulas (`DEGREES` = `(raw - mid) * 360 / 4095`, `RANGE_0_100` for the gripper). The motor keeps
applying the offset; Rust never re-applies it. The Rust calibration tools produce a file LeRobot can load, and the
runtime loads a file LeRobot produced.

## Consequences

- Every pose, home file and dataset from the Python days stays valid, and LeRobot users can switch between the two
  stacks without recalibrating.
- A reflash of the robot computer does not lose calibration: the offset is in motor EEPROM, and the JSON is one file
  to copy back. Verified on 2026-12-04 after the JetPack 7.2.2 flash.
- The Rust side inherits LeRobot's quirks: one file for the whole robot with device prefixes, `wrist_roll` recorded as
  a full turn, ranges that depend on where the operator stopped in manual calibration.
- Calibration stays an offline tool that links the bus crate directly; it is not a runtime API.
