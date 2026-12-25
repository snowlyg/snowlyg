**English** · [简体中文](./README.zh-CN.md)

# Rodin Luo

**Go Backend & RTC / WebRTC Engineer · Signaling Gateways · Edge Audio & Real-time Voice AI**

`10+ yrs software engineering` · `6+ yrs Go backends` · `~3 yrs RTC / WebRTC` · `30+ large hospitals` · `1,500+ terminals / server`

I am a hands-on development lead and core Go backend engineer focused on production RTC / WebRTC gateways, institutional device integration, and real-time audio reliability.

I independently designed and delivered a core Go audio/video gateway (~70k lines of Go, 1,400+ commits) for hospital video calling—covering explicit session state, SDP / ICE, coturn relay paths, weak-network recovery, media failure handling, and cross-platform integration across Android, Linux, Windows, and OpenHarmony. Within a 15+ member team, I led core backend delivery, cross-platform integration, and production issue resolution for systems deployed across 30+ large hospitals, where a typical single server supports 1,500+ terminals. After replacing the legacy gateway, hospital-reported issues dropped from frequent to just 2–3 in one to two years, all traced to hardware or on-site network/installation practices.

Recently, I have been extending this RTC and audio-troubleshooting foundation into **Edge Audio & Real-time Voice AI**—integrating `FunASR / SenseVoice` streaming live captions, offline `Matcha-TTS` synthesis, and `sherpa-onnx` on-device speech inference.

