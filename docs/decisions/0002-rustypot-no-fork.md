# 0002 rustypot as a crate, no fork

Status: accepted. Date: 2026-12-02.

## Context

The Feetech STS3215 bus needs a transport with sync read and sync write. rustypot (Pollen Robotics) is on crates.io,
is the crate LeRobot 0.7 uses, and was already proven on these arms at 250 Hz by the gravity-compensation project.

## Decision

Depend on `rustypot` from crates.io. Keep our register map, calibration mapping and safety layer in `xlerobot_bus`
on top of its raw read and write calls. Send fixes upstream rather than fork.

## Consequences

- The EEPROM lock behaviour and the register map match LeRobot, so calibration files are interchangeable.
- A rustypot release that changes the raw API is absorbed in one crate.
