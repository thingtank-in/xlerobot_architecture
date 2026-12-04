# 05 Cameras

After reading this you can open the three cameras by USB path at 30 fps and know who consumes the frames.

Status: facts measured 2026-11 on JetPack 6 and re-checked 2026-12-04 on JetPack 7.2.2. Rust capture exists and runs
in the runtime; `capture_bench` measured all three cameras at 29.5 fps together.

## The hardware

Three Innomaker U20CAM USB cameras on one USB 2.0 hub: one head camera between the arms, one on each wrist.

| Fact | Value |
|---|---|
| Resolution and format | 640x480 MJPG on the wrists, 640x360 on the head. Three 640x480 streams exceed the USB 2.0 bus: the third camera fails with ENOSPC ("Not enough bandwidth for altsetting 5"). There is no 320x240 mode. |
| Frame rate | 30 fps. Buffer count 1 halves it to 15 fps; buffer 2 gives 29.6 fps on both wrists at once. |
| Exposure | auto, with `exposure_dynamic_framerate=0` so the rate does not drop in low light. |
| Serial number | identical on all three. |

## Selection by USB path

Because the serial numbers match, a camera is opened through `/dev/v4l/by-path`, never `/dev/videoN`. The path
encodes the hub port, and the port numbering depends on the kernel:

| Camera | JetPack 6 (kernel 5.15) | JetPack 7.2.2 (kernel 6.8) |
|---|---|---|
| head | `usb-0:2.1` | `usb-0:2.1` |
| left wrist | `usb-0:2.4` | `usb-0:2.3` |
| right wrist | `usb-0:2.2` | `usb-0:1.1` |

Full form: `/dev/v4l/by-path/platform-3610000.usb-usb-0:2.3:1.0-video-index0`. `index1` is the metadata node, not
video. The `usbv2-` aliases are the same devices.

After any OS, kernel or hub change, re-check the mapping: cover one lens, grab a frame from each camera, and the
dark frame names the covered one. The 2026-12-04 check gave mean brightness 7 for the covered left wrist against
132 for the others.

## Where the paths are written

| Place | Role |
|---|---|
| `xlerobot_rust/config/xlerobot.toml` | the runtime's source of truth (`[cameras.head]`, `[cameras.left]`, `[cameras.right]`: device, width, height, fps) |
| `xlerobot_rust/docs/robot/xlerobot.md` | the dated record |
| `xlerobot_rl/src/xlerobot_rl/robot/xlerobot_constants.py` | mirrored for Python tools |
| `orin/scripts/cameras.sh` | the board's quick frame grab |

## Capture in Rust (`xlerobot_camera`)

One thread per camera using the `v4l` crate: memory-mapped streaming, two buffers, MJPG, 640x480 (head 640x360), 30 fps. Each frame
is stamped with a monotonic time on arrival and placed in a last-value cache with its sequence number. The JPEG
bytes are kept as the camera produced them, so a consumer that only forwards (teleops) never decodes, and a consumer
that needs pixels (perception) decodes once with turbojpeg.

| Consumer | How it gets frames | Cost |
|---|---|---|
| `ball_perception` in the runtime | reads the cache in-process, decodes | one decode per frame per arm |
| `xlerobot_teleops` | `camera.subscribe` on the socket, binary stream | memcpy, about 70 KB per frame |
| MCAP log | writes the JPEG bytes with the stamp | disk only |

Three cameras at 30 fps and 70 KB a frame is about 6 MB/s. That fits the Unix socket and Ethernet easily and Wi-Fi
with little margin ([06 Teleops](06-teleops.md)).

## Timestamps and the head

Perception needs the head angles at the moment a frame was taken. The joint cache keeps a short history, and the
frame's arrival stamp selects the matching sample. The camera's own latency (exposure to arrival) is a Stage 0
measurement still to do.

## Checks

```bash
# on the Orin: one frame from each camera at the JetPack 7.2.2 paths
~/thingtank-in/orin/scripts/cameras.sh /tmp/cams
```

Stage 0 gate: all three cameras captured from Rust at 30 fps together on the Orin, with stamps, for one minute.
