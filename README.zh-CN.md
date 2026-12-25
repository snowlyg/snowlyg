[English](./README.md) · **简体中文**

# 罗丹 · Rodin Luo

**Go 后端 & RTC / WebRTC 工程师 · 信令网关 · 端云音频与实时语音 AI**

`10+ 年软件开发` · `6+ 年 Go 后端` · `近 3 年 RTC / WebRTC` · `30+ 大型医院交付` · `单机 1500+ 终端`

我是一名偏一线实战的开发主管和核心 Go 后端工程师，专注于生产级 RTC / WebRTC 网关、机构设备接入与实时音频稳定性。

我曾独立设计并交付院内视频电话的 Go 音视频网关核心模块（约 7 万行 Go、1400+ 次提交），覆盖显式会话状态、SDP / ICE、coturn 中继路径、弱网恢复、音视频异常处理，以及 Android、Linux、Windows 和 OpenHarmony 跨端集成。在 15+ 人团队中承担核心研发、跨端联调和生产问题推进，交付的系统覆盖 30+ 大型医院，典型项目由 1 台服务器承载 1500+ 终端；新版网关替换旧版后，医院端问题反馈由频繁降至 1–2 年仅 2–3 次，且均为硬件或院内网络 / 实施原因。

近期，我将这套 RTC 与音频排障能力延伸至**端侧音频与实时语音 AI**，实践 `FunASR / SenseVoice` 流式实时字幕、离线 `Matcha-TTS` 语音合成与 `sherpa-onnx` 端侧推理。

