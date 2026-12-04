# 02 The repos

After reading this you can pick the right repo for a change and know what each one must never contain.

Status: 2026-12-04. Five repos exist, two are planned.

## The map

```mermaid
flowchart BT
    RUST[xlerobot_rust<br/>crates + runtime]
    CAL[xlerobot_calibrate] --> RUST
    TELE[xlerobot_teleops] --> RUST
    RL[xlerobot_rl]
    PG[xlerobot_playground] --> RL
    RL -. ONNX + contract .-> RUST
    ORIN[orin, private] -. uses by path .-> RUST
    ARCH[xlerobot_architecture] -. describes .-> RUST
    ARCH -. describes .-> RL
```

Arrows point at dependencies. Rust repos depend on `xlerobot_rust` crates by git dependency today and by crates.io
version once released ([09 Release rules](09-release-rules.md)).

## One table

| Repo | Purpose | Depends on | Must never contain |
|---|---|---|---|
| `xlerobot_rust` | The runtime workspace: `Robot` trait, bus, cameras, perception, tracker, kinematics, policy runner, gate, coordinator, sim backend, bench, the `xlerobot_runtime` binary. | rustypot, serialport, ort (later), v4l (later) | Board-specific paths or addresses beyond `config/xlerobot.toml` defaults; training code; anything only one robot needs. |
| `xlerobot_calibrate` (planned) | `check`, `manual`, `auto`, `show` for the LeRobot calibration JSON. | `xlerobot_bus` | Its own serial code. If a register helper is missing it is added to `xlerobot_bus`. |
| `xlerobot_teleops` (planned) | Web page and WebSocket server on the robot; a client of the runtime socket. | `xlerobot_ipc` (planned crate in xlerobot_rust), axum | Any serial or V4L2 code; a Node build step; a Python server. |
| `xlerobot_rl` | Robot and scene assets, actuator model, task registry, ONNX export with the contract, servo sysid. | mujoco, numpy, onnx; optional playground, mjlab, torch | Runtime code; anything that must run on the Orin. |
| `xlerobot_playground` | Task packages (catch, juggle, pass), experiments with media, hardware add-ons, the ping-pong plan. | `xlerobot_rl` (git source, locked) | Robot assets (they live in xlerobot_rl). |
| `xlerobot_architecture` | This documentation. | nothing | Code. |
| `orin` (private) | Board-only scripts, the systemd units, the facts of this one Jetson. | `xlerobot_rust` crates by relative path | Anything a second robot would want. |
| `.github` | Org profile README. | nothing | |

## The producer rule

`xlerobot_rust` is the only repo that opens a serial port or a camera. The reason is simple: there is one set of
facts about these motors and cameras (register map, EEPROM lock, by-path selection, buffer count) and one place to
get them wrong. A downstream repo that needs a new bus or camera capability sends a pull request to `xlerobot_rust`
and depends on the new version. [Decision 0004](decisions/0004-xlerobot_rust-is-the-producer.md).

## What goes where: worked examples

| Change | Repo |
|---|---|
| A new STS3215 register read | `xlerobot_rust/xlerobot_bus/src/servo.rs` |
| The auto-calibration state machine | `xlerobot_calibrate` |
| A new keyboard binding in the web page | `xlerobot_teleops` |
| A new intent (`robot.wave`) | `xlerobot_rust` (`xlerobot_ipc` types, runtime handler), then the page |
| A new safety limit | `xlerobot_rust/xlerobot_bus/src/safety.rs` and `config/xlerobot.toml` |
| A new MuJoCo task | `xlerobot_playground` if it is an experiment, `xlerobot_rl` if every task needs it |
| The Orin's systemd unit for teleops | `orin` |
| A new camera USB path after a kernel change | `xlerobot_rust/config/xlerobot.toml` and `docs/robot/xlerobot.md`; mirrored constant in `xlerobot_rl` |
| A decision about structure | this repo, `docs/decisions/` |

## Local layout

All checkouts sit side by side under `~/thingtank-in` on both machines, because `orin/` reaches `xlerobot_rust` by
relative path:

```
~/thingtank-in/
  xlerobot_rust/  xlerobot_rl/  xlerobot_playground/  xlerobot_architecture/
  xlerobot_calibrate/  xlerobot_teleops/        (planned)
  orin/                                          (private, laptop and Orin)
  .github/
```

## Identity and licence

All repos: Apache-2.0, public unless marked, commits by the PrinceP account. Each Rust repo carries the same CI shape
(fmt, clippy with warnings denied, tests, an aarch64 cross check). Each Python repo runs ruff and pytest under uv
with a committed lock file.