[Website](https://www.lodan.me/) · [Engineering Notes](https://www.lodan.me/posts/) · [Email](mailto:brendenaudrina6287@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rodin-luo-3704a21a4/) · [X](https://x.com/rodin990)

## What I Work On

| Area | Focus |
| --- | --- |
| **RTC Control Plane** | Signaling, offer / answer, SDP / ICE, STUN / TURN (`coturn`, `pion/turn`), explicit session state, idempotent timeout & hangup convergence, and abnormal cleanup |
| **Production Go Backends** | `gRPC`, `HTTP`, `WebSocket`, `MQTT`, `gomobile`, `MySQL`, `Redis`, `Prometheus` / `Grafana`, concurrent services, lifecycle reliability, and field delivery |
| **Media & Device Diagnosis** | `Pion WebRTC`, `RTP`, `FFmpeg`, `AEC / AGC / NS`, `AEC_DUMP`, Android audio, weak networks, and complex LANs |
| **OpenHarmony Adaptation** | Native WebRTC port (`C++`, API 23 ARM32), `OHAudio` / `AudioRenderer` & AEC3 rate/delay alignment, NV12 hardware AVC & camera backpressure, ArkTS RTC client packages, `sherpa-onnx` offline TTS, `HDC` / HiLog tooling (`ohscrcpy`) |
| **Edge Audio & Voice AI** | `FunASR / SenseVoice` live captions, `Matcha-TTS` offline synthesis, `sherpa-onnx` / `ONNX` edge speech workflows, streaming latency & barge-in exploration |

## Selected Engineering Cases

### [WebSocket Half-Open Connections and gRPC Gateway Discovery](https://www.lodan.me/posts/webrtc-grpc-gateway-discovery-recovery/)

- **Problem:** In complex institutional LANs, client-initiated WebSocket connections can stay "half-open" (UI shows online while control messages stop moving), causing unreachable calls and stale sessions or media tracks.
- **Approach & Outcome:** Shifted recovery to a bidirectional local gRPC Gateway model with automatic node discovery, central reachability/session state, idempotent server-side timeout & hangup fallback, and per-participant group track cleanup—validated across 5 fault-injection paths (mid-ring crash, network break, blocked control flow, single-peer leave, simultaneous timeout/hangup) so every failure converges cleanly.

### [Android WebRTC Audio 3A with AEC_DUMP](https://www.lodan.me/posts/android-webrtc-aecdump-audio-3a-debugging/)

- **Problem:** On Android 14 (`RK3562`) WebRTC calls, subjective listening tests for echo, noise, clipping, and unstable loudness drifted across firmware and parameter changes.
- **Approach & Outcome:** Built a reproducible two-device workflow using `AEC_DUMP`, `unpack_aecdump`, and Audacity across fixed 20 s test segments (far-end speech, near-end speech, double talk, room noise), separating `input.wav`, `reverse.wav`, `ref_out.wav`, and `settings.txt` into a 4-branch decision tree to isolate hardware clipping, missing render reference, and APM config mismatch before tuning AEC delay or 3A parameters.

### [OpenHarmony WebRTC Audio Playback Latency](https://www.lodan.me/posts/openharmony-arkweb-webrtc-audio-playback-latency/)

- **Problem:** On OpenHarmony 5.0 (`nweb / ArkWeb`), WebRTC calls developed multi-second audio lag despite healthy network stats (`packetsLost: 0`, RTT `2–21 ms`, jitter `22–31 ms`, steady byte growth).
- **Approach & Outcome:** Traced device logs showing `AudioRendererSinkInner::RenderFrame` taking `100–106 ms` per frame (`len[7056]`), triggering continuous `AudioRenderer` underruns while upper PCM buffers stayed non-empty and kept queuing stale audio; ruled out network/ICE and audio hardware codecs, and set up a native WebRTC m120 (`ohos_webrtc`) A/B path to isolate ArkWeb sink bottlenecks from AudioServer/HAL scheduling.

### [OpenHarmony Native WebRTC Port: Separating Delay from Timing-Rate Mismatch](https://www.lodan.me/posts/openharmony-native-webrtc-audio-3a-port/)

- **Problem:** Moving speakerphone calls on the same tablet from Android M124 to OpenHarmony API 23 (ARM32) brought back severe echo even though media sessions connected cleanly.
- **Approach & Outcome:** Played three reference tones (`900 Hz`, `1,370 Hz`, `2,000 Hz`) and measured an ~8% capture-vs-playback rate mismatch (`0.9146–0.9197`, near `44.1 / 48 kHz = 0.91875`) rather than a fixed delay; implemented capture-side sinc resampling with `OHAudio` frame-position rate estimation, built an opt-in block-FFT reference-alignment verification path (`147.4 ms → 89.2 ms` on dev host) confirming AEC3 consumed aligned frames on API 23 hardware (`reverse_ok` / `capture_ok` = `5800`), and fixed an external-delay out-of-bounds crash with `[0, MaxDelay()]` clamping and regression tests.

[Read all engineering notes →](https://www.lodan.me/posts/)

## Selected Public Work

### [ohscrcpy](https://github.com/snowlyg/ohscrcpy-releases)

A Windows screen-mirroring, remote-control, and debugging workspace for OpenHarmony and Android devices (precompiled Windows releases; ADB / HDC unified routing, multi-device control, HAP/APK management, SSH/SFTP, runtime logs including HiLog / Logcat, PNG/WebM capture, and SHA-256 verified updates with rollback).

[Product page](https://www.lodan.me/products/ohscrcpy/) · [Design notes](https://www.lodan.me/posts/ohscrcpy-openharmony-remote-screen-control/) · [Windows Releases](https://github.com/snowlyg/ohscrcpy-releases/releases)

### [matcha-tts-release](https://github.com/snowlyg/matcha-tts-release)

Precompiled multi-ABI Android APK releases for an offline Matcha-TTS engine (`sherpa-onnx`) registered as a standard Android system TTS service (`com.google.android.tts`). Supports local Chinese speech synthesis, letter-by-letter English readout, and context-aware number pronunciation with no network dependency—sharing aligned text normalization rules, custom lexicon overrides, request cancellation, and short-phrase caching across Android and **OpenHarmony** (OpenHarmony adaptation is not directly open-sourced; paid consultation available).

[Product page](https://www.lodan.me/products/matcha-tts/) · [Latest Releases](https://github.com/snowlyg/matcha-tts-release/releases/latest) · [Consultation](https://www.lodan.me/contact/)

### [AndroidWebRTCGradle](https://github.com/snowlyg/AndroidWebRTCGradle)

A public Android WebRTC sample used as a reproducible debugging utility for two-device calls and `AEC_DUMP` capture. Intentionally scoped as a diagnostic tool rather than a production client.

### [GoEasyFfmpeg](https://github.com/snowlyg/GoEasyFfmpeg)

An earlier Go service for managing FFmpeg streaming processes across RTMP, RTSP, HLS, and FLV workflows, extending EasyDarwin and documenting practical implementation tradeoffs and known limitations.

### [iris-admin](https://github.com/snowlyg/iris-admin)

Earlier open-source Go work: a web admin and RBAC foundation built with Iris / Gin, GORM, Casbin, Redis, Docker, JWT, and REST APIs (`680+` GitHub stars).

## Current Focus & Contact

Open to Go backend, RTC / WebRTC infrastructure, real-time audio / voice AI systems, and device-platform reliability roles (domestic or remote/international) or technical collaboration.

- **Email:** [brendenaudrina6287@gmail.com](mailto:brendenaudrina6287@gmail.com)
- **LinkedIn:** [linkedin.com/in/rodin-luo-3704a21a4](https://www.linkedin.com/in/rodin-luo-3704a21a4/)
- **Website & Contact:** [lodan.me/contact](https://www.lodan.me/contact/) · [X (@rodin990)](https://x.com/rodin990)
