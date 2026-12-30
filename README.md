# 掌令 · PALM

> 用手机（语音或文字）本地直连，指挥电脑上正在运行的 AI agent —— 终端里的 Claude Code / Codex / Gemini CLI…，浏览器里的 ChatGPT / Claude / Gemini / DeepSeek / Kimi / 豆包 / 元宝…，桌面上的 ChatGPT / Claude / Cursor…
> **不经过任何云端 AI，不用远程桌面；所有指令和数据只在这台电脑上。**

---

## 中文说明（Chinese）

### 这是什么

掌令 · PALM 是一个**通用 AI agent 遥控器**：电脑上装好「掌令 · PALM」，手机浏览器扫码配对后，就能在同一个界面里看到你这台电脑上正在运行的所有 AI agent——不管它们是命令行程序、网页对话、还是桌面 App——然后直接用语音或文字给它们下指令、喊停、点确认、切模式。

它解决的问题：你电脑上同时开着好几个 AI agent（写代码的、查资料的、跑任务的），不想一直坐在电脑前；手机不在同一个「远程桌面」里也能零延迟地指挥它们。

### 优势

1. **一个入口，管所有类型的 agent**（按市面常用度覆盖，不绑定某一家）
   - 终端类（20+ 常见 CLI）：Claude Code、Codex、DeepSeek Harness、WorkBuddy、Gemini CLI、Qwen Code、OpenCode、Crush、Goose、Aider、Amp、Factory Droid、Kimi CLI、GitHub Copilot CLI、Cursor Agent、Qoder、iFlow、Trae…（没单独适配的走通用终端兜底）
   - 网页类：ChatGPT、Claude、Gemini、DeepSeek、Kimi、豆包、腾讯元宝 + 本机 DeepSeek Harness 网页端 + 任意网页通用兜底
   - 桌面 App 类（macOS，三层覆盖）：精确适配 ChatGPT / Claude / Cursor；通用桌面兜底覆盖 Windsurf、Trae、Qoder、Cherry Studio、Chatbox、Kimi、元宝、DeepSeek、Zed、Jan、LM Studio、Cline 等常见桌面 AI App；豆包等自绘界面走「截屏 + 键盘」兜底
2. **本地直连，零延迟**：核心进程就在你电脑上，手机走局域网/Tailscale 直连，不经任何云端
   - 实测（本机、局域网回环）：文字指令送达 p50 ≈ 5–70 ms；语音识别在本机离线完成（26 MB 中英模型），松手到出稿 1–43 ms；点「同意」到生效 ≈ 0.12 s；模式切换并读屏回显 ≈ 0.37 s
3. **轻量**：核心可执行文件约 20 MB，空闲常驻内存约 8 MB；无 Electron 大壳；无遥测、无外联
4. **中文确认卡（原文照登）**：agent 弹权限确认时，手机上是结构化中文卡：谁想做什么、命令/路径/网址原文一字不改用等宽字体照登、影响说明、全中文选项按钮；每个按钮按自己的编号精确点选，点完回读确认弹窗真的消失；启动时的「信任此文件夹」询问（Claude Code 与 CodeBuddy 等界面）同样会变成中文确认卡，点「信任此文件夹并继续」会自动把光标移到 Yes 并回车
5. **安全**
   - 只监听局域网 / Tailscale 私网，绝不暴露公网
   - 6 位配对码一次性配对 + 设备密钥，可查看并吊销每台设备；手机连续 2 小时未使用后配对自动失效，需重新扫码配对
   - 只有已关联的 agent 才有资格出现在「正在运行」并被控制：终端 CLI 与桌面 App 需在「设置 → 本机的 agent → 管理关联」中勾选；网页端以浏览器扩展配对或手动接入当前标签页为准
   - 所有指令与确认操作写本地审计日志（保留 30 天，可导出）
   - 高风险档位（完全放开权限一类）需长按 1 秒确认
