# 04 The servo bus and calibration

After reading this you can read and write any STS3215 register the runtime uses, explain why the robot kept its
calibration through an OS reflash, run the manual calibration, and follow the auto calibration step by step.

Status, 2026-12-04:

| Piece | Today | Planned |
|---|---|---|
| Bus transport (`xlerobot_bus::servo`) | open, ping, sync read, sync write, register read/write, torque, load, velocity, lock, register snapshot/restore | unchanged |
| Bus owner thread (`xlerobot_bus::owner`) | one per port, ~200 Hz read, intents as slots, wheels in velocity mode with a 500 ms watchdog, Safety per tick | unchanged |
| Calibration mapping (`xlerobot_bus::calib`) | parse the LeRobot JSON, raw to degrees / percent and back | unchanged |
| Safety limits (`xlerobot_bus::safety`) | applied every tick by the owner thread | unchanged |
| Manual calibration | `xlerobot_calibrate check`, `show`, `manual` (public repo, built on the board) | `orin/xlerobot_calib` deleted after the first real run |
| Auto calibration | `xlerobot_calibrate auto`, a port of LeRobot PR 4826 driven by a plan from the MuJoCo twin | first run on the real arms, after a `--dry-run` |

The code this page describes:
[`xlerobot_rust/xlerobot_bus`](https://github.com/thingtank-in/xlerobot_rust/tree/main/xlerobot_bus)
(`servo.rs`, `calib.rs`, `safety.rs`). The runtime that owns the buses is in [03-runtime.md](03-runtime.md).

## 1. The two buses

XLeRobot has 17 Feetech STS3215 servos on two serial ports at 1 Mbaud. Ids repeat across the ports, so a port is
identified by a marker id that exists on one bus only, never by its `ttyACM` number.

| | Left bus | Right bus |
|---|---|---|
| Device | `/dev/ttyACM0` | `/dev/ttyACM1` |
| Arm | ids 1 to 6 | ids 1 to 6 |
| Shares the bus | head motors 7 and 8 | base wheels 7, 8 and 9 |
| Marker id | 7 | 9 |
| Calibration prefixes | `left_arm_`, `head_` | `right_arm_`, `base_` |

Arm id order, both arms: 1 `shoulder_pan`, 2 `shoulder_lift`, 3 `elbow_flex`, 4 `wrist_flex`, 5 `wrist_roll`,
6 `gripper`.

One thread owns each port. Whoever owns the left bus drives the head; whoever owns the right bus keeps the wheels
stopped. The runtime, the teleop daemon, the bench and the calibration tool therefore never run at the same time:
one process holds both ports.

Measured bus timing on the Jetson Orin Nano (JetPack 6 in 2026-11, same numbers on JetPack 7.2.2 on 2026-12-04):

| Read | Motors | Per read | Rate | Failures |
|---|---|---|---|---|
| sync read, position + speed + load | 6 | 1.16 ms | 860 Hz | 0 of 200 |
| sync read, same | 8 (arm + head) | 1.47 ms | 681 Hz | 0 of 50 |
| sync read, same | 9 (arm + wheels) | 1.65 ms | 605 Hz | 0 of 50 |

A sync write needs no reply. The runtime loop is 30 Hz, so one read and one write per tick use under 10 % of a bus.

## 2. The registers we use

The STS3215 control table, as rustypot and LeRobot name it. Addresses are decimal. `EEPROM` registers keep their
value across power cycles and can only be written while `Lock` is 0; `RAM` registers reset at power-on.

| Register | Address (bytes) | Area | Sign bit | Who writes it |
|---|---|---|---|---|
| `Min_Position_Limit` | 9 (2) | EEPROM | | calibration |
| `Max_Position_Limit` | 11 (2) | EEPROM | | calibration |
| `Max_Torque_Limit` | 16 (2) | EEPROM | | nobody, read to cap `Torque_Limit` |
| `P_Coefficient` | 21 (1) | EEPROM | | runtime setup (64 for the paddle tasks), auto calibration optionally |
| `Homing_Offset` | 31 (2) | EEPROM | 11 | calibration |
| `Operating_Mode` | 33 (1) | EEPROM | | calibration (0 position, 1 velocity) |
| `Torque_Enable` | 40 (1) | RAM | | runtime, calibration |
| `Acceleration` | 41 (1) | RAM | | auto calibration (50) |
| `Goal_Position` | 42 (2) | RAM | 15 | runtime every tick, calibration |
| `Goal_Velocity` | 46 (2) | RAM | 15 | auto calibration (0) |
| `Torque_Limit` | 48 (2) | RAM | | auto calibration (500) |
| `Lock` | 55 (1) | RAM | | calibration |
| `Present_Position` | 56 (2) | RAM | 15 | read |
| `Present_Speed` | 58 (2) | RAM | 15 | read |
| `Present_Load` | 60 (2) | RAM | 10 | read |
| `Present_Voltage` | 62 (1) | RAM | | read |
| `Present_Temperature` | 63 (1) | RAM | | read |
| `Status` | 65 (1) | RAM | | read, bit `0x20` is overload |
| `Moving` | 66 (1) | RAM | | read |

Constants already in `servo.rs` (2026-12-04): `ADDR_HOMING_OFFSET`, `ADDR_OPERATING_MODE`, `ADDR_TORQUE_ENABLE`,
`ADDR_GOAL_POSITION`, `ADDR_TORQUE_LIMIT`, `ADDR_PRESENT_POSITION`, `ADDR_PRESENT_VOLTAGE`,
`ADDR_PRESENT_TEMPERATURE`, `ADDR_STATUS`. The rest of the table is added to the same file when
`xlerobot_calibrate` needs it (section 7).

### Sign-magnitude values

Signed registers are not two's complement. The magnitude sits in the low bits and the sign in one named bit.
`sm_encode(value, bit)` and `sm_decode(raw, bit)` in `servo.rs` do the conversion, with unit tests.

| Register | Sign bit | Range |
|---|---|---|
| `Homing_Offset` | 11 | -2047 to 2047 |
| `Goal_Position`, `Present_Position`, `Present_Speed`, `Goal_Velocity` | 15 | -32767 to 32767 |
| `Present_Load` | 10 | -1023 to 1023, in 0.1 % of maximum output |

### One sync read per tick

`Bus::read_state(ids)` reads 6 bytes from address 56 for every id in one transaction: position (2), speed (2),
load (2). `RawState::from_bytes` decodes them. Position is reduced to 0 to 4095 for the runtime; the calibration
tools read the register on its own and keep the sign, because a joint pushed past 0 reports a negative number and
LeRobot records it that way.

### The EEPROM lock rule

Turning torque on closes the EEPROM lock. The runtime never writes an EEPROM register, so a power cycle brings every
motor back in its saved position mode with its saved offset. Only the calibration tools write EEPROM, and they do it
explicitly: `Lock` 0, write, `Lock` 1. The auto procedure runs with `Lock` 1 so that its many intermediate writes
stay in RAM and a crash leaves the saved calibration untouched.

## 3. The LeRobot calibration file

One JSON file holds the whole robot, one entry per motor, keyed by device prefix plus joint name. The file the
runtime reads is `~/.cache/huggingface/lerobot/calibration/robots/xlerobot/xlerobot_3wheel.json` on the robot
computer; the path is set in `config/xlerobot.toml`.

```json
{
  "left_arm_shoulder_pan": {"id": 1, "drive_mode": 0, "homing_offset": 1608, "range_min": 752, "range_max": 3470},
  "head_motor_1":          {"id": 7, "drive_mode": 0, "homing_offset": -1880, "range_min": 794, "range_max": 3449},
  "right_arm_gripper":     {"id": 6, "drive_mode": 0, "homing_offset": 1273, "range_min": 2047, "range_max": 3506},
  "base_left_wheel":       {"id": 7, "drive_mode": 0, "homing_offset": 0, "range_min": 0, "range_max": 4095}
}
```

| Field | Meaning |
|---|---|
| `id` | motor id on its bus |
| `drive_mode` | always 0 on XLeRobot (no inverted joints) |
| `homing_offset` | written into the motor's `Homing_Offset` register |
| `range_min`, `range_max` | the usable range in steps, in the offset frame |

The motor applies the offset itself: `Present_Position = Actual_Position - Homing_Offset`. So what the bus reads is
already in the calibrated frame, and the Rust side only maps raw steps to degrees. Because the offset lives in motor
EEPROM, it survives anything that happens to the computer. On 2026-12-04, after the Orin was reflashed from
JetPack 6 to 7.2.2, `xlerobot_calib check` read every motor's EEPROM offset and found all 17 equal to the file,
with every joint inside its range. No recalibration was needed.

`xlerobot_bus::calib::parse_lerobot_calibration(json, prefix)` selects one device by prefix and strips it, so the
runtime sees `shoulder_pan` under either arm. An empty prefix keeps everything.

### Normalisations

The same formulas LeRobot uses, so poses recorded in Python stay valid. `mid = (range_min + range_max) / 2`.

| Name | Used for | Formula | Rust |
|---|---|---|---|
| `DEGREES` | arm joints, head | `(raw - mid) * 360 / 4095` | `Calib::raw_to_deg`, `deg_to_raw`, `raw_to_rad` |
| `RANGE_0_100` | gripper | `(raw - range_min) * 100 / (range_max - range_min)` | `Calib::raw_to_pct`, `pct_to_raw` |
| `RANGE_M100_100` | the old teleop stack's joints | `(raw - range_min) * 200 / (range_max - range_min) - 100` | not needed by the runtime; the teleop daemon converts from degrees |

The `Robot` trait boundary uses radians in this frame ([03-runtime.md](03-runtime.md)).

Calibration values on this robot, read on 2026-12-04 (arms only; head and wheels in the file):

| Joint | Left offset | Left range | Right offset | Right range |
|---|---|---|---|---|
| shoulder_pan | 1608 | 752 to 3470 | 2009 | 716 to 3431 |
| shoulder_lift | -1527 | 818 to 3070 | -1093 | 819 to 3179 |
| elbow_flex | 950 | 981 to 3193 | 1469 | 930 to 3139 |
| wrist_flex | -1834 | 709 to 3100 | 1710 | 833 to 3163 |
| wrist_roll | 1163 | 88 to 3926 | 1784 | 243 to 4017 |
| gripper | 1940 | 2040 to 3509 | 1273 | 2047 to 3506 |

## 4. Manual calibration

This is LeRobot's `lerobot-calibrate` procedure for an SO-101 follower, re-implemented in Rust so the robot
computer needs no Python. It is `xlerobot_calibrate manual`.

1. Torque off on the six arm motors, `Lock` 0, `Homing_Offset` 0, position limits 0 and 4095.
2. The operator moves the arm to the middle pose: upper arm vertical, forearm horizontal, wrist straight, gripper
   half open. Press Enter.
3. For each motor, `homing_offset = Present_Position - 2047`, written to the motor and read back. The motor now
   reports 2047 in this pose.
4. The operator moves every joint except `wrist_roll` through its full range while the tool records the minimum and
   maximum, printing a live table. Press Enter to stop. A joint that did not move aborts the run.
5. `wrist_roll` gets 0 to 4095 (LeRobot treats it as a full turn).
6. `Lock` 1. The existing JSON is copied to a timestamped backup, then only the chosen prefix's entries are replaced
   and the file is written back. `--dry-run` prints the JSON instead.

Two lessons from the Python days (2026-11) are built in: calibrate in the middle pose, not folded at rest, or
`shoulder_lift` and `elbow_flex` get the whole encoder circle and the usable range ends at the rest pose; and keep
`wrist_roll` as a full turn, because the recorded range would otherwise depend on where the operator stopped.

## 5. Auto calibration

Auto calibration finds each joint's end stops by driving into them gently, with no operator at the arm. The
procedure is LeRobot pull request 4826 ("lerobot-calibrate --auto for the SO-101 leader and follower", open as of
2026-12-04, firmware 3.10), ported to Rust. The author's runs on an SO-101 follower took 121 s per arm and repeated
every register within 5 steps (0.4 degrees) across four runs.

### Why 4826 and not 3282

Pull request 3282 was the first attempt. It swept each joint in velocity mode at `Goal_Velocity` 1000 and 80 %
torque, and took a timeout as a limit. It was closed unmerged on 2026-10-21: on firmware 3.10 a motor in velocity
mode reports `Present_Position` without the homing offset, a servo can stay in velocity mode while
`Operating_Mode` reads 0, and an aborted run left `Homing_Offset` 0 and open limits in EEPROM. An XLeRobot owner
reported the left arm stalling until the velocity was cut to 100. Pull request 4826 reworked the approach around
those findings; see [decision 0008](decisions/0008-auto-calibration-from-pr4826.md).

### Principle

Everything runs in position mode. The tool steps `Goal_Position` itself every poll, so the goal is never more than a
fixed lead ahead of where the joint is. The push against a stop is what the P loop makes of that lead, capped by
`Torque_Limit`. A joint is at a stop when the goal is well ahead of it and it has not moved for a short window.

| Parameter | Default | Meaning |
|---|---|---|
| `velocity` | 200 steps/s (17.6 deg/s) | how fast the goal advances |
| `torque_limit` | 500 (50 %), capped by `Max_Torque_Limit` | push limit during the run |
| `acceleration` | 50 | servo acceleration register |
| `stall_lag_deg` | 4.0 (46 steps) | goal must be at least this far ahead before a stall can count |
| lead | 3 x `stall_lag_deg` = 12 deg (137 steps) | the goal never leads by more |
| `stall_progress_deg` | 0.5 (6 steps) | motion smaller than this is "not moving" |
| `stall_window_s` | 0.3 | how long "not moving" must last |
| `poll_interval_s` | 0.05 | loop period |
| `move_tolerance_deg` | 5.0 | a move that ends within this has "reached" |
| `min_progress` | 0.5 | a move that covered this fraction with low load has "sagged", which is accepted |
| `blocked_load` | 0.9 x `Torque_Limit` | above this load a short move is "blocked" |
| `end_margin_deg` | 3.0 | targets stay this far from a measured end |
| `contact_check` | abort | what to do when a held joint's load changes at a stop |
| `contact_load_delta` | 150 (15 %) | that load change |
| `start_delay_s` | 0.5 | wait after torque on before checking nothing moved |
| `check_ranges` | true | abort on implausible spans |
| sweep timeout | `4096 / velocity x 1.25 + 2` = 27.6 s | per drive; abort, never "accept the timeout as a limit" |
| move timeout | `distance / velocity x 1.5 + 2` s | per move |

### Prepare

With torque off, per motor: `Operating_Mode` 1 then 0 (clears the firmware 3.10 stuck-in-velocity state), `Lock` 1,
`Homing_Offset` 0, limits 0 and 4095. Read the raw start pose. Then per motor: `Homing_Offset` so that the start
pose reads 2047 (so moves near the start never cross the wrap), `Acceleration`, `Torque_Limit`, `Goal_Velocity` 0.
Check every `Present_Position` is within 2 steps of 2047. Write `Goal_Position` = present position one motor at a
time and read each back. Torque on, wait 0.5 s, abort if any joint moved more than 5 degrees. Before all of this
the tool saves `Operating_Mode`, `Torque_Limit`, `Acceleration`, `Goal_Velocity`, `P_Coefficient`,
`Homing_Offset`, `Min_Position_Limit`, `Max_Position_Limit` and `Max_Torque_Limit` for the restore step.

### The plan for an SO-101 follower

The arm starts folded in its rest pose. Unfold directions are plan data, not detected.

| Step | Action |
|---|---|
| 1 | unfold `wrist_flex` 80 deg (sign -1), `shoulder_lift` 15 deg (sign +1), `elbow_flex` 30 deg (sign -1); a blocked unfold aborts with "is the arm in the start pose?" |
| 2 | move `shoulder_lift` and `elbow_flex` back to start |
| 3 | sweep `shoulder_lift` and `elbow_flex` together, fold end first, then unfold end |
| 4 | move both to the fold end plus margin; move `elbow_flex` 80 deg from the fold end for clearance |
| 5 | sweep `wrist_roll`, `gripper` and `wrist_flex` together, positive direction first |
| 6 | move `wrist_roll` and `gripper` to start, `wrist_flex` to unfolded; move `shoulder_lift` and `elbow_flex` to start |
| 7 | sweep `shoulder_pan` alone, positive first |
| 8 | move `shoulder_pan` and `wrist_flex` to start |

Plausibility spans for the follower, degrees (abort outside unless `check_ranges` is off):

| Joint | Min | Max | Note |
|---|---|---|---|
| shoulder_pan | 185 | 205 | |
| shoulder_lift | 200 | 225 | |
| elbow_flex | 187 | 208 | |
| wrist_flex | 195 | 218 | |
| wrist_roll | 325 | 360 | full turn allowed |
| gripper | 128 | 152 | |

No joint is excluded. `wrist_roll` is swept like the others; if it travels 4096 steps without a stop it is a
full-turn joint, gets range 0 to 4095 with the offset centred on the start pose, and is turned a full turn back so
the cables unwind. Any other joint that turns a full turn aborts.

### One sweep

```mermaid
sequenceDiagram
    participant T as xlerobot_calibrate
    participant M as motors being swept
    participant H as held motors
    T->>M: Goal_Position = present + lead, every 50 ms
    loop until every swept motor stops
        T->>M: sync read Present_Position
        T->>H: sync read Present_Load (contact history)
        Note over T: lag > 4 deg and < 0.5 deg motion for 0.3 s = stall
        Note over T: near 0 or 4095: hold, rewrite Homing_Offset, continue
    end
    T->>M: hold (Goal_Position = Present_Position), clear overload
    Note over T: held load changed >= 15 %? contact: abort / warn
    T->>M: drive the other way, abort if it stops before min span
    Note over T: conclude: low end, span, homing_offset, reframe
```

Travel is tracked unwrapped with `wrap(raw - last)`, the shortest signed distance on the circle, so a range that
crosses 4095 to 0 is measured correctly. When a joint's reported position comes within `lead + 10 deg` of 0 or
4095, the tool holds it, writes a new `Homing_Offset` that moves it to the far side of the frame, rewrites the goal,
and continues; the raw position never changes, only the frame.

The second drive knows how far the joint must travel at least (the plan's minimum span). A joint that stops short of
that is blocked by something, and the run aborts with the arm held.

### Move verdicts

| Verdict | Condition | Result |
|---|---|---|
| reached | within 5 deg of the goal | continue |
| sagged | at least half way, load under 90 % of `Torque_Limit` | continue (gravity sag on a light arm) |
| blocked | anything else, or stopped short by stall or timeout | abort |

### What the sweep writes

For a joint with raw end stops `low` and `high = low + span`:

| Value | Formula |
|---|---|
| `homing_offset` | `clamp(wrap((low + span / 2) - 2047), -2047, 2047)` so the physical middle reads 2047 |
| `range_min` | `(low - homing_offset) mod 4096` |
| `range_max` | `min(range_min + span, 4095)` |
| full-turn joint | offset centred on the start pose, `range_min` 0, `range_max` 4095 |

Sanity checks before accepting a joint: the tracked travel matches the two ends within 10 steps; the start pose
lies inside the range (within 2 degrees); the start pose was nearer the fold end than the unfold end. The final
offset is written at once (`reframe`) so later moves use the final frame.

### Restore and abort

`_finish` always runs, including on Ctrl-C: hold every motor at its present position, torque off, then restore
`Operating_Mode`, `Torque_Limit`, `Acceleration`, `Goal_Velocity` and `P_Coefficient`. On failure, or if any
restore failed, it also restores `Homing_Offset`, `Min_Position_Limit` and `Max_Position_Limit`. Only a successful
run then unlocks EEPROM, writes the three calibration registers and saves the JSON. Because `Lock` was 1
throughout, a power cycle after a crash brings back the previous settings on its own.

Conditions that abort with nothing written: sweep or move timeout; blocked unfold or move; a joint stopping short of
its minimum span; a full turn on a joint that is not `wrist_roll`; an implausible span; a contact detected on a held
joint; a joint moving when torque came on; a `Goal_Position` write that did not take; `Homing_Offset` not centring
the start pose; a reframe mismatch over 2 degrees; travel and ends disagreeing by over 10 steps; a start pose
outside the measured range or nearer the unfold end.

### On XLeRobot

Each arm is calibrated on its own bus, one prefix at a time, with the other devices on that bus (head or wheels)
left untouched. The start pose is the same folded rest pose LeRobot's plan assumes. The head motors keep the manual
procedure; the wheels need none. The plausibility spans are from one SO-101 follower each and may need widening
after the first XLeRobot runs; that is what `--no-check-ranges` and the printed spans are for.

## 6. Safety limits in the runtime

`xlerobot_bus::Safety` is the configuration the bus thread will apply to every goal from any policy (Stage 1).
Defaults, from what the Python runtime learned in 2026-11:

| Limit | Default | Why |
|---|---|---|
| `max_temp_c` | 65 | the left shoulder tripped its cut-out at 71 C holding a pose |
| `max_step_deg` | 15 | a bigger jump is a bad policy output or a wrong frame |
| `home_tolerance_deg` | 5 | a joint that cannot reach home is blocked or has no torque |
| `limit_margin_deg` | 6 | goals stay inside the calibrated range |
| `min_voltage_v` | 10.5 | hold and report below this |
| `max_comm_errors` | 5 | consecutive bus errors before the arm is held |

## 7. `xlerobot_calibrate`

A public Rust binary crate that depends on `xlerobot_bus` from
[xlerobot_rust](https://github.com/thingtank-in/xlerobot_rust) (git dependency now, crates.io later). It links the
bus directly and runs with the runtime stopped, because calibration rewrites the registers the runtime relies on.

| Command | What it does |
|---|---|
| `check` | reads every motor's EEPROM offset, present position and temperature on both buses and compares with the JSON; read-only |
| `manual --port --prefix` | the procedure in section 4 |
| `auto --port --prefix [options]` | the procedure in section 5, with the parameter table as flags, `--dry-run` to print the JSON instead of writing it |
| `show` | the JSON as a table |

Additions to `xlerobot_bus::servo` it needed, all small and unit-tested, landed in the producer (commit `105c16c`):
the register constants missing from the table in section 2 (`Min/Max_Position_Limit`, `Max_Torque_Limit`,
`P_Coefficient`, `Acceleration`, `Goal_Velocity`, `Lock`, `Present_Load`, `Moving`, `STATUS_OVERLOAD`), signed
position reads without the wrap, a sync read of `Present_Load`, a single `Goal_Position` write with read-back,
`set_lock`, and a register snapshot and restore pair for the `_finish` step. The `auto` plans come from a MuJoCo twin
(`twin/check_plan.py`, MakerMods XLeRobot model) that sweeps each joint in simulation, stops at the first new contact
and writes `plans/xlerobot_<arm>.toml` with per-joint caps; CI re-runs the twin and fails if a committed plan differs.
