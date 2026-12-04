# xlerobot_architecture

How the thingtank-in XLeRobot stack fits together: one Rust runtime on the robot, training on a laptop, and a few
small repos around them. This repo is documentation only. Read it before touching any of the code repos.

Status: written 2026-12-04 and updated the same day once the runtime served both buses, the cameras and the socket on
the robot. Each page says what exists today and what is planned.

## Reading order

| Page | After reading it you can |
|---|---|
| [01 The system](docs/01-system.md) | Name every part of the robot, both computers, and which process runs where. |
| [02 The repos](docs/02-repos.md) | Pick the right repo for a change and know what it must never contain. |
| [03 The runtime](docs/03-runtime.md) | Follow a joint reading from the bus thread to a policy and back, and the socket API clients use. |
| [04 Bus and calibration](docs/04-bus-and-calibration.md) | Read and write STS3215 registers safely and recalibrate an arm, by hand or automatically. |
| [05 Cameras](docs/05-cameras.md) | Open the three cameras by USB path at 30 fps and know who consumes the frames. |
| [06 Teleops](docs/06-teleops.md) | Drive the robot from a browser and know why the web server runs on the robot. |
| [07 Training handoff](docs/07-training-handoff.md) | Take a policy from xlerobot_rl to the runtime through ONNX, a contract and a gate. |
| [08 The board](docs/08-board.md) | Set up the Jetson Orin Nano from zero and know what lives in the private `orin` folder. |
| [09 Release rules](docs/09-release-rules.md) | Decide whether a crate is generic, how it is versioned and when it goes to crates.io. |
| [Decisions](docs/decisions/) | See why each structural choice was made, one dated note per decision. |

## The system on one screen

```mermaid
flowchart LR
    subgraph laptop[Laptop]
        RL[xlerobot_rl<br/>MuJoCo envs, training,<br/>ONNX export]
        PG[xlerobot_playground<br/>tasks, experiments]
        BROWSER[Browser]
        PG --> RL
    end
    subgraph orin[Jetson Orin Nano]
        RT[xlerobot_runtime<br/>both buses, cameras,<br/>30 Hz loop, safety]
        TELE[xlerobot_teleops<br/>web page + WebSocket]
        CAL[xlerobot_calibrate<br/>runs with the runtime stopped]
        SOCK((Unix socket<br/>JSON-RPC))
        TELE --> SOCK --> RT
    end
    subgraph robot[XLeRobot]
        LB[Left bus: arm 1-6, head 7-8]
        RB[Right bus: arm 1-6, wheels 7-9]
        CAMS[3 USB cameras]
    end
    RL -- ONNX + contract --> RT
    BROWSER <-- WebSocket --> TELE
    RT --> LB
    RT --> RB
    CAMS --> RT
    CAL -.-> LB
    CAL -.-> RB
```

Two rules shape everything:

1. **`xlerobot_rust` is the producer.** Only its crates open a serial port or a camera. Every other repo depends on
   those crates and adds nothing that touches hardware. [Decision 0004](docs/decisions/0004-xlerobot_rust-is-the-producer.md).
2. **Nothing but the runtime commands a motor while it runs.** Teleop, the gamepad, a script: all send the same
   intents to the runtime's socket. The runtime's safety layer decides what is executed.
   [Decision 0007](docs/decisions/0007-teleops-follows-microduck.md).

## Repos

| Repo | What | Visibility | Status (2026-12-04) |
|---|---|---|---|
| [xlerobot_rust](https://github.com/thingtank-in/xlerobot_rust) | The runtime: Cargo workspace, 13 crates, config, docs. | public | Stage 1 in progress: both buses, three cameras and the socket API run on the robot; policy loop and logging not yet |
| [xlerobot_rl](https://github.com/thingtank-in/xlerobot_rl) | Training package: robot assets, actuator model, tasks, ONNX export. | public | assets, the XLeRobot MuJoCo scene, IK, contract writer |
| [xlerobot_playground](https://github.com/thingtank-in/xlerobot_playground) | Task packages, experiments, hardware add-ons, the ping-pong plan. | public | juggle sim baseline (both arms, head camera aim, video) |
| [xlerobot_architecture](https://github.com/thingtank-in/xlerobot_architecture) | This repo. | public | written |
| [xlerobot_calibrate](https://github.com/thingtank-in/xlerobot_calibrate) | Check, manual and auto calibration of the arms, with a MuJoCo twin that writes the auto plans. | public | `check` and `show` verified on the robot; `auto` written and twin-checked, not yet run on the arms |
| [xlerobot_teleops](https://github.com/thingtank-in/xlerobot_teleops) | Camera feeds and full control from a browser, served from the robot. | public | drives the robot; demo videos in its README |
| [orin](https://github.com/thingtank-in/orin) | Board-only tooling and facts for this one Jetson. | private | in use |
| [.github](https://github.com/thingtank-in/.github) | Org profile. | public | written |

## Prior art

- [pollen-robotics/microduck](https://github.com/pollen-robotics/microduck): the runtime and daemon pattern this
  stack follows. Different robot, no code shared.
- [pollen-robotics/rustypot](https://github.com/pollen-robotics/rustypot): the Feetech bus layer, used as a crate.
- [huggingface/lerobot](https://github.com/huggingface/lerobot): the calibration file format and the auto-calibration
  algorithm (PR 4826) the Rust tools follow, so files stay interchangeable.

Licence: Apache-2.0.