6. **大任务 · 工作群 · 汇报**：可以把多个 agent 拉进临时工作群，写一份任务单，按依赖自动接力派发（各用独立 git 副本防写冲突）、超时暂停全停重试、总汇报与逐个汇报（可选 Markdown / PNG / PDF）
7. **语音三种方式**：手机/电脑都支持按住说话；连续语音（点一下一直说、停顿 3 秒自动发送、可调 1–10 秒）；电脑桌面 App 还有**全局语音快捷键**（默认 Control + Space，可选 Option + Space · Windows 为 Ctrl + Shift + Space，或关闭）——在任何软件里、窗口缩到菜单栏时都能直接用：已开辅助功能时按住说、松开就发（未开时按一下开始、说完停顿自动发、再按一下立即发送），**Esc 取消**，**快速连点两下进入连续听**；屏幕下方弹出不抢焦点的悬浮听写条（跟随掌令明暗主题），实时显示识别文字、要发给谁和送达耗时；设置里可「试说一句（只识别不发送）」、查看辅助功能/麦克风权限状态；还支持本地语音口令：停、继续、同意、拒绝、下一个、上一个、切到 xx、计划模式
8. **界面**：宣纸 · 墨 · 朱砂的东方极简设计系统，明暗双主题，4 套实拍自然背景（雾山 / 晨海 / 沙丘 / 星野）+ 纯纸；全站零 emoji，图标全部为真实 SVG

### 性能与体量（实测参考）

| 项 | 实测 |
|---|---|
| 核心二进制 | 约 20 MB |
| 空闲常驻内存 | 约 8 MB（不含识别模型） |
| 文字指令送达 | p50 约 5–70 ms（本机回环/局域网） |
| 语音松手 → 最终文本 | 1–43 ms（流式，离线模型） |
| 同意回执（点击 → 生效确认） | 约 120 ms |
| 模式切换 → 读屏回显 | 约 370 ms |
| 识别模型（可选下载） | 26 MB 中文流式 int8（离线） |

### 界面预览（真实运行截图 · 演示数据）

**电脑端 · 桌面主控制台**（终端会话 + 中文确认卡，所有命令原文照登）

![桌面主控制台](screenshots/desktop-console.png)

**电脑端 · 设置「语音与翻译」**（全局语音快捷键、语音口令等）

![设置 · 语音与翻译](screenshots/desktop-settings-voice.png)

**电脑端 · 连接手机面板**（二维码配对、保持连接与手机端使用方式说明）

![连接手机面板](screenshots/desktop-connect-phone.png)

**电脑端 · 全局语音悬浮听写条**（不抢焦点；演示截图）

![正在听](screenshots/hud-listening.png)

![已送达](screenshots/hud-delivered.png)

**手机端 · 首页与会话确认卡**（浏览器与安卓 App 为同一套界面）

<img src="screenshots/phone-home.png" width="300" alt="手机首页"> <img src="screenshots/phone-session.png" width="300" alt="手机会话确认卡">

### 下载

本仓库按平台存放安装包（每个目录附 `.sha256` 校验文件与 `内容说明.txt`），也可在 Releases 页下载同一批附件：

- macOS（Apple Silicon）：`Mac/掌令 · PALM_0.1.0_arm64.dmg`
- Windows（x64）：`Windows/掌令 · PALM_0.1.0_x64_setup.exe`
- Android（可选 App，也可不安装用浏览器）：`Android/掌令 · PALM_0.1.0_android.apk`
- 离线语音识别模型（可选，语音输入用）：`Models/掌令 · PALM_0.1.0_asr-model-zh.tar.gz`

### 安装与首次使用

**macOS（Apple Silicon）**
1. 下载 `Mac/掌令 · PALM_0.1.0_arm64.dmg`，打开后把「掌令 · PALM」拖进「应用程序」。
2. 首次打开若系统提示「无法验证开发者」：在应用图标上**右键 → 打开**，或到 系统设置 → 隐私与安全性 里点「仍要打开」（我们没有购买 Apple 开发者签名/公证，这是正常提示）。
3. 打开「掌令 · PALM」桌面窗口（会自动拉起后台核心）。首次使用桌面 App 控制、网页端/终端里运行的会话时，按设置页提示给「掌令 · PALM」授予：
   - **辅助功能**（读桌面 App 控件、点按钮）
   - **屏幕录制**（「看一眼」窗口截图）
   - **控制「终端」**（接管你在系统终端里自己开的 agent，可选）
   没授权也能用受管终端会话和网页端。
