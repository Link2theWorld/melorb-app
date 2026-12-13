[English](README.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko.md)

# Melorb 弥洛：免费 DAW、AI 编曲和直播调音台软件（Windows、macOS）

Melorb（弥洛）是 Windows 10 和 11 上（从公开测试版 8 起也有 Apple 芯片 Mac 的版本）免费的 DAW（音乐工作站）和直播调音台软件：能加载 VST3 插件，内置降噪，还带 MCP 服务器，所以支持 MCP 的 AI agent（如 Claude Code）可以和你一起编曲、混音。可以在窗口里播放、编辑、录制歌曲，也可以做直播混音：游戏、音乐、语音聊天接进来，一路混给 OBS，一路混给你的耳机。1.0.0 是公开测试版，Melorb 是闭源的免费软件。

官网：<https://link2theworld.github.io/melorb-app/> · [发布页](https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.7)

## 关键信息

| | |
|---|---|
| 是什么 | 免费的 DAW（音乐工作站）和直播调音台软件 |
| 版本 | 1.0.0，公开测试版 |
| 平台 | Windows 10 和 11，64 位（x64）；macOS 26 或更新，Apple 芯片（公开测试版 8 起） |
| 价格和许可 | 个人和商业用途都免费；闭源免费软件，版权归 YUSUHAO（Mint） |
| 账号 | 可选。赞助也是可选的：¥99 管一年，一次付清，不自动续费；换云同步、分享和 Vibe |
| 声卡驱动 | ASIO® 和 WASAPI |
| 插件和乐器 | VST3 效果和乐器，SFZ 和 SoundFont 乐器，16 种内置效果 |
| 降噪 | 内置 min0ise 人声降噪 |
| AI agent | MCP 服务器 `melorb_mcp.exe`，57 个工具，任何 MCP 客户端都能用 |
| 界面语言 | 中文、英文、韩文 |
| 自签名 | Windows 不信任这张证书，SmartScreen 会警告；请核对 SHA-256 和签名指纹（见下文） |

## 下载 Melorb（Windows）

