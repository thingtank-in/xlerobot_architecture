# 0005 Board-only code lives in the private orin repo

Status: accepted. Date: 2026-12-04.

## Context

The public repos should describe XLeRobot in general. This one Jetson has an address, a hostname, camera paths that
depend on its kernel, and scripts that only make sense on it. Putting those in `xlerobot_rust` would tie a public
runtime to one robot.

## Decision

A private repo `orin` holds board-only tools, systemd units and facts. It depends on `xlerobot_rust` by relative path,
so both checkouts live under `~/thingtank-in` on the laptop and the board. It is synced by rsync; the board holds no
GitHub credentials.

## Consequences

- The three public repos and this one receive no incidental board-specific changes.
- Tools that grow general (the calibrator) graduate to a public repo.