4. 手机与电脑连同一个 WiFi（外出可装 Tailscale 组成虚拟局域网），用手机浏览器扫桌面窗口/托盘里显示的二维码（或手动输入 6 位配对码）→ 浏览器菜单「添加到主屏幕」即可像 App 一样使用。安卓手机也可选择安装「掌令 · PALM」安卓 App（见「手机端使用方式」）。
5. 可选：安装离线语音识别模型（约 26 MB，下载地址与步骤见下方「语音识别模型」一节）；手机浏览器用语音需要 HTTPS（可用 Tailscale serve）。

**Windows（x64，Windows 10/11）**
1. 下载 `Windows/掌令 · PALM_0.1.0_x64_setup.exe`，双击运行（当前用户安装，不需要管理员权限）。
2. 若 SmartScreen 弹出「Windows 已保护你的电脑」：点「更多信息」→「仍要运行」（我们没有购买代码签名证书）。
3. 首次启动若 Windows 防火墙弹窗：请允许**专用网络**（手机在同一局域网连接电脑需要）。
4. 桌面 App 控制依赖 Windows UI Automation；此版本 Windows 端为 CI 自动构建 + 自动测试，**尚未在 Windows 真机上逐项验收**，如有问题请反馈。

**浏览器扩展（可选，Chrome / Edge）**
本公开下载包不含扩展程序（扩展随项目源码提供，开发者模式下「加载已解压的扩展程序」载入）。支持 7 个常见网页 AI 站点 + 本机 DeepSeek Harness 网页端 + 通用兜底。

### 语音识别模型（可选，语音输入用）