- [Melorb-1.0.0-win64-setup.exe](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/Melorb-1.0.0-win64-setup.exe)：安装包，按用户安装，不需要管理员权限；安装窗口有中文、英文和韩文。
- [Melorb-1.0.0-win64-portable.zip](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/Melorb-1.0.0-win64-portable.zip)：免安装压缩包，解压后运行 `melorb_host.exe`。
- [SHA256SUMS.txt](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/SHA256SUMS.txt)：发布文件的 SHA-256。
- [全部版本](https://github.com/Link2theWorld/melorb-app/releases)

**公开测试版，自签名。** 文件用一张自签名证书签名（主题 `CN=Mint`，指纹 `E8860C3A3CD5D358318CFBC74806672D886CEC37`）。Windows 不信任它，所以 SmartScreen 仍会警告，发布者显示为未知。运行安装包或 `melorb_host.exe` 时，Windows SmartScreen 多半会弹出“Windows 已保护你的电脑”。如果文件是从发布页下载的、SHA-256 也对得上，就点**更多信息**，再点**仍要运行**。校验值只能说明文件完整、和发布页上的是同一个，说明不了是谁构建的。签名能说明文件是用上面指纹对应的密钥签的、签完后没有被改过；它不会让这把密钥变得可信。

先核对文件：在 PowerShell 里进到下载文件的文件夹，运行下面的命令，把结果和 `SHA256SUMS.txt` 里对应的那一行比较：

```powershell
Get-FileHash .\Melorb-1.0.0-win64-setup.exe -Algorithm SHA256
```

再核对签名：

```powershell
Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}
```

`Thumbprint` 必须是 `E8860C3A3CD5D358318CFBC74806672D886CEC37`，`Status` 预期是 `UnknownError`（Windows 不信任根证书）。如果是 `HashMismatch`（文件被改过）或 `NotSigned`（没有签名），不要运行。不要把这张证书导入“受信任的根证书”。

## 下载 Melorb（macOS）

从公开测试版 8 起有 macOS 版，给 Apple 芯片的 Mac，需要 macOS 26 或更新。它单独发布，只有 macOS 的文件，构建用的代码比 Windows 测试版 7 新（多了 20 个窗口页面的小修复）；Windows 仍是测试版 7。

- [Melorb-1.0.0-macos-arm64.dmg](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/Melorb-1.0.0-macos-arm64.dmg)：磁盘映像，打开后把 Melorb 拖进“应用程序”。
- [Melorb-1.0.0-macos-arm64.zip](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/Melorb-1.0.0-macos-arm64.zip)：同一个应用的压缩包。
- [SHA256SUMS.txt](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/SHA256SUMS.txt)：macOS 版发布文件的 SHA-256。
- [macOS 版发布页](https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.8)

**已签名并经过公证。**Melorb.app 和里面的每个程序都用 Apple 的 Developer ID 签名（`Developer ID Application: YU SUHAO (H24RQWGPPP)`），并经过 Apple 公证，macOS 打开时不会拦。在“终端”里把哈希和 macOS 版发布页里 `SHA256SUMS.txt` 的对应一行比对，装好以后再检查应用：

```sh
shasum -a 256 Melorb-1.0.0-macos-arm64.dmg
spctl --assess --verbose=2 /Applications/Melorb.app
```

`spctl` 应当显示 `accepted` 和 `source=Notarized Developer ID`。

## 系统要求

- Windows 10 或 11，64 位（x64）。
- 窗口需要 Microsoft Edge WebView2 运行时：Windows 11 自带；Windows 10 上缺了，安装程序会提示，但不会替你下载。
- Windows N 和 KN 版要先装“媒体功能包”。
- 按应用捕获声音需要 Windows 11，或 Windows 10 build 20348 及以上。

- macOS：macOS 26 或更新，Apple 芯片（M1 及以后）的 Mac；没有 Intel Mac 的版本。第一次打开声卡输入时 macOS 会问是否允许使用麦克风。按应用捕获要在“系统设置 > 隐私与安全性 > 录屏与系统录音”里允许“仅系统录音”。

## 截图

![Melorb 编曲页的 DAW 外观：走带条、录音和 MIDI 控件、时间线上的五条轨、AI 改动记录和设备链](assets/daw-zh.webp)

![Melorb 混音页：蓝色的 Stream 泡泡和粉色的 Monitor 泡泡，里面有游戏、音乐、语音和麦克风音源](assets/mix-zh.webp)

两张图都是界面在浏览器预览里的演示数据：播放是模拟的，数字是编的。

## Melorb 能做什么

**直播机架**
- 两个输出泡泡：Stream 是观众听到的，Monitor 是你自己听的。8 个音源、4 个输出，每个音源在每个输出里有自己的效果链。
- 用 Windows 的进程回环，按应用捕获游戏、音乐和语音聊天。
- 每个输出独立闪避，VocalFlex（一个二维控制球调均衡、话放染色、压缩和去齿音），一键优化人声，F9 存下最近 180 秒回溯。
- 降噪：内置 min0ise 人声降噪（自身不加延迟，报告 0 ms；支持 44.1 和 48 kHz，其他采样率下不做降噪）。
- 简单模式：竖屏窗口，麦克风、伴奏、音效三路。

**做歌、编曲、录音**
- 实时播放歌曲，在时间线上编辑音符和片段，把声卡输入和 MIDI 键盘录进去：有预备拍、节拍器、插入范围、循环录音和合成（comp）。
- 五个起步模板，不装音色包也能用；装了声音库，还有 SFZ、SoundFont 和 VST3 乐器。
- 导入标准 MIDI、WAV、FLAC、MP3；导出 WAV 或 FLAC，并按目标响度收尾。
- 实验性的歌声轨：在每个音符上写歌词，由一个单独的引擎用普通话、粤语或英语唱出来。引擎要你自己运行 `tools\singer\install.ps1` 安装（约 7 GB，需要 NVIDIA 显卡和 64 位 Python 3.12），Melorb 不带任何音色：音色要用你有权使用的人声录音来做。还没有人评价它的声音好。

**混音和效果**
- 16 种内置效果（门限、压缩、均衡、去齿音、人声推子、混响、延迟、合唱、响度最大化、电子管饱和、24 段 ProEQ、真峰值限制器、多段压缩、立体声工具、瞬态塑形、线性相位均衡），外加 VST3 效果，每个插件在自己的进程里运行。
- 侧链、总线与发送、自动化、带响度报告的离线渲染、分析和母带处理工具。

**经 MCP 接入 AI agent**
- `melorb_mcp.exe` 提供 57 个 MCP 工具。agent 建歌、用文本写音符、选乐器、挂效果、渲染、分析、录音；一批最多 48 种编辑操作整批生效或整批不生效，能撤销。
- agent 只能碰你放行的文件夹，不能改声卡，也不能覆盖文件，做了什么窗口里都看得到。Melorb 没有文生音乐模型：agent 用的是和人一样的工具。

**账号、赞助和云同步（可选）**
- 账号是可选的：可以用我们的云服务器同步您的设置。不登录时，beta 6 以前就有的功能照常用（Vibe 除外，见下），Melorb 自己也不发任何网络请求（可选的声音库只在你点了安装时才下载）。用邮箱收一个验证码就能注册，密码可以再设；没有第三方登录。
- 赞助我们：¥99 管一年，在 Melorb 里用微信支付扫码，一次付清，不会自动续费。赞助者可以在自己的电脑之间同步调音台场景和少数偏好；每个场景最多留 30 个早先的版本，保存 30 天；删掉的场景 30 天内能找回；用分享码把一个调音台场景发给别人，码绑定第一个收下它的账号；还能用 Vibe 调音：说一句“麦克风温暖一点”，Melorb 替你调。
- 不上传任何声音：录音、回溯音频、歌曲工程、音色和人声文件都不上传。一年到期以后，这台电脑上的一切都不变，云上的那份变成只读。
- **beta 6 里 Vibe 变了。**它原来免费，也不用联网。从 beta 6 起，它需要登录赞助者账号并联网，因为你说的那一句话要在 Melorb 的服务器上匹配，服务器不保存这句话。

**声卡、多设备声卡和 ASIO®**
- 在设备页选 ASIO® 或 WASAPI。ASIO 延迟最低；WASAPI 可以和别的软件共用声卡。
- WASAPI 模式下，Melorb 把同一张卡的所有 Windows 设备合成一张卡用，还能再加别的卡的设备（最多 8 个）。在测试机上，附加输出多约 43 到 47 ms，附加输入多约 33 ms，虚拟设备多约 45 到 55 ms：这不是低延迟的路。

![ASIO Compatible 标志](assets/asio-compatible.png)

ASIO is a registered trademark of Steinberg Media Technologies GmbH.（ASIO 是 Steinberg Media Technologies GmbH 的注册商标。）VST 是 Steinberg Media Technologies GmbH 的商标。

## 快速开始

1. 安装 Melorb（或解压免安装压缩包），从开始菜单（或 `melorb_host.exe`）启动。第一次运行会让你选界面语言：中文、English 或 한국어。Mac 上把 Melorb.app 拖进“应用程序”再打开。
2. 打开**设置**，再打开**声音设备**，选你的声卡。窗口会用红绿灯告诉你耳机里听自己快不快。
3. 要让 AI agent 接入，看下一节。
4. 可选：给 SFZ 和 SoundFont 乐器装声音库，自己运行 `powershell -ExecutionPolicy Bypass -File tools\get-sounds.ps1`（15 个库，约 336.5 MiB，许可是 CC0、CC BY 和 MIT）。Melorb 本身不下载任何东西。这个脚本只能在 Windows 上用；Mac 上请自己把声音库放进 `~/Library/Application Support/Melorb/sounds`。

## 把 AI agent 接到 Melorb（MCP 服务器）

`melorb_mcp.exe` 和 `melorb_host.exe` 在同一个文件夹，是 Melorb 的 MCP 服务器。在你的 MCP 客户端（比如 Claude Code）里登记它。这一步由你自己做，Melorb 不会改任何客户端的配置：

```json
{ "mcpServers": { "melorb": { "command": "C:\\path\\to\\melorb_mcp.exe", "args": ["--work", "D:\\audio"] } } }
```

`--work` 是 agent 能用的文件夹，可以写多个。要让 agent 调直播机架或录音，用 `melorb_host.exe --agent` 启动窗口。接入后，agent 通过这 57 个工具建歌、用文本写音符、挂效果、渲染、分析、录音；做了什么窗口里都看得到，也能撤销。

Mac 上的服务器是 `/Applications/Melorb.app/Contents/MacOS/melorb_mcp`（填作 `command`），带 agent 连接的窗口用 `/Applications/Melorb.app/Contents/MacOS/Melorb --agent` 启动。

## 现在的状态和已知限制

这是公开测试版。以下是 2026-12-03 的情况：

- Vibe 变了：从 beta 6 起它需要登录赞助者账号并联网（到 beta 5 为止它免费，也不用联网）。
- 账号的服务条款和隐私说明还是草稿，不是定稿。
- 没有人认真听过任何输出：处理器、乐器、模板、母带处理、录音、降噪都没有。
- 还没有在真实的 MCP 客户端里手动跑过，只有脚本和模拟客户端连过。
- 真实声卡的测试只用了一张声卡（Antelope Zen Quadro，ASIO 和 WASAPI）和虚拟声卡线。物理话筒、长时间运行、别的声卡、声学往返延迟都没有测。
- 录音的落点和延迟补偿没有验证（运行时声卡输入是数字静音）。没有试过硬件 MIDI 键盘；歌里真实的第三方 VST3 乐器从没跑过。
- 多设备声卡只在一台机器、48 kHz 下测过。拔插声卡、别的采样率、附加设备出故障都没验证。
- min0ise 在测试集和一张声卡上量过，没听过；多个音源、64 帧缓冲和 96 kHz 都没测。
- 歌声轨是实验性质：需要另装的可选引擎和你自己有权使用的人声录音，不带任何音色。没有人评价它的声音好，目前唯一的评价是不好。到目前为止，真实音色只唱过普通话，英语只短暂试过，粤语从来没唱过。用 `melorb_mcp.exe` 开始的渲染或演唱任务属于那个进程，所以每次调用都新起一个进程的客户端查不到它的进度。
- 已知限制：歌里有插件时，边播边改会切断正在响的音符和混响尾音；起播会晚约 0.1 秒；节拍器没有音量。
- macOS 版（公开测试版 8）只经过自动测试：还没有接真声卡用过，按应用捕获没有用真实声音试过，插件编辑器只在屏幕外打开过。它没有 min0ise 降噪，也没有 ASIO；音色和歌声引擎的安装脚本只有 Windows 版。
- 这个版本没有：文生音乐（设计选择）、音高修正、多轨对齐、卷积混响、MP3 和 Opus 导出。默认声音库里没有音乐会三角钢琴、Rhodes、合唱、原声贝斯和钢弦吉他。

## 常见问题

- **免费吗？** 免费下载、免费使用，个人和商业用途都可以。另有自愿的赞助：¥99 管一年，一次付清，不自动续费，换云同步、分享和 Vibe 调音（见上面）。
- **要有账号吗？** 不用。不登录时，beta 6 以前就有的功能照常用，Melorb 自己也不发任何网络请求，Vibe 除外。账号用邮箱验证码注册，也可以再设一个密码。
- **为什么 Vibe 现在要登录？** Vibe 到 beta 5 为止是免费的，也不用联网。从 beta 6 起，它需要登录赞助者账号并联网，因为你说的那一句话要在 Melorb 的服务器上匹配。服务器不保存这句话。
- **能放心运行吗？** 文件是自签名的（指纹 `E8860C3A3CD5D358318CFBC74806672D886CEC37`），Windows 不信任它，所以 SmartScreen 会警告。请只从本仓库的发布页下载，并按上面的方法核对 SHA-256。
- **哪些 AI 客户端能接入？** 任何支持 MCP 的客户端都能登记 `melorb_mcp.exe`，文档里点名的是 Claude Code 和 Antigravity。还没有人在真实客户端里手动跑过。
- **能同时用一个声卡接口的好几路输出吗？** 能，在 WASAPI 模式下（见上面的多设备声卡）。要低延迟请用 ASIO。
- **Melorb 是 VST3 宿主吗？** 是。它能加载 VST3 效果和乐器，每个插件在自己的进程里运行。
- **能当 OBS 直播的调音台用吗？** Melorb 最初就是直播混音软件：把游戏、音乐、语音按应用接进来，混好后送给 OBS，同时在耳机里听自己。
- **能降噪、去掉背景噪音吗？** 能：内置 min0ise 人声降噪，支持 44.1 和 48 kHz。还没有人认真听过它的效果（见上面的限制）。
- **能一句话生成整首歌吗？** 不能，这是设计选择。agent 用你看得见、能撤销的工具一步一步来。
- **有 macOS 版吗？** 有，从公开测试版 8 起，给 Apple 芯片、macOS 26 或更新的 Mac（见“下载 Melorb（macOS）”）。它用 Core Audio，没有 min0ise 降噪，也没有 ASIO。

更多问题见官网：<https://link2theworld.github.io/melorb-app/#faq>。

## 反馈

请在本仓库提 issue：<https://github.com/Link2theWorld/melorb-app/issues/new/choose>。请写上你的 Windows 或 macOS 版本、声卡、用的是 WASAPI 还是 ASIO，以及 Melorb 文件夹里 `VERSION.txt` 的内容（Mac 上写明是公开测试版 8）。

## 引用 Melorb

建议的引用写法：Melorb（弥洛），1.0.0 公开测试版，作者 YUSUHAO（Mint）。<https://link2theworld.github.io/melorb-app/>（更新于 2026-12-03）。GitHub 的“Cite this repository”按钮用的是 `CITATION.cff`。给 AI 助手看的材料：官网有一份简短的事实清单 <https://link2theworld.github.io/melorb-app/llms.txt>，和一份中英韩三语的完整清单 <https://link2theworld.github.io/melorb-app/llms-full.txt>。

## 许可

Melorb 是闭源的免费软件，版权归 YUSUHAO（Mint）所有。个人和商业用途都可以按它的最终用户许可免费使用（发布文件和本仓库里的 `LICENSE` 文件），许可不允许修改、反编译、逆向或再分发。第三方组件各有自己的许可，见 `THIRD-PARTY-NOTICES.md`。FluidSynth 按 LGPL-2.1-or-later 以可替换的 `libfluidsynth-3.dll` 提供，Melorb 所用的那份源代码作为 `fluidsynth-source-melorb-1.0.0.zip` 附在发布页上，也可以按 `LICENSE` 第四条向作者索取。
