# 第二批问题待查 / Pending bug investigations

更新：2026-12-10。基线：LiveHime v0.3.2、OBS 32.2.2、浏览器组件 CEF 127/6533。

本文只记录第一批修复之外、仍需复现或上游验证的问题。每项区分已确认事实和待验假设；没有证据前不直接改采集、手柄或性能代码。

## 1. 浏览器手柄只有静态图

跟踪：[LiveHime Issue #3](https://github.com/greyoak111/livehime-macos/issues/3)。

### 已确认

- 用户添加 gamepadviewer 的 PS5 皮肤后能显示静态手柄，但蓝牙和 USB 都没有实时按键反馈；改 HTTPS 无效，原生 OBS 33.0 正常。
- LiveHime 当前是 CEF 127/6533；OBS 33.0 升级到 [CEF 150/7871](https://github.com/obsproject/obs-studio/releases/tag/33.0.0)。这是相关版本差异，但还不是根因证明。
- 当前 `obs-browser` 与 OBS 33 所用版本之间，没有一项明确针对 macOS Gamepad API 的修复。
- 日志里的 Cloudflare CSP 是统计脚本被拦截；`[livehime] update failed: network HTTP 403` 属于更新查询。两者都不能解释手柄输入。
- 网上相近的 [OBS Issue #11694](https://github.com/obsproject/obs-studio/issues/11694) 和 [obs-browser PR #471](https://github.com/obsproject/obs-browser/pull/471) 针对 Windows 的 `Windows.Gaming.Input` 焦点限制，不能直接当作 macOS 结论。

### 待验假设（按顺序）

1. CEF 127 中 Gamepad API 的激活、焦点或后台轮询行为与浏览器不同。
2. gamepadviewer 当前页面在 CEF 127 中存在兼容问题。
3. CEF 内核升级确实修复 macOS 手柄输入。
4. 独立组件补丁影响了 CEF 子进程；静态页面能够渲染，使这一项优先级较低。

### 最小复现与决策

1. 同一台 Mac、同一只真实手柄，分别测试当前开发版组件和原生 OBS 33；USB、蓝牙各跑一次。
2. 用最小本地 HTML 记录 `gamepadconnected`、`navigator.getGamepads()`、按钮变化及 `document.hasFocus()`，不要只观察第三方皮肤。
3. 分别测试浏览器源“交互”窗口有焦点、切回游戏后失去焦点、来源隐藏再显示。
4. 若 CEF 127 在聚焦时正常、后台失效，先查焦点/可见性处理；若聚焦也失效而 CEF 150 正常，再评估只升级浏览器组件。
5. 组件升级需要同时验证 obs-browser 2.27.x、C++20、Chrome Runtime 和 `obs-fork/browser-addon/0001` 的独立 bundle 路径，不能只替换 CEF 文件。

不注入伪造手柄输入，不绕过浏览器的激活或隐私限制。

### 验收

真实 PS5 手柄在游戏中保持焦点时，浏览器源仍能持续显示按键；蓝牙、USB、隐藏/显示来源均正常。arm64、x86_64 组件都重新验证签名、普通网页渲染和浏览器音频。

## 2. VTS / macOS 透明采集

### 已确认

- macOS 没有 Windows 的“游戏采集”来源，应使用 macOS 屏幕采集中的窗口/应用采集。
- 当前代码把 ScreenCaptureKit 固定为 `l10r`：`obs-studio-clean/plugins/mac-capture/mac-sck-video-capture.m`。
- OBS 上游 [PR #13030](https://github.com/obsproject/obs-studio/pull/13030) 指出该格式只有 2 位 alpha，并改用 RGBA64Half 来改善透明度与颜色；相关提交为 `afd3c03a0c29f30a223fe6d08f9ccf4e4f59c2d5`、`686dc44247461fddd844bc619f3d68a8f5e495ef`。

### 待查

- 用户的 VTube Studio 版本、透明背景设置、采集方式和实际画面（黑底、绿边还是完全没有画面）。
- RGBA64Half 在项目支持的最低 macOS 版本和 macOS 27 上的表现，以及采集帧率、GPU/CPU 占用。
- 是只回移植上述两个提交，还是与 CEF 150 一起纳入 OBS 33 基线。OBS 大版本升级另走完整回归，不阻塞小修复版。

### 验收

用真实 VTS 透明场景验证窗口采集：透明区域、半透明边缘和颜色正确，普通显示器/窗口采集不退化；两个架构均测试。若只回移植，还需确认 OpenGL 的 IOSurface 路径完整包含上游两个提交。

## 3. 声音间歇性无法采集

### 已确认

只有一条用户反馈：昨天正常，今天 LiveHime 不录音；同一采集来源在原生 OBS 中正常。没有日志，不能判断是权限、设备切换、配置还是插件回调。

LiveHime 与原生 OBS 使用不同 Bundle ID 和配置目录；同名来源不保证使用同一个底层设备 UID。字幕功能会附加音频回调，但目前没有证据证明它改变了原始音频。

### 需要收集

- LiveHime、原生 OBS、macOS 的具体版本，以及故障发生时间。
- 来源类型（音频输入、macOS 屏幕采集音频等）、设备名称和设置；失败时完整 OBS 日志。
- 系统设置中的麦克风/屏幕录制权限状态；设备是否经过蓝牙、USB 或聚合设备。
- 字幕开启/关闭、静音/取消静音、设备断开重连、系统睡眠唤醒后的对照结果。
- 同一时刻原生 OBS 与 LiveHime 的来源设置和日志，而不是只比较显示名称。

### 修复与验收边界

先确定失败发生在权限、设备枚举、采集插件还是字幕回调，再修改对应层。修复后覆盖启动、设备重连、睡眠唤醒、静音切换及字幕开关；不能用重新授权或重启作为永久修复。

## 4. M5 MacBook Air 打开后系统卡顿

### 已确认

用户报告 LiveHime 和原生 OBS 都会卡，1920×1080，看到 CPU 占用只有约 3%。因此目前没有证据证明 LiveHime 插件是唯一原因；CPU 占用低也不能单独证明或排除 GPU、内存压力、采集格式和热限制。

### 最小对照

1. 分别用原生 OBS 和 LiveHime 创建空场景，再逐个加入实际来源，找到触发卡顿的来源。
2. 对比 30/60 FPS、画布/输出分辨率、视频编码器、浏览器来源和屏幕采集开关。
3. 保存同一时间段的 OBS 日志、GPU/CPU/内存压力和设备温度/功耗记录；注明外接显示器与采集设备。
4. 若只有 LiveHime 复现，再分别关闭字幕、弹幕画面来源和悬浮窗，比较插件开销。

### 处理结果

若原生 OBS 同样复现，先形成配置建议或上游报告；若只有 LiveHime 复现，才转为插件性能缺陷。散热设备可以作为用户侧改善手段，但不能代替根因定位。

## 不计入第二批缺陷

- macOS 27 菜单栏崩溃、macOS 27.2 启动崩溃已分别在 v0.3.1、v0.3.2 修复；若最新版仍失败，需要新的崩溃报告。
- 连麦是新功能需求；共享屏幕已有 OBS 采集能力。二者不占本次缺陷排查队列。