语音识别完全在电脑本机离线完成，需先安装离线识别模型（约 26 MB，中文流式 int8，来源：k2-fsa/sherpa-onnx 开源模型 `sherpa-onnx-streaming-zipformer-small-ctc-zh-int8-2025-04-01`）：
1. 下载 `Models/掌令 · PALM_0.1.0_asr-model-zh.tar.gz`（也可在 GitHub Releases 页下载同一附件）。
2. 解压到电脑的掌令数据目录下的 `models` 文件夹：macOS 为 `~/.palm/models/`，Windows 为 `%USERPROFILE%\.palm\models\`（解压后应存在 `models/ctc/sherpa-onnx-streaming-zipformer-small-ctc-zh-int8-2025-04-01/` 目录）。
3. 重启掌令（或重启核心）后在「设置 → 语音与翻译 → 本机语音识别」看到「已就绪」即可使用语音输入。
4. 未安装模型时，文字指令、确认卡等其它功能不受影响。


### 手机端使用方式（iPhone / 安卓）

掌令的手机端有两种形态：**不安装 App 直接用浏览器**（iPhone 与安卓通用），或**在安卓上安装「掌令 · PALM」App（可选）**。两种方式连接同一个电脑端核心，功能一致，可随时切换。

**方式一：浏览器直连（iPhone / 安卓通用，无需安装）**
1. 手机与电脑连接同一局域网（或已配置 Tailscale）。
2. 用手机相机扫描电脑端「连接手机」面板中的二维码，在手机浏览器中打开并完成配对（也可手动输入地址与 6 位配对码）。
3. 在浏览器菜单中选择「添加到主屏幕」或收藏，以便下次直接访问。
4. 说明：浏览器语音输入需要 HTTPS 地址（推荐使用 Tailscale，见「外出远程」）；电脑网络地址不变时可直接再次打开，手机连续 2 小时未使用时配对自动失效，需重新扫码配对。

**方式二：安卓 App（可选，APK 直接安装，不上架应用商店）**
1. 下载 `Android/掌令 · PALM_0.1.0_android.apk`（也可在 GitHub Releases 页下载同一附件）；首次安装如系统提示「未经验证的应用」或「未知来源」，请选择允许安装（安装包为自签名，未上架应用商店）。
2. 打开 App，点击「扫描电脑二维码添加」，扫描电脑端「连接手机」面板中的二维码即可完成配对；连接过的电脑会自动记住，下次直接点击进入；也可选择「手动输入地址与配对码」。
3. 同一局域网内，App 内可直接使用「按住说话」与连续语音，无需 HTTPS 或 Tailscale；离开局域网远程使用时仍建议使用 Tailscale。
4. **后台提醒（可选开关）**：打开 App 首页的「后台提醒」开关并允许通知后，掌令会在后台保持与电脑的本地连接（显示一条常驻通知，不经过任何云端推送）；有已关联的会话进入「等你确认」时，手机弹出带提示音的通知，点击可直接进入该会话。
5. **应用内检查更新**：打开 App 时自动查询本仓库 Releases 最新版本，发现新版本会提示下载并安装（首次安装更新包需允许「掌令 · PALM」安装未知应用）；也可点击顶部「版本 x.x.x · 检查更新」手动检查。
6. 未安装 App 的安卓手机无需任何额外操作，按「方式一」用浏览器连接即可。

### 开新任务：终端 agent、桌面 App 与 DeepSeek Harness

在「开新任务」里选择已关联的条目：
- **终端类 agent**（Claude Code、Codex、CodeBuddy 等）：按所选位置启动一个受管终端会话；首次出现的「信任此文件夹」等启动询问会以中文确认卡呈现，点「信任此文件夹并继续」即可进入。
- **桌面 App**（如 WorkBuddy 桌面端、ChatGPT、豆包、哪吒等，已安装且已关联）：直接打开该桌面 App；窗口出现后会自动出现在「正在运行」里，可发话/确认/看一眼。前提是「设置 → 桌面 App 控制」里的辅助功能与屏幕录制权限已开启（每次更新/重装后系统可能要求重新授权，开新任务面板会提示）。ChatGPT / Claude 为精确适配；Windsurf、Trae、Qoder、WorkBuddy、哪吒等走通用桌面兜底；豆包为自绘界面，走「截屏 + 键盘」兜底（切换焦点后模拟输入并回车，读不到对话内容，用「看一眼」截图核对）。
- **DeepSeek Harness**：其终端版是一次性任务，必须在「第一句话」里写明要它做的事才能启动（启动后在掌令的终端会话里可看过程与结果）；它没有交互式终端界面，交互界面是网页端，需要在浏览器中打开并用掌令浏览器扩展接入控制。
- **WorkBuddy 与 CodeBuddy**：终端版命令是 `codebuddy`（条目名「CodeBuddy（WorkBuddy 终端）」），桌面端 App 是单独条目「WorkBuddy（桌面端）」，两者分开关联、分开显示，避免混淆。

### 外出远程（手机不在同一 WiFi 时，可选）

默认不需要任何设置：手机和电脑连同一个 WiFi 扫码即可用。想出门在外（4G / 公司网）也遥控电脑，推荐用 **Tailscale**（个人免费版）：

1. 电脑装 Tailscale 并登录（`https://tailscale.com/download`）
2. 手机装 Tailscale（iPhone App Store / Android Google Play，官方下载页 `https://tailscale.com/download`）并登录**同一个账号**
3. 回到掌令「连接手机」面板点「重新检测」：检测到后二维码会自动优先使用稳定的加密远程地址（地址固定，不随 WiFi / 公网 IP 变化；也可在电脑上执行 `tailscale serve 8788` 获得 HTTPS 地址，手机语音麦克风也能用）
4. 手机不在家时用这个远程地址打开 / 添加到主屏幕即可

说明：Tailscale 只负责你两台设备之间的加密点对点连接（打洞失败时走其加密中继），**不经过我们的服务器**。它的控制面在境外，国内网络登录/连接可能不稳定；可用 ZeroTier、蒲公英等组网工具替代，原理相同。

**关于地址变化**：安装后「连接手机」面板会实时列出可用地址（局域网 IP、固定局域网名 `电脑名.local`、Tailscale 远程地址），每次打开都会重新探测并刷新二维码，不会写死旧 IP。

### 需要注意的事项 / 已知限制