[个人网站](https://www.lodan.me/zh-cn/) · [技术文章](https://www.lodan.me/zh-cn/posts/) · [Email](mailto:brendenaudrina6287@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rodin-luo-3704a21a4/) · [X](https://x.com/rodin990)

## 专注方向

| 方向 | 核心实践 |
| --- | --- |
| **RTC 控制面** | 信令、offer / answer、SDP / ICE、STUN / TURN（`coturn`、`pion/turn`）、显式会话状态、幂等超时与挂断收敛、异常资源清理 |
| **生产级 Go 后端** | `gRPC`、`HTTP`、`WebSocket`、`MQTT`、`gomobile`、`MySQL`、`Redis`、`Prometheus` / `Grafana`、并发服务、生命周期可靠性与现场交付 |
| **媒体与设备诊断** | `Pion WebRTC`、`RTP`、`FFmpeg`、`AEC / AGC / NS`、`AEC_DUMP`、Android Audio、弱网与复杂局域网 |
| **开源鸿蒙适配** | 原生 WebRTC 移植（`C++`、API 23 ARM32）、`OHAudio` / `AudioRenderer` 与 AEC3 速率/延迟对齐、NV12 硬件 AVC 与相机背压、ArkTS 音视频客户端包、`sherpa-onnx` 离线 TTS、`HDC` / HiLog 调试工具（`ohscrcpy`） |
| **端侧音频与语音 AI** | `FunASR / SenseVoice` 流式字幕、`Matcha-TTS` 离线合成、`sherpa-onnx` / `ONNX` 端侧推理、流式延迟与打断（barge-in）探索 |

## 代表排障案例

### [WebSocket 假连接与 gRPC Gateway 自动发现](https://www.lodan.me/zh-cn/posts/webrtc-grpc-gateway-discovery-recovery/)

- **问题：** 复杂局域网中的客户端单向 WebSocket 容易出现“连接看似存活、业务消息不再流动”的假在线状态，导致呼叫不可达以及旧会话、旧媒体映射残留。
- **方案与结果：** 将恢复模型重构为支持双向触达的本地 gRPC Gateway 架构，补齐节点自动发现、中心可达性与会话状态表、服务端幂等超时/挂断兜底及多人通话单端离开清理；通过 5 类故障注入场景验证（振铃期进程崩溃、断网、控制流失效、单端离会、超时与手动挂断并发），确保所有异常路径均收敛到明确状态。

### [使用 AEC_DUMP 排查 Android WebRTC 音频 3A](https://www.lodan.me/zh-cn/posts/android-webrtc-aecdump-audio-3a-debugging/)

- **问题：** Android 14（`RK3562`）设备 WebRTC 通话中的回声、底噪、削波与响度波动若仅靠人耳主观对比，难以在固件与参数迭代中复现和归因。
- **方案与结果：** 建立基于 `AEC_DUMP`、`unpack_aecdump` 和 Audacity 的双机固定 20 秒分段采集流程（远端说话、近端说话、双讲、环境底噪），拆分核对 `input.wav`、`reverse.wav`、`ref_out.wav` 和 `settings.txt` 四类证据，沉淀 4 路根因判断树，在调参前先分离硬件削顶、远端参考缺失与 APM 配置错配。

### [OpenHarmony WebRTC 音频播放延迟](https://www.lodan.me/zh-cn/posts/openharmony-arkweb-webrtc-audio-playback-latency/)

- **问题：** OpenHarmony 5.0（`nweb / ArkWeb`）与 Chrome 通话时音频延迟累积至数秒，但 WebRTC 网络指标正常（`packetsLost: 0`，RTT `2~21 ms`，jitter `22~31 ms`，收发字节持续增长）。
- **方案与结果：** 结合设备日志定位到 `AudioRendererSinkInner::RenderFrame` 单次耗时高达 `100~106 ms`（`len[7056]`），引发持续 `AudioRenderer` underrun，同时上层非空缓存持续排队旧 PCM；由此排除网络/ICE 与音频硬编解码误判，并建立 native WebRTC m120（`ohos_webrtc`）对照路径，清晰隔离 ArkWeb 播放 sink 与 AudioServer/HAL 调度边界。

### [OpenHarmony 原生 WebRTC 移植：区分回声延迟与采放速率偏差](https://www.lodan.me/zh-cn/posts/openharmony-native-webrtc-audio-3a-port/)

- **问题：** 同一台平板从 Android M124 迁移到 OpenHarmony API 23（ARM32）后，免提通话虽然正常接通，但回声问题重新出现。
- **方案与结果：** 播放三组参考音（`900 Hz`、`1,370 Hz`、`2,000 Hz`）实测出约 8% 的采放速率偏差（`0.9146–0.9197`，接近 `44.1 / 48 kHz = 0.91875`），而非单纯固定延迟；基于 `OHAudio` 帧位置速率估算实现采集侧 sinc 重采样，搭建可选的分块 FFT 参考对齐验证路径（开发机上 `147.4 ms → 89.2 ms`），并在 API 23 真机确认 AEC3 正常消费对齐帧（`reverse_ok` / `capture_ok` = `5800`），同时修复外部延迟越界崩溃并补齐 `[0, MaxDelay()]` 钳位回归测试。

[阅读全部技术文章 →](https://www.lodan.me/zh-cn/posts/)

## 代表公开项目

### [ohscrcpy](https://github.com/snowlyg/ohscrcpy-releases)

面向 OpenHarmony 和 Android 设备的 Windows 投屏、远程控制与调试工作台（Windows 预编译发布仓库；支持 ADB / HDC 统一路由、多设备控制、HAP/APK 管理、SSH/SFTP、HiLog / Logcat 运行日志、PNG 截图与 WebM 录屏，以及带 SHA-256 校验与回滚的应用更新）。

[产品介绍](https://www.lodan.me/zh-cn/products/ohscrcpy/) · [设计笔记](https://www.lodan.me/zh-cn/posts/ohscrcpy-openharmony-remote-screen-control/) · [Windows 版本下载](https://github.com/snowlyg/ohscrcpy-releases/releases)

### [matcha-tts-release](https://github.com/snowlyg/matcha-tts-release)

基于 Matcha-TTS 与 `sherpa-onnx` 的离线语音合成引擎，本仓库公开发布 Android 多架构 APK（注册为标准系统 TTS 服务，包名 `com.google.android.tts`），支持本地中文合成、英文字母逐拼播报及上下文数字读法，无需联网即可运行。Android 与 **OpenHarmony（开源鸿蒙）** 双端统一文本归一化规则，并支持自定义词典、请求取消与短语缓存；开源鸿蒙适配版本未直接开源，有需求可付费咨询。

[产品介绍](https://www.lodan.me/zh-cn/products/matcha-tts/) · [最新版本下载](https://github.com/snowlyg/matcha-tts-release/releases/latest) · [付费咨询](https://www.lodan.me/zh-cn/contact/)

### [AndroidWebRTCGradle](https://github.com/snowlyg/AndroidWebRTCGradle)

用于双设备通话复现与 `AEC_DUMP` 采集的公开 Android WebRTC 示例。明确定位为可复现排障工具，而非生产客户端。

### [GoEasyFfmpeg](https://github.com/snowlyg/GoEasyFfmpeg)

早期用于管理 FFmpeg 推流进程的 Go 服务，覆盖 RTMP、RTSP、HLS 和 FLV 工作流；基于 EasyDarwin 扩展，并记录了实际实现取舍与已知限制。

### [iris-admin](https://github.com/snowlyg/iris-admin)

早期开源 Go 项目：基于 Iris / Gin、GORM、Casbin、Redis、Docker、JWT 和 REST API 构建的 Web Admin / RBAC 基础框架（`680+` GitHub stars）。

## 当前方向与联系

目前开放 Go 后端、RTC / WebRTC 基础设施、实时音频 / 语音 AI 系统及设备平台稳定性相关职位（国内或海外 / 远程）或技术合作。

- **Email：** [brendenaudrina6287@gmail.com](mailto:brendenaudrina6287@gmail.com)
- **LinkedIn：** [linkedin.com/in/rodin-luo-3704a21a4](https://www.linkedin.com/in/rodin-luo-3704a21a4/)
- **个人网站与联系页：** [lodan.me/zh-cn/contact](https://www.lodan.me/zh-cn/contact/) · [X (@rodin990)](https://x.com/rodin990)
