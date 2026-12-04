# 0009 Video as MJPEG over WebSocket first, WebRTC later

Status: accepted
Date: 2026-12-04

## Context

The three Innomaker cameras produce MJPG at 640x480, 30 fps. The old stack decoded each frame with OpenCV, re-encoded it,
base64-encoded it into JSON over ZeroMQ, and base64-encoded it again over Socket.IO, at 5 fps, while labelling it 640x480
and capturing 320x240. microduck streams over WebRTC through GStreamer's `webrtcsink`, with a signalling server and TURN,
because its robots are driven away from their LAN.

Teleop for XLeRobot happens on the LAN, from a laptop, often on a cable. JetPack 7.2.2 has no built GStreamer WebRTC path
yet, and the Orin's Wi-Fi link has measured at 6 to 13 MB/s with drops.

## Decision

- `xlerobot_runtime` sends camera frames on its Unix socket as the bytes the camera produced: 4-byte length, JSON header,
  JPEG. No decode, no re-encode.
- `xlerobot_teleops` forwards them to each browser tab as binary WebSocket frames, per camera, at the fps that tab asked
  for. The page decodes with `createImageBitmap` onto a canvas.
- Defaults: head camera 30 fps, wrist cameras 10 fps. The operator raises them on Ethernet.
- WebRTC is added when remote access or wireless three-camera teleop is actually needed. It replaces only the hop between
  `xlerobot_teleops` and the browser; the runtime socket API does not change.

## Consequences

| | Now | With WebRTC later |
|---|---|---|
| Orin CPU for video | none | an encoder per stream |
| Bandwidth, 3 cameras at 30 fps | about 6 MB/s | about 1 to 3 Mbit/s |
| Dependencies | axum only | GStreamer, signalling, TURN |
| Off-LAN use | no | yes |

- Three cameras at 30 fps over Wi-Fi may stutter; the defaults above keep it under the link's measured rate.
- Gamepad and microphone browser APIs need a secure context in either design, so TLS on the Orin is a separate task.
- Details: [../06-teleops.md](../06-teleops.md), section 8.