- **安装包未签名**：macOS 会在第一次打开时拦截一下（右键打开即可）；Windows 会弹 SmartScreen 提示（更多信息 → 仍要运行）。以后如购买证书再消除。
- **桌面 App 适配会随对方改版失效**：各 App 更新界面后可能读不到输入框，此时会如实提示「没找到输入框（App 可能改版了），请点『看一眼』」，绝不假装成功。ChatGPT / Claude 桌面已在本机实测；Cursor 以及 Windsurf / Trae / Qoder 等走通用桌面兜底的 App 属于「已适配未真机验证」；豆包桌面是自绘界面，只能发文字 + 「看一眼」截图，无法读取对话或代点确认。
- **Claude 桌面** 在部分国家/地区不可用（由 Anthropic 地区策略决定）。
- 桌面 App 的「模式」目前只读展示，暂不支持切换。
- 手机语音识别在本机完成；桌面端语音用电脑麦克风。连续语音的停顿间隔默认 3 秒可调。
- Windows 版暂不支持接管「系统终端里你自己开的」外部会话（受管会话、网页端、桌面 App 可用）；Windows 真机接管验收待有 Windows 机器后进行。
- 安卓 App 与 Windows 版一样为 CI 自动构建，尚未在安卓真机上逐项验收；如遇问题请反馈。后台提醒需保持一条常驻通知并消耗少量电量；不经过任何云端推送。
- 网页端 7 个云端站点的页面结构由各站点决定，如遇改版失效会提示；扩展只读你已登录并打开的对话标签页，不主动发起任何请求。
- 全部数据留在本机：`~/.palm`（macOS）/ `%USERPROFILE%\.palm`（Windows）；不收集、不上传任何遥测。

### 隐私承诺

- 无云端中继、无账号、无遥测、无自动上报；不使用时无任何外联。
- 屏幕/网页/桌面内容只在本机读取与传递，手机经由你自有的局域网或 Tailscale 连接查看。
- 所有控制指令写本地审计日志，支持导出；设备可随时在设置里吊销。

---

## English (for international users)

### What is 掌令 · PALM (PALM)?

**A universal local remote control for AI agents running on your computer.** Pair your phone with your computer (QR code, same LAN or Tailscale), and you get one unified view of every AI agent running there — terminal CLIs, web chats, and desktop AI apps — and control them by voice or text: send instructions, stop, approve permission prompts, switch modes.

No cloud AI in the loop. No remote desktop. Everything stays on your computer.

### Highlights

1. **One place for all kinds of agents** (coverage-first, not tied to one vendor)
   - Terminals (20+ popular CLIs): Claude Code, Codex, DeepSeek Harness, WorkBuddy, Gemini CLI, Qwen Code, OpenCode, Crush, Goose, Aider, Amp, Droid, Kimi CLI, Copilot CLI, Cursor Agent, Qoder, iFlow, Trae… plus a generic terminal fallback.
   - Web chats: ChatGPT, Claude, Gemini, DeepSeek, Kimi, Doubao, Yuanbao, local DeepSeek Harness web UI, plus a generic page fallback via a lightweight MV3 browser extension.
   - Desktop apps (macOS, three tiers): exact adapters for ChatGPT, Claude and Cursor; a generic desktop fallback for common Electron-style AI apps (Windsurf, Trae, Qoder, Cherry Studio, Chatbox, Kimi, Yuanbao, DeepSeek, Zed, Jan, LM Studio, Cline, …); screenshot + keyboard fallback for custom-drawn UIs such as Doubao.
