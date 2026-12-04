# 06 Teleops: cameras and full control from a browser

After reading this you can explain how a browser on the LAN sees the three cameras and drives both arms, the head and the
base, which process owns what on the Orin, what the wire protocol looks like at each hop, and why the old Python stack is
not being carried over. You can also tell what exists today and in which order the pieces get built.

Status: built and driven 2026-12-04. `xlerobot_teleops` runs on the Orin and drives both arms, the head and the base
from a browser over WiFi (demo videos in its README). The old stack (`xlerobot-ops` + `web_control`) remains only as
the reference for the control surface.

Related: [03-runtime.md](03-runtime.md) (the runtime that owns the hardware), [05-cameras.md](05-cameras.md) (capture
settings and USB paths), [04-bus-and-calibration.md](04-bus-and-calibration.md) (units and limits),
[decisions/0007-teleops-follows-microduck.md](decisions/0007-teleops-follows-microduck.md),
[decisions/0009-mjpeg-over-websocket-first.md](decisions/0009-mjpeg-over-websocket-first.md).

## 1. The shape, borrowed from microduck

[pollen-robotics/microduck](https://github.com/pollen-robotics/microduck) runs eight daemons on one board. One of them,
`robotd`, is the only thing that touches a motor. Every other process is a client that sends the same JSON-RPC calls over a
Unix socket: the gamepad daemon, the phone path, the CLI, and `mediad`, which owns the camera and serves the web console.
The console is a single `index.html` embedded in the `mediad` binary with `include_str!` and served by axum on the robot
itself. There is nothing to run on a laptop.

XLeRobot follows the same split, with fewer processes:

| microduck | Owns | XLeRobot equivalent | Owns here |
|---|---|---|---|
| `robotd` | the servo bus, the control loop, safety, `robot.*` on a Unix socket | `xlerobot_runtime` (in `xlerobot_rust`) | both serial buses, the three cameras, the 30 Hz loop, safety, `robot.*` and `camera.*` on a Unix socket |
| `mediad` + `webclient/index.html` | the camera, WebRTC, the embedded console page on port 8080 | `xlerobot_teleops` | the embedded console page, the WebSocket to each browser tab, relaying between tab and runtime socket. Owns no hardware |
| `padd` (gamepad), `duckctl` (laptop CLI), `btd` (phone) | nothing, transports only | later clients (`xlerobot_ctl`, a gamepad daemon) | nothing. They send the same calls `xlerobot_teleops` sends |
| `robotctl` maintenance namespace | calibration and service tasks through the daemon | `xlerobot_calibrate` | runs with the runtime stopped and links `xlerobot_bus` directly (see 04) |

Two differences from microduck are deliberate. The cameras live in the runtime rather than in the teleop process, because
perception for the ping-pong stages runs in the control loop and needs the frames in-process; teleop reads them over the
socket. And video goes over a WebSocket as MJPEG rather than over WebRTC, for now (section 8).

Rules that follow from the shape:

- **Only `xlerobot_runtime` writes to a motor or opens a camera.** `xlerobot_teleops` has no `serialport` and no `v4l`
  dependency.
- **Every client sends the same calls.** A browser tab, a CLI and a future gamepad daemon are indistinguishable to the
  runtime.
- **The page ships inside the binary.** One address to type, one version to reason about, no Node, no Python on the board.

## 2. Processes on the Orin

```mermaid
flowchart LR
    B1[Browser tab, laptop or phone] <-- "WebSocket: JSON text + binary JPEG" --> T
    B2[Second tab, view only] <-- WebSocket --> T
    subgraph orin[Jetson Orin Nano]
        T[xlerobot_teleops<br/>axum, embedded page] <-- "Unix socket: JSON-RPC lines + binary frame stream" --> R
        R[xlerobot_runtime<br/>30 Hz loop, safety]
        R --> BL["/dev/ttyACM0<br/>left arm 1-6, head 7-8"]
        R --> BR["/dev/ttyACM1<br/>right arm 1-6, wheels 7-9"]
        R --> C[3 cameras by USB path<br/>MJPG 30 fps, wrists 640x480, head 640x360]
    end
```

| Process | Listens on | Reaches out to | Runs as |
|---|---|---|---|
| `xlerobot_runtime` | `/run/xlerobot/robotd.sock` (dev: `~/.xlerobot/robotd.sock`) | the two serial ports, the three cameras | systemd unit, `dialout` group |
| `xlerobot_teleops` | TCP 8080 on the LAN (page + WebSocket on one port) | the runtime socket | systemd unit, no device access |

A dead `xlerobot_teleops` leaves the robot holding its last goals with the base watchdog armed. A dead `xlerobot_runtime`
leaves the tab with a plain message naming the socket, not a spinner.

## 3. The runtime socket API

JSON-RPC 2.0, one object per line, UTF-8, on the Unix socket. Requests carry an `id`; notifications do not. This is the
contract `xlerobot_teleops` relays and the one every later client uses. Units at this boundary: degrees in the LeRobot
calibrated frame, normalised units (-100..100 for joints, 0..100 for the gripper) on request, metres per second and degrees
per second for the base.

### 3.1 State out

`robot.subscribe` turns the connection into a stream. The loop publishes into a bounded channel; a slow client drops
frames, never blocks the loop.

```json
{"jsonrpc":"2.0","id":1,"method":"robot.subscribe","params":{"hz":10}}
{"jsonrpc":"2.0","id":1,"result":{"hz":10,"joints":["left_arm_shoulder_pan","left_arm_shoulder_lift","...","head_motor_2"]}}
{"jsonrpc":"2.0","method":"robot.state","params":{"t_ns":812345678,"tick":24410,
  "pos_deg":[0.1,-54.2,96.8,0.3,0.0,14.1,"...",37.4],
  "pos_norm":[1.2,-48.0,97.5,0.4,0.0,61.0,"...",48.9],
  "goal_deg":[0.0,-54.0,97.0,0.0,0.0,14.0,"...",37.0],
  "load":[0.02,-0.31,0.18,0.0,0.0,0.05,"...",0.01],
  "temp_c":[32,32,33,33,33,34,"...",34],
  "base":{"vx":0.0,"vy":0.0,"wz":0.0,"watchdog_ms":0},
  "mode":"teleop","owner":"ws:3","bus_hz":[858,851]}}
```

`robot.health` is polled, not streamed. It answers with the loop rate achieved, missed deadlines, bus error counts, supply
voltage, the hottest motor and the calibration file in use.

```json
{"jsonrpc":"2.0","id":2,"method":"robot.health"}
{"jsonrpc":"2.0","id":2,"result":{"ok":true,"loop_hz":30.0,"missed":0,"bus_errors":[0,0],"voltage_v":12.1,"max_temp_c":34,"calibration":"xlerobot_3wheel.json"}}
```

### 3.2 Intents in

An intent is a wish. The safety layer in the runtime decides what is executable: clamps to the calibrated range minus the
margin, limits the step per tick, refuses anything while a motor is over temperature. The answer says what was accepted.

| Method | Params | What happens |
|---|---|---|
| `robot.arm` | `{"arm":"left","joints":{"shoulder_pan":12.0},"unit":"deg"}` or `"unit":"norm"` | Goal for one or more joints of one arm, step-limited by `Safety.max_step_deg` per tick, held until the next intent |
| `robot.head` | `{"pan":-5.0,"tilt":10.0,"unit":"deg"}` | Same, for head motors 7 and 8 on the left bus |
| `robot.base` | `{"vx":0.2,"vy":0.0,"wz":0.0}` | Body velocity in m/s and deg/s, resent by the client; the runtime zeroes it after 500 ms without a new one |
| `robot.stop` | `{}` | Base to zero now, every arm goal set to its present position. Never rate-limited, never queued behind anything |
| `robot.enable` | `{"on":true}` | Torque on or off for everything the runtime owns |
| `robot.home` | `{"arm":"left"}` or `{}` | Move to the home pose at a fixed slow rate; refuses if a joint cannot get within `home_tolerance_deg` |
| `robot.release` | `{}` | Torque off and release ownership, the call a client makes before it exits |
| `robot.claim` | `{"name":"console"}` | Become the one connection allowed to send intents; answers with the current owner if taken |

```json
{"jsonrpc":"2.0","id":7,"method":"robot.arm","params":{"arm":"left","joints":{"shoulder_pan":40.0},"unit":"deg"}}
{"jsonrpc":"2.0","id":7,"result":{"accepted":{"shoulder_pan":15.1},"clamped":["shoulder_pan"]}}
```

The result above says the goal was cut to 15.1 deg this tick because of the step limit; the client keeps sending and the
joint keeps moving toward 40.

### 3.3 Cameras

`camera.list` names the cameras and their USB paths. `camera.subscribe` turns that connection into a binary stream, so a
client opens one connection per camera it wants and keeps a separate one for JSON.

```json
{"jsonrpc":"2.0","id":3,"method":"camera.list"}
{"jsonrpc":"2.0","id":3,"result":{"cameras":[{"id":"head","path":"platform-3610000.usb-usb-0:2.1:1.0-video-index0","w":640,"h":480,"fps":30},{"id":"left","path":"...2.3...","w":640,"h":480,"fps":30},{"id":"right","path":"...1.1...","w":640,"h":480,"fps":30}]}}
{"jsonrpc":"2.0","id":4,"method":"camera.subscribe","params":{"id":"left","fps":30}}
{"jsonrpc":"2.0","id":4,"result":{"ok":true}}
```

After the `ok`, every message on that connection is one frame:

| Field | Size | Content |
|---|---|---|
| length | 4 bytes, big-endian u32 | bytes that follow |
| header | JSON, terminated by `\n` | `{"id":"left","seq":1812,"t_ns":812345678,"w":640,"h":480,"fmt":"mjpg"}` |
| payload | rest of the message | the JPEG exactly as the camera produced it |

The runtime never decodes or re-encodes a frame for teleop. The camera emits MJPG, the bytes go to the socket, the browser
decodes them. That is the whole video pipeline, and it is why the Orin spends no CPU on it.

## 4. The browser protocol

One WebSocket per tab, on the same port that served the page. The page is vanilla JavaScript with no build step.

| Direction | Frame type | Content | Rate |
|---|---|---|---|
| server to tab | text | `robot.state` relayed as-is, decimated to the `hz` the tab asked for | 10 Hz default, up to 30 |
| server to tab | binary | one camera frame, the same header + JPEG the runtime sent, with a 1-byte camera index in front | up to 30 fps per camera |
| tab to server | text | the same JSON-RPC intents as section 3.2, relayed unchanged to the runtime | as sent, rate-limited below |
| server to tab | text | the runtime's answers, plus `teleop.owner`, `teleop.cameras`, `teleop.error` notifications | on change |

Rules the relay enforces before anything reaches the runtime:

| Rule | Value | Why |
|---|---|---|
| Single owner | the first tab that sends `robot.claim`; others get state and video only | two people cannot fight over one arm |
| Base deadman | 500 ms without `robot.base` from the owner zeroes the base | a frozen tab must not drive the cart into a wall |
| Owner gone | tab closes or no WebSocket ping for 2 s: `robot.stop`, then `robot.release` | the old stack left torque on and the base rolling until its own watchdog fired |
| Intent rate | 50 per second per tab, excess dropped, counted and shown | a slider dragged fast must not queue seconds of goals |
| `robot.stop` | never rate-limited, never queued, sent first | the old stack's stop was a `move` with an unknown direction |
| Video per tab | each tab picks cameras and fps; nothing is sent to a tab that did not ask | three cameras to five tabs over Wi-Fi is the one way to saturate the link |

The tab decodes JPEG with `createImageBitmap` straight from the binary frame and draws it on a canvas. No base64, no
`data:` URLs, no `Image` objects per frame.

## 5. The control surface

What the page offers is what the old stack offered, minus what was broken. Numbers are the old stack's, kept so operators
feel no difference.

### 5.1 Base

| Direction | Body velocity sent |
|---|---|
| forward / backward | `vx` = +0.2 / -0.2 m/s times speed |
| left / right | `vy` = +0.2 / -0.2 m/s times speed |
| rotate left / right | `wz` = +60 / -60 deg/s times speed |
| stop | `robot.stop` |

| Speed setting | Multiplier |
|---|---|
| low | 0.5 |
| medium | 1.0 |
| high | 1.0 (the old UI sent 1.5 and the bridge clipped it; the page now says what it does) |

The runtime turns body velocity into the three wheel speeds with the XLeRobot kinematics from the LeRobot plugin: wheel
radius 0.05 m, base radius 0.125 m, wheels at 240, 0 and 120 degrees minus 90, raw speed capped at 3000 steps/s.

### 5.2 Arms, gripper, head

| Control | Range | Sent as | Note |
|---|---|---|---|
| 12 joint sliders (6 per arm) | -100..100 normalised, or degrees with a toggle | `robot.arm` with `unit` | sliders follow the robot until touched; "sync to robot" button resets them |
| 2 gripper sliders | 0..100 | `robot.arm`, joint `gripper` | the old UI used -100..100 for the gripper, which was wrong |
| head pan, tilt | -100..100 or degrees | `robot.head` | motors 7 and 8 on the left bus |
| home, enable, release, stop | buttons | `robot.home`, `robot.enable`, `robot.release`, `robot.stop` | stop and release never ask for confirmation |

Per-command step clamp: the old bridge limited each `set_arm_joint` to 8 normalised units from the present position and
read the whole bus to find out. The runtime applies `Safety.max_step_deg` per tick from the cached state instead, and keeps
moving toward the goal on later ticks, so a large slider jump arrives at a bounded rate rather than stopping 8 units in.

### 5.3 Keyboard

Base keys repeat every 100 ms while held; releasing the last key sends `robot.stop`. The last key pressed wins; there is no
blending.

| Keys | Action |
|---|---|
| W / S, up / down | forward / backward |
| A / D, left / right | left / right |
| Q / E | rotate left / right |

Arm and head keys come from the old terminal teleop (`xlerobot_laptop_teleop.py`), which the web page never had:

| Left arm | Right arm (numpad) | Action | Step |
|---|---|---|---|
| q / e | 7 / 9 | shoulder_pan - / + | 3 units |
| r / f | / and * | wrist_roll - / + | 3 units |
| t / g | + / - | gripper open / close | 3 units |
| w / s | 8 / 2 | end-effector x - / + | 0.0081 m (EE mode) |
| a / d | 4 / 6 | end-effector y - / + | 0.0081 m (EE mode) |
| z / x | 1 / 3 | pitch - / + | 3 deg (EE mode) |
| c | 0 | arm to home pose | |
| y | Y | 6 cm square test trajectory | not carried over |

| Head | Action | Step |
|---|---|---|
| < / > | motor 1 (pan) - / + | 1 unit |
| , / . | motor 2 (tilt) - / + | 1 unit |
| ? | head to centre | |

### 5.4 End-effector mode: later, via `xlerobot_kinematics`

The old terminal teleop had a 2-link planar IK for the upper arm. It is recorded here so the EE mode reproduces it when
`xlerobot_kinematics` exists; it is not in the first page.

| Constant | Value |
|---|---|
| l1 (upper arm) | 0.1159 m |
| l2 (forearm) | 0.1350 m |
| theta1 offset | atan2(0.028, 0.11257) |
| theta2 offset | atan2(0.0052, 0.1349) + theta1 offset |
| elbow joint clamp | 0.1 to 3.45 rad |
| start point | x 0.1629 m, y 0.1131 m |
| xy step | 0.0081 m |
| degree step | 3 deg |
| P gain toward target | 0.81 |
| wrist coupling | wrist_flex = -shoulder_lift - elbow_flex + pitch |
| loop | 50 Hz |

The runtime does the IK, not the page: the page sends an EE intent (`robot.arm_ee`, to be added with the crate) and the
runtime answers with the joint goals it chose. A page must not carry kinematics constants.

## 6. What the old stack did, and what is not carried over

The old stack: a Python bridge on the Orin (`xlerobot_web_bridge.py`, LeRobot `XLerobot` class, OpenCV capture), ZeroMQ
PUSH/PULL on ports 5555 and 5556 to a FastAPI + python-socketio server on the laptop, a React + Vite client on port 5173,
and a separate terminal keyboard teleop with its own ZeroMQ host. Two exploration passes on 2026-12-04 found these faults.
None of them are reproduced.

| Fault in the old stack | Where | What the new design does instead |
|---|---|---|
| Stop never reached the robot: the UI sent `move {direction:"stop"}`, the bridge knew no such direction, the base stopped only when the 0.5 s watchdog fired | client, server, bridge | `robot.stop` is its own method, unqueued, unthrottled, and the relay sends it on owner loss |
| `CONFLATE=1` on the bridge's one data socket kept only the newest message, so frames, state and pongs were dropped | bridge | one JSON connection and one binary connection per camera; bounded channels drop old frames per stream, never across streams |
| Two readers on one ZeroMQ socket: the ping loop and the receiver ate each other's messages, causing false disconnects every few seconds | server | request ids on one connection; no second reader |
| Video decoded and re-encoded by OpenCV, base64 inside JSON over ZeroMQ, base64 again over Socket.IO, resent at 30 Hz from a 5 fps source, labelled 640x480 while captured at 320x240 | bridge, server | the camera's MJPG bytes pass through untouched as binary frames at the camera's rate and size |
| Random-noise fallback frame when the head camera was missing | server | the page says which camera is absent |
| `input()` prompt in `XLerobot.connect()` blocked startup until someone pressed Enter in tmux | bridge | the runtime loads the calibration file and starts; nothing waits on a terminal |
| Cameras opened as `/dev/video0`, `2`, `4` | bridge | by USB path from `config/xlerobot.toml` (see 05) |
| Every arm command zeroed the base, because `send_action` always wrote wheel velocity | LeRobot plugin | the base intent and the arm intents are separate slots in the loop |
| No ownership: every tab could drive; one global streaming flag stopped video for everyone | server | single owner, per-tab video subscriptions |
| Telemetry, battery, latency, FPS and Record were placeholders; joint cards said "deg" for normalised units | client | only values that exist are shown; units are labelled; no Record button until there is a recorder |
| HIGH speed 1.5 clipped to 1.0 silently | server | the setting says 1.0 |
| Gripper slider and clamp used -100..100 for a 0..100 joint | client, bridge | 0..100 |
| Keyboard mode hard-coded robot id `my_xlerobot_pc`, so it used the wrong calibration file | LeRobot host | one calibration path in one config file |
| Rate limit on base commands (20 per second, 2 s penalty) also throttled stops | server | stop is exempt; limits apply per tab to intents only |
| Arm step limit of 8 units per command made a slider jump stop short unless the client looped | bridge | step per tick in the runtime, goal held and reached |
| Client gave up after 5 reconnect attempts | client | reconnect forever with backoff and a visible state |

Two things the old stack had that stay out on purpose: Reset Camera and camera position calls (they were rejected by the
bridge anyway), and the 6 cm square trajectory (a test, not a control).

## 7. Status and order of work

| Piece | Repo | Status today | Order |
|---|---|---|---|
| V4L2 capture, MJPG pass-through, by USB path, timestamps | `xlerobot_rust/xlerobot_camera` | done, 30 fps x 3 | 1 |
| Bus threads, intent slots, Safety per tick, home | `xlerobot_rust/xlerobot_runtime` | done, 197 Hz per bus | 1 |
| Unix socket server, JSON-RPC, `robot.*`, `camera.*` | `xlerobot_rust/xlerobot_ipc` + runtime | done | 1 |
| Client library for the socket (used by teleops and the `robotctl` example) | `xlerobot_rust/xlerobot_ipc` | done | 1 |
| axum server, embedded page, WebSocket relay, ownership, deadman | `xlerobot_teleops` | done; state before frames per tab, newest frame per camera | 2 |
| systemd units for both processes | `orin/` (private) | written, not installed | 2 |
| EE mode | `xlerobot_kinematics` + page | does not exist | 3 |
| Gamepad daemon, CLI | new clients | does not exist | later |

Step 1 is Stage 1 work in the ping-pong plan anyway (the runtime needs the loop, the cameras and a control socket). Teleop
is the first client of that socket and the first thing that proves the API outside the runtime.

## 8. Why MJPEG over WebSocket first, WebRTC later

microduck streams over WebRTC through GStreamer's `webrtcsink`, with a signalling server, TURN for remote access and a data
channel for control. That is the right end state for a robot used away from its LAN. It is not the first step here:

| Consideration | WebRTC | MJPEG over WebSocket |
|---|---|---|
| Works on the LAN with a laptop | yes, after signalling and ICE | yes, one TCP connection |
| Remote access through NAT | yes, with TURN | no |
| Dependencies on the Jetson | GStreamer with the WebRTC plugin and a hardware encoder path, not yet built for JetPack 7.2.2 | none beyond axum |
| CPU on the Orin | encode to H.264 or VP8 | zero, the camera already produced JPEG |
| Latency on the LAN | tens of ms | one frame, about 33 ms, plus decode |
| Bandwidth, 3 cameras at 30 fps | about 1 to 3 Mbit/s | 3 x 70 KB x 30 = about 6 MB/s |
| Secure context for gamepad and microphone APIs | needs TLS either way | needs TLS either way |

6 MB/s is comfortable on Ethernet and marginal on the Orin's Wi-Fi link, which has measured at 6 to 13 MB/s and drops
(see [08-board.md](08-board.md)). The page therefore defaults to the head camera at 30 fps and the wrists at 10, and the
operator raises them when on a cable. WebRTC comes when either remote access or wireless three-camera teleop is actually
needed; the socket API in section 3 does not change for it, only the transport between `xlerobot_teleops` and the browser.
The decision is recorded in [decisions/0009-mjpeg-over-websocket-first.md](decisions/0009-mjpeg-over-websocket-first.md).
