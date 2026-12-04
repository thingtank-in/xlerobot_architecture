# 07 Training handoff

After reading this you can take a policy from `xlerobot_rl` to the runtime through ONNX, a contract and a gate, and
run the runtime against the simulator instead of the robot.

Status: 2026-12-04. The contract format exists on both sides (Python writer, Rust reader). `xlerobot_rl` builds the
whole XLeRobot in MuJoCo (both paddle arms, the pan/tilt head camera, a white ball per paddle) and
`xlerobot_playground` runs a rule-based juggler on it: both arms bouncing for 20 s from the true ball state, the head
keeping both balls in frame ([scoreboard](https://github.com/thingtank-in/xlerobot_playground/blob/main/experiments/pingpong/README.md)).
Training stays on CPU MuJoCo 3.17, the recipe of zecice's balancer and
[asimov-pingpong-balance](https://huggingface.co/cetiennec/asimov-pingpong-balance); the GPU port is the fallback.
The sim backend socket and the gate runner are Stage 1.

## The loop

```mermaid
flowchart LR
    MEAS[Measure the robot<br/>xlerobot_bench, servo sysid] --> SIM[Simulate with those numbers<br/>xlerobot_rl, MuJoCo]
    SIM --> TRAIN[Train<br/>PPO on the GPU env]
    TRAIN --> EXPORT[Export<br/>policy.onnx + policy.toml]
    EXPORT --> RT[Deploy<br/>policy_runner in xlerobot_runtime]
    RT --> GATE[Gate<br/>sim_gate on MCAP logs, sim and robot]
    GATE -- fail: fix the sim --> SIM
```

The reusable part is this loop, not the ping-pong demo. Each stage has a sim step and a hardware gate
([09 Release rules](09-release-rules.md)).

## Who does what

| Step | Where | Repo |
|---|---|---|
| Servo measurements: step responses, backlash, delay, heat | Orin, then laptop analysis | `xlerobot_rust` (bench), `xlerobot_rl` (sysid) |
| Actuator model and domain randomisation ranges | laptop | `xlerobot_rl/actuator` |
| Scene assets (SO-101 MJCF, paddle, ball, the whole-robot scene with the head camera) | laptop | `xlerobot_rl/robot` |
| Task environment and reward | laptop | `xlerobot_rl/tasks`, `xlerobot_playground/tasks` |
| Training | laptop CPU (GPU frameworks if the sample count demands) | `xlerobot_rl` with the `train` extra |
| Export to ONNX plus contract | laptop | `xlerobot_rl.export.write_contract` |
| Run in the loop | Orin | `policy_runner` inside `xlerobot_runtime` |
| Compare sim and robot | laptop | `sim_gate` on two MCAP files |

## The contract

The export writes `policy.toml` next to `policy.onnx`. The Rust `PolicyContract` and the Python one have the same
fields; the runtime refuses a model whose contract does not match what it can provide.

| Field | Meaning |
|---|---|
| `schema` | contract version |
| `name` | policy name |
| `rate_hz` | the rate it was trained at (30) |
| `action_history` | how many past actions are in the observation (2 for the balancer) |
| `trained_delay_frames` | the delay range it was trained with (0 to 4 frames) |
| `inputs[]` | `source`, `size`, `scale`, `offset`, `units` per observation block |
| `outputs[]` | action names |

A policy whose `rate_hz` differs from the loop or whose inputs name a source the runtime cannot supply does not load.

## The simulator as a backend

`sim_backend` implements the `Robot` trait over a Unix socket to a Python MuJoCo process from `xlerobot_rl`. The
process serves joint states, rendered frames and the sim clock; the runtime is unchanged. This is how every stage
passes in sim before touching hardware.

## The gate

`sim_gate` takes a TOML `GateSpec` (name, stage, checks with a metric and min or max) and two MCAP logs, one from the
sim backend and one from the robot, and writes a report. A stage is done when the report passes on hardware. The
first gate (Stage 1) is: both arms balance at least 4 minutes at 30 Hz with no missed ticks.

## Pins and environments

| | Value | Why |
|---|---|---|
| Python | 3.12 only | BAM pins below 3.13 |
| mujoco | 3.17.0 | the validated physics; the 4.x move is the Stage 1 spike |
| GPU frameworks (Playground, mjlab) | not in the lock | they need MuJoCo 4.x; documented pins instead |
| playground depends on rl | git source, locked to a commit | until the first PyPI release |

On the laptop run pytest with `env -u PYTHONPATH` because ROS Jazzy leaks plugins through that variable.