2. **Local, zero-latency transport**: core runs on your computer; phone connects directly over LAN/Tailscale. Typed command delivery p50 ≈ 5–70 ms; on-device streaming speech recognition (26 MB model, fully offline), release-to-final 1–43 ms; approve-to-effect ≈ 0.12 s; mode switch with UI read-back ≈ 0.37 s.
3. **Lightweight**: ~20 MB core binary, ~8 MB idle memory, no Electron shell, no telemetry, zero outbound connections when idle.
4. **Chinese confirmation cards with verbatim payloads**: permission prompts become structured cards — who wants to do what, commands/paths/URLs shown verbatim in a monospace block, plain-language impact, localized buttons; each option is clicked by its own key and the dialog vanishing is read back. Startup "trust this folder" prompts (Claude Code, CodeBuddy, etc.) are also turned into a Chinese card: choosing "信任此文件夹并继续" moves the cursor to Yes and presses Enter for you.
5. **Security**: listens only on your LAN/Tailscale private network; one-time 6-digit pairing + device keys; revoke devices anytime; phone pairings expire after 2 hours of inactivity (re-pair by QR); only associated agents (ticked under Settings → On-device agents → Manage associations; web sessions by extension pairing or explicit tab attach) appear in Running and can be controlled; local audit log (30 days, exportable); risky permission modes require a 1-second long press.
6. **Big tasks, ad-hoc work groups, reports**: pull several agents into a temporary group, write one task sheet, and let them relay subtasks by dependency (each gets an isolated git worktree), with timeouts, pause/stop all, retry, and per-agent + overall reports exportable as Markdown / PNG / PDF.
7. **Voice**: push-to-talk on phone and desktop, plus continuous voice (talk naturally; auto-send after a 3 s pause, adjustable 1–10 s). The desktop app also has a **global voice hotkey** (default Control + Space; Option + Space on macOS, Ctrl + Shift + Space on Windows, or off in Settings) that works from any app or while the window is tucked in the tray: hold to talk and release to send with Accessibility granted (otherwise tap to start, auto-send after a pause, tap again to send now), **Esc cancels**, **double-tap for continuous listening**; a non-activating floating bar (follows the app light/dark theme) shows live transcription, the target session and send latency. Settings offers a "test utterance (transcribe only)" button, Accessibility / microphone status, and local voice commands: stop, continue, approve, reject, next, previous, switch to X, plan mode.
8. **Design**: an East-Asian minimal "rice paper · ink · cinnabar" design system, light & dark themes, four photographic nature backgrounds (misty mountains / dawn sea / dunes / starry night) and a plain paper option. Zero emoji; real SVG icons throughout.

### Measured numbers (reference)

| Item | Measured |
|---|---|
| Core binary | ~20 MB |
| Idle resident memory | ~8 MB (without speech model) |
| Command delivery | p50 ≈ 5–70 ms (localhost/LAN) |
| Speech release → final text | 1–43 ms (streaming, offline) |
| Approve → confirmed | ~120 ms |
| Mode switch → read-back | ~370 ms |
| Optional speech model | 26 MB int8 streaming (offline) |

### Screenshots (from a live demo instance with sample data)

**Desktop · main console** (terminal session + Chinese confirmation card with verbatim command)

![Desktop console](screenshots/desktop-console.png)

**Desktop · Settings — Voice & translation**

![Settings · voice](screenshots/desktop-settings-voice.png)

**Desktop · Connect phone panel** (QR pairing, keep-connected & phone usage notes)

![Connect phone](screenshots/desktop-connect-phone.png)

**Desktop · global voice floating bar** (non-activating HUD)

![Listening](screenshots/hud-listening.png)

![Delivered](screenshots/hud-delivered.png)

**Phone · home & session confirmation card** (same UI in browser and Android app)

<img src="screenshots/phone-home.png" width="300" alt="Phone home"> <img src="screenshots/phone-session.png" width="300" alt="Phone confirmation card">

### Downloads

Installers are stored per platform in this repository (each folder includes a `.sha256` checksum and a `内容说明.txt` notes file); the same files are also attached to the Releases page:

- macOS (Apple Silicon): `Mac/掌令 · PALM_0.1.0_arm64.dmg`
- Windows (x64): `Windows/掌令 · PALM_0.1.0_x64_setup.exe`
- Android (optional app; browser-only works too): `Android/掌令 · PALM_0.1.0_android.apk`
- Offline speech recognition model (optional, for voice input): `Models/掌令 · PALM_0.1.0_asr-model-zh.tar.gz`

### Install & first run

**macOS (Apple Silicon)**
1. Download `Mac/掌令 · PALM_0.1.0_arm64.dmg`, open it, drag 「掌令 · PALM」 into Applications.
2. If macOS says the app cannot be verified: **right-click the app → Open**, or go to System Settings → Privacy & Security → "Open Anyway". (The app is not notarized; this is expected.)
3. Launch 「掌令 · PALM」 (it starts the background core automatically). Grant permissions when prompted / in Settings:
   - **Accessibility** — read and click controls of desktop AI apps
   - **Screen Recording** — the "Take a look" window screenshot
   - **Automation → Terminal** — optional, to control agents you launched in Terminal yourself
