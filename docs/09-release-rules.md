# 09 Release rules

After reading this you can decide whether a crate is generic, how it is versioned, and when it goes to crates.io or
PyPI.

Status: 2026-12-04. Nothing is released yet; names were checked free on crates.io and PyPI on 2026-12-02.

## Generic or not

| Rule | Test |
|---|---|
| No robot or sport words | the tracker says object, plane, crossing; never ball, paddle |
| Builds alone | `cargo build -p <crate>` with no `xlerobot_*` dependency |
| Standard formats at the edges | MCAP for logs, URDF for the robot, ONNX for policies, TOML for config |
| Python bindings | planned for each generic crate, so LeRobot users need no Rust |

| Crate or package | Generic | Released at |
|---|---|---|
| `policy_runner`, `sim_gate` | yes | Stage 1 hardware gate |
| `ballistic_tracker` | yes | Stage 2 hardware gate |
| `xlerobot_bus`, `xlerobot_camera`, `xlerobot_bench` | mostly (STS3215, V4L2) | Stage 1 |
| `servo_sysid` (Python, in xlerobot_rl) | yes | Stage 0 or 1 |
| `xlerobot_robot`, `xlerobot_ipc`, `xlerobot_kinematics`, `coordinator`, `sim_backend`, `xlerobot_runtime` | no | with the demo |

## Dependencies between repos

| Today | At first release |
|---|---|
| `xlerobot_calibrate`, `xlerobot_teleops` depend on `xlerobot_rust` crates by git URL and commit | by crates.io version |
| `xlerobot_playground` depends on `xlerobot_rl` by git source, locked | by PyPI version |

A downstream repo pins a commit, never a branch, so a rebuild a month later gives the same result.

## Versioning

- One version for the whole `xlerobot_rust` workspace (`[workspace.package] version`), bumped together.
- Semantic versioning. Before 1.0 a minor bump may break; a patch bump never does.
- Each release tag ships with data: the MCAP logs of the gate runs and the servo measurements, so the sim-to-real
  claims can be checked.

## CI

| Repo kind | Jobs |
|---|---|
| Rust | `cargo fmt --check`, `cargo clippy --workspace --all-targets` with warnings denied, `cargo test --workspace`, `cargo check` for `aarch64-unknown-linux-gnu` |
| Python | `uv sync --locked`, `ruff check`, `pytest` on CPU |
| Docs | link check |

`serialport` is built without its default features so CI needs no libudev.

## Release order

| Release | Gate |
|---|---|
| `servo_sysid` with STS3215 measurements, `xlerobot_bench` with results | Stage 0 |
| `policy_runner`, `sim_gate`, `xlerobot_bus` | Stage 1 hardware |
| `ballistic_tracker`, the URDF package | Stage 2 hardware |
| bounce, juggle and pass environments, policies and logs | Stages 3 to 5 |
