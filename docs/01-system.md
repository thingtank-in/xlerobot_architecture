# 01 The system

After reading this you can name every part of the robot and both computers, and say which process runs where.

Status: facts measured 2026-11 on JetPack 6 and re-checked 2026-12-04 on JetPack 7.2.2. Process status as of
2026-12-04 evening.

## The robot

A MakerMods XLeRobot: two SO-101 arms on a cart with a three-wheel omni base and a two-axis head. Seventeen Feetech
STS3215 servos on two serial buses, three USB cameras on one USB 2.0 hub.

| Part | Motors | Bus | Ids |
|---|---|---|---|
| Left arm | shoulder_pan, shoulder_lift, elbow_flex, wrist_flex, wrist_roll, gripper | left (`/dev/ttyACM0`) | 1-6 |
| Head | pan (head_motor_1), tilt (head_motor_2) | left | 7, 8 |
| Right arm | same six joints | right (`/dev/ttyACM1`) | 1-6 |
| Base | left, back, right wheel (velocity mode) | right | 7, 8, 9 |

| Camera | Where | USB path on JetPack 7.2.2 |
|---|---|---|
| head | between the arms, looks forward and down | `usb-0:2.1` |
| left wrist | on the left gripper | `usb-0:2.3` |
| right wrist | on the right gripper | `usb-0:1.1` |

Ids repeat across the two buses, so a swapped port is detected by pinging a marker id that exists on one bus only:
7 on the left (head), 9 on the right (wheel). The cameras all report the same serial number, so they are opened by
USB path, never by `/dev/videoN` ([05 Cameras](05-cameras.md)).

Supply 12.1 V. Servo firmware 3.10.

## The computers

| | Jetson Orin Nano (on the robot) | Laptop |
|---|---|---|
| OS | JetPack 7.2.2, Ubuntu 24.04, kernel 6.8 tegra | Ubuntu, ROS Jazzy installed but unused here |
| Toolchain | rustup stable, uv | cargo, uv, Python 3.12 |
| Owns | both serial buses, the cameras, the runtime, teleops, calibration | training, simulation, experiments, docs |
| Reaches the other | no | ssh to the Orin, browser to teleops |

The Orin carries only thingtank-in code. No conda, no LeRobot, no ROS. The two machines share a Wi-Fi network; the
link is slow and drops under large transfers, so big copies go over Ethernet ([08 The board](08-board.md)).

## Processes

```mermaid
flowchart TB
    subgraph orin[Jetson Orin Nano]
        RT[xlerobot_runtime<br/>one process: both bus threads, three camera threads,<br/>30 Hz control loop, safety, MCAP log, Unix socket]
        TELE[xlerobot_teleops<br/>axum web server + WebSocket,<br/>client of the socket]
        CAL[xlerobot_calibrate<br/>opens the buses directly,<br/>only while the runtime is stopped]
        BENCH[xlerobot_bench<br/>bus timing, stopped runtime]
    end
    subgraph laptop[Laptop]
        TRAIN[xlerobot_rl + playground<br/>MuJoCo, training, ONNX export, sim gate]
        BROWSER[Browser]
    end
    BROWSER <-->|WebSocket| TELE
    TELE <-->|JSON-RPC| RT
    TRAIN -->|ONNX + contract TOML, copied over| RT
    RT -->|MCAP logs, copied back| TRAIN
```

| Process | Repo | Runs where | Owns the ports | Status |
|---|---|---|---|---|
| `xlerobot_runtime` | xlerobot_rust | Orin | yes, while running | both buses at 197 Hz, three cameras, socket API; no policy loop yet |
| `xlerobot_bench` | xlerobot_rust | Orin | yes, briefly | works |
| `xlerobot_calibrate` | xlerobot_calibrate | Orin | yes, runtime must be stopped | `check`, `show`, `manual`, `auto` built on the board; `auto` not yet run on the arms |
| `xlerobot_teleops` | xlerobot_teleops | Orin | no, client of the runtime | drives the robot from a browser |
| training, sim, gate | xlerobot_rl, xlerobot_playground | laptop | no | scaffold |

Only one process may hold a serial port at a time. The runtime, the bench and the calibrator are therefore mutually
exclusive; teleops is not, because it never opens a port ([03 The runtime](03-runtime.md)).

## The control loop in one paragraph

Each bus thread sync-reads its motors (position, speed, load) and writes the newest values into a cache. Each camera
thread does the same with timestamped MJPG frames. At 30 Hz the control loop reads the caches, runs perception and
the coordinator, asks the active ONNX policy for goals, passes the goals through the safety layer, and hands them to
the bus threads as one sync write per bus. The loop never waits on hardware. A client on the socket sees the same
cache as a `robot.state` stream and sends intents that go through the same safety layer.

## Numbers that shape the design

| Quantity | Value | Measured |
|---|---|---|
| 6-motor sync read (position, speed, load) | 1.16 ms | 2026-11, again 2026-12-04 |
| Sync-read rate on one bus | about 860 Hz | 2026-12-04 |
| Control loop | 30 Hz | design |
| Camera | MJPG 30 fps, buffer 2; wrists 640x480, head 640x360 (USB 2.0 bandwidth) | 2026-12-04 |
| Balancer delay budget | 0 to 4 frames (0 to 133 ms) | from training |
| Thermal stop | 65 C (left shoulder tripped at 71 C) | 2026-11 |