4. Connect phone and computer to the same Wi-Fi (or Tailscale when away). Scan the QR code shown in the desktop window/tray with your phone browser (or type the 6-digit pairing code), then "Add to Home Screen". The phone UI needs HTTPS for microphone access — use Tailscale Serve or similar.
5. Optional: install the offline speech model (~26 MB; see "Speech recognition model" below). Browser voice input needs HTTPS (Tailscale serve works).

**Windows (x64, Windows 10/11)**
1. Download `Windows/掌令 · PALM_0.1.0_x64_setup.exe` and run it (per-user install, no admin needed).
2. If SmartScreen warns: **More info → Run anyway** (the installer is not code-signed).
3. Allow **Private networks** if Windows Firewall asks (needed for phone connection on LAN).
4. Desktop-app control uses Windows UI Automation. The Windows build is produced and auto-tested in CI only — **it has not yet been manually verified on a Windows machine**. Feedback welcome.

**Browser extension (optional, Chrome / Edge):** the public download package does not include the extension (it ships with the project source; load it via Developer Mode → "Load unpacked").


### Phone usage (iPhone / Android)

Two ways to use the phone side: **browser only** (works on iPhone and Android, nothing to install), or the optional **Android app** ("掌令 · PALM", APK distributed via GitHub Releases, not on any app store). Both connect to the same desktop core and can be switched at any time.

**Option 1 — Browser (iPhone & Android, no install)**
1. Connect the phone and computer to the same LAN (or use Tailscale).
2. Scan the QR code shown in the desktop "连接手机 / Connect phone" panel with the phone camera, open it in the browser and finish pairing (or enter the address and 6-digit code manually).
3. Use the browser menu "Add to Home Screen" or bookmark the page for quick access.
4. Notes: voice input in the browser needs an HTTPS address (Tailscale is recommended — see "Remote access"); with an unchanged computer address you can reopen the page directly, and a phone pairing expires after 2 hours of inactivity (scan again to re-pair).

**Option 2 — Android app (optional, direct APK install)**
1. Download `Android/掌令 · PALM_0.1.0_android.apk` (also attached to GitHub Releases). If Android warns about an untrusted / unknown source on first install, allow the installation (the APK is self-signed and not listed on any app store).
2. Open the app, tap "扫描电脑二维码添加 / Scan computer QR", and scan the QR code from the desktop "Connect phone" panel. Connected computers are remembered and listed for one-tap access; manual address + pairing code entry is also available.
3. On the same LAN, the app supports push-to-talk and continuous voice directly — no HTTPS or Tailscale required; for remote access outside the LAN, Tailscale is still recommended.
4. **Background alerts (optional toggle)**: turn on "后台提醒" on the app home screen and allow notifications; the app keeps a local connection to your computer in the background (with a low-priority persistent notification, no cloud push involved) and alerts you with sound when an associated session is waiting for confirmation — tap the notification to open that session.
5. **In-app update check**: on launch the app checks the latest Release of this repository and offers to download and install a newer APK (the first update needs permission to install unknown apps for PALM); you can also tap the version label at the top to check manually.
6. Android phones without the app need nothing extra: use Option 1 in the browser.

### Speech recognition model (optional, for voice input)

Speech recognition runs fully offline on your computer with the bundled-free open model (sherpa-onnx streaming zipformer small CTC zh int8, ~26 MB, from k2-fsa/sherpa-onnx):

