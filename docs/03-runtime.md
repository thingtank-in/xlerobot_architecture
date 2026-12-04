# 03 The runtime

After reading this you can follow a joint reading from a bus thread to a policy and back, and write a client for the
runtime's socket.

Status: 2026-12-04. The bus owners, the camera capture, the socket (`xlerobot_ipc`) and the runtime that wires them
run on the robot: both buses at 197 Hz, three cameras at 30 fps, `robot.*` and `camera.*` served and used by
`xlerobot_teleops`. The 30 Hz policy loop, MCAP logging and the sim backend are still to come.

## One process

`xlerobot_runtime` is a single Rust process that owns both serial buses and the three cameras. There is no ROS 2 and
no message bus between nodes ([Decision 0001](decisions/0001-no-ros2.md)). microduck calls its equivalent `robotd`.

```mermaid
flowchart LR
    subgraph proc[xlerobot_runtime]
        BL[Left bus thread<br/>arm 1-6 + head 7-8]
        BR[Right bus thread<br/>arm 1-6, wheels]
        CAMS[Camera threads<br/>head, left, right]
        CACHE[(Caches<br/>joints with history,<br/>frames, temperatures)]
        LOOP[30 Hz loop<br/>perception, coordinator,<br/>policy, safety]
        SOCK[Socket server<br/>JSON-RPC 2.0]
        LOG[MCAP log]
    end
    BL --> CACHE
    BR --> CACHE
    CAMS --> CACHE
    CACHE --> LOOP
    LOOP -- goals --> BL
    LOOP -- goals --> BR
    CACHE --> SOCK
    SOCK -- intents --> LOOP
    CACHE --> LOG
    LOOP --> LOG
```

Threads never block each other. Bus threads read as fast as the bus allows and write the newest sample into a cache
with a short history. The loop reads caches, decides, and hands goals back. Clients on the socket read the same cache.

## The crates

| Crate | Job | Generic | Stage |
|---|---|---|---|
| `xlerobot_robot` | The `Robot` trait: `observe()`, `command()`, `release()`, joint names. Both backends implement it. | no | 1 |
| `xlerobot_bus` | One owner per port. rustypot transport, register map, LeRobot calibration mapping, `Safety` limits. | mostly | 1 |
| `xlerobot_camera` | V4L2 capture, MJPG pass-through, buffer 2, by USB path, timestamped, one thread per camera. | yes | 1 |
| `xlerobot_ipc` | Socket protocol types, framing, a blocking client and the server; `robotctl` example. Shared by the runtime and every client. | yes | 1 |
| `ball_perception` | Detector and estimator, port of the Python balancer's. | no | 1 |
| `ballistic_tracker` | Kalman filter with gravity: detections in, plane crossing out. | yes | 2 |
| `xlerobot_kinematics` | URDF forward kinematics, camera and paddle poses, IK. | no | 2 |
| `policy_runner` | ONNX policy behind a `PolicyContract`. | yes | 1 |
| `sim_gate` | A `GateSpec` run against MCAP logs from sim and robot. | yes | 1 |
| `coordinator` | Per-arm state machine, ball ownership, policy choice, head aim. | no | 3 |
| `sim_backend` | `Robot` over a Unix socket to a MuJoCo process. | no | 1 |
| `xlerobot_bench` | Bus rate, loop jitter, CPU, memory. | mostly | 0 |
| `xlerobot_runtime` | The binary: config, threads, loop, socket, logging. | no | 1 |

Generic crates use no robot or sport words and build without the `xlerobot_*` crates
([09 Release rules](09-release-rules.md)).

## The `Robot` trait

Defined in `xlerobot_robot`. Units at this boundary: radians and radians per second in the calibrated frame, load as
a signed fraction of maximum output, temperature in Celsius, time as a monotonic `Instant`.

| Call | Meaning |
|---|---|
| `joint_names()` | Names in observation order. |
| `observe()` | The newest cached `Observation` (stamp, joints). Never waits. |
| `command(&Goals)` | Position goals in the same order. On the real robot they pass through `Safety` first. |
| `release()` | Torque off on every joint this backend owns. Must work when the bus is unhealthy. |

`EchoRobot` returns what it was last told and is used to test the layers above.

## The tick

```mermaid
sequenceDiagram
    participant Bus as Bus threads
    participant Cache
    participant Loop as 30 Hz loop
    participant Pol as Policy (ONNX)
    participant Safe as Safety
    Bus->>Cache: sync read every ~1.2 ms per bus
    Loop->>Cache: observe() newest sample + frame
    Loop->>Pol: observation per contract
    Pol-->>Loop: actions
    Loop->>Safe: goals
    Safe-->>Bus: clamped goals, one sync write per bus
    Loop->>Loop: log tick to MCAP
```

