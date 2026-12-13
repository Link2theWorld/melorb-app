## Melorb 1.0.0 public beta 8 (macOS) · 公开测试版 8（macOS） · 공개 베타 8(macOS)

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

### English

The eighth public beta of Melorb is the first macOS version: Melorb for Macs with Apple silicon (macOS 26 or later), with the same window, the same 57 MCP tools and the same command-line programs as on Windows. This release has only macOS files; Windows stays at public beta 7 (https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.7). Website: https://link2theworld.github.io/melorb-app/en/

- **Files:** `Melorb-1.0.0-macos-arm64.dmg` (23.1 MB; open it and drag Melorb into Applications) and `Melorb-1.0.0-macos-arm64.zip` (22.2 MB; the same app). Checksums are below and in `SHA256SUMS.txt`.
- **Signed and notarized.** Melorb.app and every program in it are signed with an Apple Developer ID (`Developer ID Application: YU SUHAO (H24RQWGPPP)`) with the hardened runtime, and notarized by Apple, with the ticket stapled to the app and the disk image, so macOS opens it without a warning. Check the SHA-256 with `shasum -a 256 Melorb-1.0.0-macos-arm64.dmg`; after installing, `spctl --assess --verbose=2 /Applications/Melorb.app` should print `accepted` and `source=Notarized Developer ID`.
- **What is in it:** the window app (the same pages as on Windows, in macOS's own WebKit), `melorb_mcp` for AI agents, `melorb_agent_host`, `melorb_backend`, and VST3 plugins in their own processes, all in `Melorb.app/Contents/MacOS`. Sound devices go through Core Audio. For an MCP client, the command is `/Applications/Melorb.app/Contents/MacOS/melorb_mcp`.
- **Also new compared with Windows beta 7:** 20 small fixes to the window pages (pointer capture, focus, stale results of cancelled actions), not yet in a Windows release. See `CHANGELOG.md`.
- **Needs** macOS 26 or later on Apple silicon. macOS asks for the microphone the first time a sound card input is opened; per-app capture needs "System Audio Recording Only" in System Settings, Privacy & Security, Screen & System Audio Recording.
- **Not on macOS:** the min0ise denoiser, ASIO® and WASAPI, and the install scripts for the sound libraries and the singer engine (put sound libraries into `~/Library/Application Support/Melorb/sounds` yourself).
- **Known limits:** checked with automated tests only. It has not been used with a real sound card, per-app capture has not been tried with real sound, and plugin editors have only been opened off screen. Everything in Windows beta 7's limits applies too. The README lists everything.

### 简体中文

Melorb 的第八个公开测试版是第一个 macOS 版：给 Apple 芯片 Mac（macOS 26 或更新）的 Melorb，窗口、57 个 MCP 工具和命令行程序都和 Windows 版相同。这次发布只有 macOS 的文件；Windows 仍是公开测试版 7（https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.7）。官网：https://link2theworld.github.io/melorb-app/

- **文件：**`Melorb-1.0.0-macos-arm64.dmg`（23.1 MB；打开后把 Melorb 拖进“应用程序”）和 `Melorb-1.0.0-macos-arm64.zip`（22.2 MB；同一个应用）。校验值在下面，也在 `SHA256SUMS.txt` 里。
- **已签名并经过公证。**Melorb.app 和里面的每个程序都用 Apple 的 Developer ID 签名（`Developer ID Application: YU SUHAO (H24RQWGPPP)`），开了 hardened runtime，并经过 Apple 公证，票据装订在应用和磁盘映像里，macOS 打开时不会拦。用 `shasum -a 256 Melorb-1.0.0-macos-arm64.dmg` 核对 SHA-256；装好以后，`spctl --assess --verbose=2 /Applications/Melorb.app` 应当显示 `accepted` 和 `source=Notarized Developer ID`。
- **里面有什么：**窗口程序（和 Windows 版同一套页面，在 macOS 自带的 WebKit 里运行）、给 AI agent 用的 `melorb_mcp`、`melorb_agent_host`、`melorb_backend`，以及在独立进程里运行的 VST3 插件，都在 `Melorb.app/Contents/MacOS` 里。声卡走 Core Audio。在 MCP 客户端里，命令填 `/Applications/Melorb.app/Contents/MacOS/melorb_mcp`。
- **比 Windows 测试版 7 多的：**窗口页面的 20 个小修复（指针捕获、焦点、取消的操作留下的过期结果），还没有进 Windows 的发布。见 `CHANGELOG.md`。
- **需要** Apple 芯片、macOS 26 或更新。第一次打开声卡输入时 macOS 会问是否允许使用麦克风；按应用捕获要在“系统设置 > 隐私与安全性 > 录屏与系统录音”里允许“仅系统录音”。
- **macOS 版没有的：**min0ise 降噪、ASIO® 和 WASAPI、音色库和歌声引擎的安装脚本（音色库请自己放进 `~/Library/Application Support/Melorb/sounds`）。
- **已知限制：**只经过自动测试。还没有接真声卡用过，按应用捕获没有用真实声音试过，插件编辑器只在屏幕外打开过。Windows 测试版 7 的已知限制也都适用。完整清单见 README。

### 한국어

Melorb의 여덟 번째 공개 베타는 첫 macOS 버전입니다. Apple 실리콘 Mac(macOS 26 이상)용 Melorb이며, 창, MCP 도구 57개, 명령줄 프로그램이 Windows 버전과 같습니다. 이번 릴리스에는 macOS 파일만 있고, Windows는 공개 베타 7 그대로입니다(https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.7). 웹사이트: https://link2theworld.github.io/melorb-app/ko/

- **파일:** `Melorb-1.0.0-macos-arm64.dmg`(23.1 MB, 열어서 Melorb를 "응용 프로그램"으로 끌어 놓기)와 `Melorb-1.0.0-macos-arm64.zip`(22.2 MB, 같은 앱). 체크섬은 아래와 `SHA256SUMS.txt`에 있습니다.
- **서명과 공증.** Melorb.app과 그 안의 모든 프로그램은 Apple Developer ID(`Developer ID Application: YU SUHAO (H24RQWGPPP)`)로 hardened runtime과 함께 서명했고, Apple의 공증을 받아 티켓을 앱과 디스크 이미지에 붙였으므로 macOS가 경고 없이 엽니다. `shasum -a 256 Melorb-1.0.0-macos-arm64.dmg`로 SHA-256을 확인하세요. 설치한 뒤 `spctl --assess --verbose=2 /Applications/Melorb.app`은 `accepted`와 `source=Notarized Developer ID`를 보여야 합니다.
- **들어 있는 것:** 창 프로그램(Windows와 같은 화면을 macOS 자체 WebKit에서 실행), AI 에이전트용 `melorb_mcp`, `melorb_agent_host`, `melorb_backend`, 그리고 별도 프로세스에서 도는 VST3 플러그인이 모두 `Melorb.app/Contents/MacOS`에 있습니다. 오디오 장치는 Core Audio를 씁니다. MCP 클라이언트에는 `/Applications/Melorb.app/Contents/MacOS/melorb_mcp`를 명령으로 넣으세요.
- **Windows 베타 7보다 새로운 것:** 창 화면의 작은 수정 20개(포인터 캡처, 포커스, 취소한 작업의 오래된 결과). 아직 Windows 릴리스에는 없습니다. `CHANGELOG.md`를 보세요.
- **필요한 것:** Apple 실리콘, macOS 26 이상. 오디오 인터페이스 입력을 처음 열 때 macOS가 마이크 권한을 묻습니다. 앱별 캡처에는 "시스템 설정 > 개인정보 보호 및 보안 > 화면 및 시스템 오디오 녹음"에서 "시스템 오디오 녹음만" 허용이 필요합니다.
- **macOS에 없는 것:** min0ise 노이즈 제거, ASIO®와 WASAPI, 음색 라이브러리와 노래 엔진 설치 스크립트(음색 라이브러리는 `~/Library/Application Support/Melorb/sounds`에 직접 넣으세요).
- **알려진 한계:** 자동 테스트로만 확인했습니다. 실제 오디오 인터페이스로는 아직 써 보지 않았고, 앱별 캡처는 실제 소리로 시험하지 않았으며, 플러그인 편집기는 화면 밖에서만 열어 봤습니다. Windows 베타 7의 알려진 한계도 모두 해당합니다. 전체 목록은 README에 있습니다.

### SHA-256

<!-- SHA256 -->
```
0f9176908b54c77514556a12e39558f4b9e9eabe60c66eef172ea256c01b921d  Melorb-1.0.0-macos-arm64.dmg
09afc41ba77b3674bffd06151614efa92d8d838f646a805a70289e0490b7b819  Melorb-1.0.0-macos-arm64.zip
2706978ef70f40f9566473176db98fdfb4b854534a8f7b1adb5849bcbfdc417d  fluidsynth-source-melorb-1.0.0.zip
```

`fluidsynth-source-melorb-1.0.0.zip` is the FluidSynth source as used in the macOS build (LGPL-2.1-or-later). · macOS 版所用的 FluidSynth 对应源码。 · macOS 빌드에 쓰인 FluidSynth 소스입니다.

Melorb supports ASIO®. ASIO is a registered trademark of Steinberg Media Technologies GmbH.