1. Download `Models/掌令 · PALM_0.1.0_asr-model-zh.tar.gz` (also attached to GitHub Releases).
2. Extract it into the `models` folder of the PALM data directory: `~/.palm/models/` on macOS, `%USERPROFILE%\.palm\models\` on Windows (after extraction there should be `models/ctc/sherpa-onnx-streaming-zipformer-small-ctc-zh-int8-2025-04-01/`).
3. Restart PALM; "本机语音识别" under Settings should show ready (已就绪) and voice input works.
4. Without the model, text commands, confirmation cards and everything else still work.

### New task: terminal agents, desktop apps & DeepSeek Harness

In "开新任务 / New task", pick an associated entry:
- **Terminal agents** (Claude Code, Codex, CodeBuddy, …): starts a managed terminal session in the chosen location. Startup prompts such as "trust this folder" appear as a Chinese confirmation card — tap "信任此文件夹并继续" and PALM moves the cursor to Yes and presses Enter.
- **Desktop apps** (e.g. WorkBuddy desktop, ChatGPT, Doubao, Nezha — installed and associated): opens the app directly; once its window appears it shows up in "Running" and can be controlled (send, confirm, screenshot). This requires Accessibility and Screen Recording for PALM under Settings → Desktop app control (macOS may ask you to re-grant after an update/reinstall; the New task dialog shows a reminder). ChatGPT / Claude use exact adapters; Windsurf, Trae, Qoder, WorkBuddy, Nezha etc. use the generic desktop fallback; Doubao is a custom-drawn UI and uses a screenshot + keyboard fallback (focus it, simulate typing and Enter; conversation text cannot be read — use "Take a look" screenshot).
- **DeepSeek Harness**: its terminal mode is one-shot and requires a first prompt to start (the process and result are visible in the PALM terminal session). It has no interactive terminal UI; for the interactive experience, open its web UI in a browser and attach the page with the PALM browser extension.
- **WorkBuddy vs CodeBuddy**: the terminal CLI is `codebuddy` (entry "CodeBuddy（WorkBuddy 终端）"), while the desktop app is a separate entry "WorkBuddy（桌面端）" — they are associated and listed separately.

### Remote access when away from home (optional)

Nothing to configure on your local Wi-Fi: scan the QR code from the phone on the same network. To control your computer from outside (mobile data / office network), we recommend **Tailscale** (free personal plan):

1. Install Tailscale on the computer and sign in (`https://tailscale.com/download`).
2. Install Tailscale on the phone (App Store / Google Play via `https://tailscale.com/download`) and sign in with the **same account**.
3. Open the "连接手机 / Connect phone" panel and click "重新检测 / Recheck": once detected, the QR code automatically prefers the stable encrypted remote address (does not change with Wi-Fi or public IP; you can also run `tailscale serve 8788` on the computer to get an HTTPS address, which also enables the phone microphone).
4. Use that remote address from your phone anywhere, and add it to your home screen.

Tailscale only connects your own devices (encrypted peer-to-peer, encrypted relay fallback) — no server of ours is involved. Its control plane is outside mainland China and may be unreliable there; ZeroTier or similar mesh VPNs work the same way.

**Address changes:** the Connect-phone panel lists all live addresses (LAN IP, stable local name `hostname.local`, Tailscale remote address) and regenerates the QR code each time it is opened — no hard-coded IP.

### Notes & known limitations

- **Unsigned builds**: macOS blocks first launch unless you right-click → Open; Windows SmartScreen needs "More info → Run anyway".
- Desktop-app adapters follow each app's UI structure and can break when that app updates — failures are reported honestly ("input box not found, take a look") rather than faked. ChatGPT/Claude desktop were verified on the author's Mac; Cursor and the generic desktop fallback (Windsurf, Trae, Qoder, Cherry Studio, Chatbox, Kimi, Yuanbao, DeepSeek, Zed, Jan, LM Studio, Cline…) are "implemented, not yet verified on real devices"; Doubao desktop (custom-drawn UI) only supports typing + "Take a look" screenshots.
- Claude desktop is region-restricted by Anthropic in some countries.
- Desktop-app modes are currently read-only (switching not supported yet).
- Windows does not yet support taking over externally launched terminal sessions (managed sessions, web agents and desktop apps work); real-device verification of Windows takeover is pending a Windows machine.
- The Android app is built in CI like the Windows build and has not yet been verified item-by-item on a real Android device. Background alerts keep a low-priority persistent notification and use a small amount of battery; no cloud push is involved.
- Web-site adapters depend on those sites' DOM; when a site changes, PALM reports it instead of pretending.
- All data stays local in `~/.palm` (macOS) / `%USERPROFILE%\.palm` (Windows). No accounts, no cloud relay, no telemetry.

### Privacy

- No cloud relay, no account, no telemetry, no automatic uploads; zero outbound traffic at idle.
- Screen / page / desktop content is read and forwarded only on your own machine over your own LAN or Tailscale link.
- Every control action is written to a local audit log (30 days, exportable); devices can be revoked in Settings at any time.
