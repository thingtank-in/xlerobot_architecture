# 08 The board

After reading this you can set up the Jetson Orin Nano from zero for this stack and know what lives in the private
`orin` folder.

Status: 2026-12-04, after the reflash to JetPack 7.2.2.

## Facts

| | |
|---|---|
| Board | Jetson Orin Nano developer kit, NVMe root |
| OS | JetPack 7.2.2, L4T R39.2.2, Ubuntu 24.04.5, kernel 6.8 tegra, Python 3.12.3 |
| Power mode | `MAXN_SUPER` |
| User | `orin`, passwordless sudo, member of `dialout` |
| Installed for this stack | build-essential, v4l-utils, rustup stable, uv |
| Not installed | conda, LeRobot, ROS, Docker, any Python robot package |

The board carries `~/thingtank-in/xlerobot_rust` (release build) and `~/thingtank-in/orin`. Training never runs here.

## Bench on this board

| Measurement | JetPack 6 | JetPack 7.2.2 |
|---|---|---|
| 200 sync reads of 6 motors | 0.23 s | 0.23 s |
| Per read | 1.16 ms | 1.16 ms |
| Rate | about 860 Hz | about 860 Hz |
| Failures | 0 | 0 |
| 8 motors (arm + head) per read | | 1.47 ms |
| 9 motors (arm + wheels) per read | | 1.65 ms |

The reflash changed no bus numbers. It did renumber the camera USB paths ([05 Cameras](05-cameras.md)).

## From zero

1. Flash JetPack 7.2.2 with the SDK Manager ISO installer. JetPack 7.2 and later need UEFI firmware 36.0 or newer on
   the board, which a JetPack 6 board already has.
2. Create the user, add it to `dialout`, copy the laptop's ssh key.
3. `apt install build-essential v4l-utils`, install rustup stable and uv.
4. Clone `xlerobot_rust` under `~/thingtank-in`, `cargo build --release`.
5. Restore the LeRobot calibration JSONs to `~/.cache/huggingface/lerobot/calibration/robots/`. The homing offsets
   also live in motor EEPROM, so the arms still read correctly without the file; the file is needed for the ranges.
6. Run `xlerobot_bench` on both ports and `orin/scripts/cameras.sh`; compare with the tables above.
7. Run `xlerobot_calibrate check` (today `orin/xlerobot_calib check`). Every row should match.

## The private `orin` repo

Board-only things: the calibration tool until it moves to `xlerobot_calibrate`, the camera grab script, later the
systemd units for the runtime and teleops, and notes with the board's addresses. Nothing in it is meant for a second
robot. It reaches `xlerobot_rust` crates by relative path, so both checkouts sit under `~/thingtank-in` on the board
and on the laptop ([Decision 0005](decisions/0005-board-only-code-in-orin.md)).

Syncing is `rsync` from the laptop; the board has no GitHub credentials.

## Backups

Before the reflash the whole home directory, the calibration cache and a manifest of packages, udev rules, network
profiles and device paths were copied to the laptop. Keep that habit: the NVMe is wiped by a flash.

## Known behaviour

- The Wi-Fi link is slow (6 to 13 MB/s) and drops during long transfers. Use Ethernet for anything large.
- Only one process can hold a serial port. Stop the runtime before the bench or the calibrator.
- A joint held far forward heats the shoulder; the runtime stops at 65 C and releases torque between runs.