The tick is 33.3 ms. The balancer tolerates 0 to 4 frames of extra delay, so the budget for perception, inference
and the write is well under one tick. Missed ticks are counted and reported in `robot.health`.

## Safety

`xlerobot_bus::Safety` is the one place limits live. Every goal from a policy or a client goes through it on the bus
thread, so a bad policy output or a wrong client frame cannot drive an arm into the cart.

| Limit | Default | Why |
|---|---|---|
| `max_temp_c` | 65 | the left shoulder tripped its cut-out at 71 C holding a pose |
| `max_step_deg` | 15 | a jump means a bad output or a wrong frame |
| `home_tolerance_deg` | 5 | a joint that cannot reach home is blocked or has no torque |
| `limit_margin_deg` | 6 | keep goals inside the calibrated range |
| `min_voltage_v` | 10.5 | hold and report under this |
| `max_comm_errors` | 5 | consecutive bus errors before the arm is held |

Today: applied every bus tick by the owner thread: goals clamped to the calibrated range minus the margin and to
`max_step_deg` from the present position; a temperature over the limit on three consecutive plausible readings of one
motor, or `max_comm_errors` consecutive read failures, puts the bus in `fault` (torque off, goals ignored) until
`robot.enable`. A single reading that jumps more than 10 C from the previous one is dropped as a corrupted reply.

## Configuration

`config/xlerobot.toml` in `xlerobot_rust`, paths resolved on the robot:

| Key | Meaning |
|---|---|
| `calibration` | the LeRobot JSON for the whole robot |
| `rate_hz` | loop rate, 30 |
| `[safety]` | the table above |
| `[arms.left]`, `[arms.right]` | `port`, `calib_prefix`, `bus_marker_id`, `camera` (by-path) |

CLI: `--config <file>`, `--sim` to use the sim backend.

## The socket API

JSON-RPC 2.0, one object per line, over a Unix socket (`/run/xlerobot/robotd.sock` under systemd,
`~/.xlerobot/robotd.sock` in development). Every client sends the same calls: the web page, a gamepad daemon, a
script. The runtime answers, and the safety layer applies ([Decision 0007](decisions/0007-teleops-follows-microduck.md)).

| Method | Params | Answer or effect |
|---|---|---|
| `robot.subscribe` | `{hz}` | turns the connection into a `robot.state` stream at up to the loop rate |
| `robot.state` (notification) | | joints (raw, normalised, degrees), goals, loads, temperatures, bus rate, mode, `t_ns` |
| `robot.health` | | loop rate achieved, missed ticks, bus errors, temperatures, voltage, verdict |
| `robot.enable` | `{on}` | torque on or off, both arms and head |
| `robot.home` | | go to the home pose; fails if a joint cannot reach it within tolerance |
| `robot.arm` | `{arm, joints: {name: value}, unit}` | position intents, step-limited and range-clamped |
| `robot.head` | `{pan, tilt, unit}` | head intents |
| `robot.arm_ee` (later) | `{arm, x, y, pitch}` | end-effector intents, solved by `xlerobot_kinematics` in the runtime |
| `robot.base` | `{vx, vy, wz}` | base velocity, zeroed by a 500 ms watchdog |
| `robot.claim` | `{name}` | become the one connection allowed to send intents; answers with the owner if taken |
| `robot.stop` | | zero every intent now, base first |
| `robot.release` | | torque off everywhere |
| `camera.list` | | ids, paths, resolution, fps |
| `camera.subscribe` | `{id, fps}` | the connection becomes a binary frame stream |

A `camera.subscribe` stream is length-prefixed: 4 bytes big-endian length, a JSON header (`id`, `t_ns`, `seq`, `w`,
`h`), then the JPEG bytes exactly as the camera produced them. Frames are never re-encoded.

Calibration is not on the socket. It rewrites EEPROM and must run with the runtime stopped
([04 Bus and calibration](04-bus-and-calibration.md)).

## Logging

Every tick, every observation, every goal and every policy output goes to an MCAP file; Foxglove opens it. The same
logs are what `sim_gate` compares between sim and robot ([07 Training handoff](07-training-handoff.md)).

## What ROS 2 would have given, and the replacement

| ROS 2 feature | Replacement |
|---|---|
| TF2, URDF, robot_state_publisher | `xlerobot_kinematics` with the `k` crate |
| rosbag2 | MCAP written from Rust |
| RViz, Foxglove bridge | Foxglove on the MCAP files; a live viewer later |
| Lifecycle nodes | the coordinator's per-arm state machine |
| Parameters | TOML plus the socket |
| A sim node with the same topics | the `Robot` trait with a sim backend |
| Topics between nodes | function calls inside one process; the socket for external clients |

## Open items (Stage 0 and 1)

- Rust V4L2 capture of three cameras at 30 fps together.
- Which ONNX Runtime the Jetson gets from `ort` on aarch64.
- Loop jitter at 30 Hz with both buses and the head on the Orin.
