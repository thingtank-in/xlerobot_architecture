# 0007 Teleoperation follows microduck: one owner of the hardware, clients on a socket

Status: accepted
Date: 2026-12-04

## Context

The previous teleop stack spread one job over three processes on two machines: a Python bridge on the Orin holding the
LeRobot robot class, a FastAPI + Socket.IO server on the laptop, and a React client built with Node. It needed tmux
windows, a blocking calibration prompt, and a laptop just to show a page. Its stop button never reached the robot.

The user asked how Pollen Robotics does it. In microduck, `robotd` is the only process that touches a motor and serves
JSON-RPC 2.0 over a Unix socket; `mediad` owns the camera and serves a single embedded `index.html` from the robot;
the gamepad daemon, the CLI, the phone path and the web console are equal clients sending the same calls. The user also
set the rule that `xlerobot_rust` is always the producer: only its crates open ports and cameras.

## Decision

- `xlerobot_runtime` (in `xlerobot_rust`) owns both serial buses and the three cameras, runs the loop and the safety
  layer, and serves `robot.*` and `camera.*` as JSON-RPC 2.0 over a Unix socket. Nothing else commands a motor.
- `xlerobot_teleops` is a separate public repo and a separate process on the Orin. It embeds the console page with
  `include_str!`, serves it with axum on one port, and relays between each browser tab's WebSocket and the runtime
  socket. It has no hardware dependencies.
- The cameras stay in the runtime rather than in the teleop process, unlike microduck, because the ping-pong
  perception needs frames in the control loop. Teleop reads them over the socket as untouched MJPG.
- Calibration is not a daemon call. `xlerobot_calibrate` runs with the runtime stopped and links `xlerobot_bus`.
- Later clients (a CLI, a gamepad daemon) use the same socket calls. The page is not special.

## Consequences

- The runtime needs a socket server, intent slots and a client crate (`xlerobot_ipc`) before teleop exists. That is
  Stage 1 work the ping-pong plan already schedules, so teleop becomes the first client that proves the API.
- Teleop and policies can run at the same time; the old stack and the runtime could not share the ports.
- No Node and no Python on the board. One address to type.
- Ownership, deadman and stop semantics live in one place (the relay plus the runtime), not in three.
- Details: [../06-teleops.md](../06-teleops.md).
