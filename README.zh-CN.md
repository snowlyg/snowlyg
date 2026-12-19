[English](./README.md) · **简体中文**

# 罗丹 · Rodin Luo

**RTC / WebRTC 后端工程师 · Go 信令网关 · 设备与音频稳定性**

`10+ 年软件开发` · `6+ 年 Go 后端` · `近 3 年 RTC / WebRTC` · `30+ 大型医院交付` · `单机 1500+ 终端`

我是一名偏一线实战的开发主管和核心 Go 后端工程师，专注于生产级 RTC / WebRTC 网关、机构设备接入与实时音频稳定性。

我曾独立设计并实现院内视频电话的 Go 网关核心模块，覆盖会话状态、SDP / ICE、coturn 中继路径、弱网恢复、音视频异常处理，以及 Android、Linux、Windows 和 OpenHarmony 跨端集成。在 15+ 人团队中承担核心研发、跨端联调和生产问题推进，交付的系统覆盖 30+ 大型医院，典型项目由 1 台服务器承载 1500+ 终端。

[个人网站](https://www.lodan.me/zh-cn/) · [技术文章](https://www.lodan.me/zh-cn/posts/) · [Email](mailto:brendenaudrina6287@gmail.com) · [LinkedIn](https://www.linkedin.com/in/dan-luo-3704a21a4/) · [X](https://x.com/rodin990)

## 专注方向

| 方向 | 核心实践 |
| --- | --- |
| **RTC 控制面** | 信令、offer / answer、SDP / ICE、STUN / TURN（`coturn`）、显式会话状态、幂等超时与挂断收敛、异常资源清理 |
| **生产级 Go 后端** | `gRPC`、`HTTP`、`WebSocket`、`MQTT`、`MySQL`、`Redis`、`Prometheus` / `Grafana`、并发服务、生命周期可靠性与现场交付 |
| **媒体与设备诊断** | `Pion WebRTC`、`RTP`、`FFmpeg`、`AEC / AGC / NS`、`AEC_DUMP`、Android Audio、OpenHarmony `AudioRenderer`、弱网与复杂局域网 |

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

[阅读全部技术文章 →](https://www.lodan.me/zh-cn/posts/)

## 代表公开项目

### [ohscrcpy](https://github.com/snowlyg/ohscrcpy-releases)

面向 OpenHarmony 和 Android 设备的 Windows 投屏、远程控制与调试工作台（Windows 预编译发布仓库；支持 ADB / HDC 统一路由、多设备控制、HAP/APK 管理、SSH/SFTP、运行日志、PNG 截图与 WebM 录屏，以及带 SHA-256 校验与回滚的应用更新）。

[产品介绍](https://www.lodan.me/zh-cn/products/ohscrcpy/) · [设计笔记](https://www.lodan.me/zh-cn/posts/ohscrcpy-openharmony-remote-screen-control/) · [Windows 版本下载](https://github.com/snowlyg/ohscrcpy-releases/releases)

### [AndroidWebRTCGradle](https://github.com/snowlyg/AndroidWebRTCGradle)

用于双设备通话复现与 `AEC_DUMP` 采集的公开 Android WebRTC 示例。明确定位为可复现排障工具，而非生产客户端。

### [GoEasyFfmpeg](https://github.com/snowlyg/GoEasyFfmpeg)

早期用于管理 FFmpeg 推流进程的 Go 服务，覆盖 RTMP、RTSP、HLS 和 FLV 工作流；基于 EasyDarwin 扩展，并记录了实际实现取舍与已知限制。

### [iris-admin](https://github.com/snowlyg/iris-admin)

早期开源 Go 项目：基于 Iris / Gin、GORM、Casbin、Redis、Docker、JWT 和 REST API 构建的 Web Admin / RBAC 基础框架（`680+` GitHub stars）。

## 当前方向与联系

目前开放 Go 后端、RTC 基础设施、实时音视频及设备平台稳定性相关职位或技术合作。

- **Email：** [brendenaudrina6287@gmail.com](mailto:brendenaudrina6287@gmail.com)
- **LinkedIn：** [linkedin.com/in/dan-luo-3704a21a4](https://www.linkedin.com/in/dan-luo-3704a21a4/)
- **个人网站与联系页：** [lodan.me/zh-cn/contact](https://www.lodan.me/zh-cn/contact/) · [X (@rodin990)](https://x.com/rodin990)
