# 0003 One process owns both buses

Status: accepted. Date: 2026-12-02.

## Context

The left bus carries the left arm and the head; the right bus carries the right arm and the wheels. Two-arm tasks
(passing, juggling between arms) need one clock and one safety view. The old Python stack ran a separate host or
bridge per mode and each held the ports.

## Decision

`xlerobot_runtime` opens both ports and the cameras in one process, one thread per port, one cache. Whoever owns the
left bus drives the head; whoever owns the right bus holds the wheels stopped or drives them.

## Consequences

- The runtime, the bench and the calibrator are mutually exclusive on the ports.
- Clients never open a port; they use the socket ([0007](0007-teleops-follows-microduck.md)).
