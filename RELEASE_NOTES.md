## Melorb 1.0.0 public beta 4 · 公开测试版 4 · 공개 베타 4

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

### English

The fourth public beta of Melorb, a security and fix release on beta 3: a free music workstation and live-streaming audio mixer for Windows 10 and 11 (x64), with AI agents over MCP. Website: https://link2theworld.github.io/melorb-app/en/

- **Files:** `Melorb-1.0.0-win64-setup.exe` (@@SETUP_MB@@ MB; installer, per user, no administrator rights; its window is in Chinese, English or Korean) and `Melorb-1.0.0-win64-portable.zip` (@@ZIP_MB@@ MB; unzip and run `melorb_host.exe`). Checksums are below and in `SHA256SUMS.txt`. The package no longer has a `ui` folder.
- **Security:** the programs are built with Windows exploit protections (Control Flow Guard, hardware shadow stacks in `melorb_mcp.exe`, no DLL search in the current folder or on PATH); the window's page is packed inside `melorb_host.exe` and runs under a Content-Security-Policy; the released `melorb_host.exe` no longer accepts development switches; the agent link checks every path before touching a file, refuses network and device paths, drops a client that does not authenticate within 5 seconds and keeps its connection file readable by you only; plugin values and the saved plugin list are bounded and checked; `tools\get-sounds.ps1` checks https on every redirect and the SHA-256 right before unpacking.
- **Changed:** the headless host that `melorb_mcp.exe` starts refuses a drive root, your user profile folder itself, `%APPDATA%` or `%LOCALAPPDATA%` themselves, Program Files, and the Windows and Startup folders as an agent work folder (`--work`, `--songs-dir`, `--recordings-dir`); use a folder made for the work, for example one inside Documents. Agents must name files by their long path (8.3 short names are refused).
- **Fixed:** twenty small window problems, among them cancelled gestures that still changed a comp, a song, an Automation lane or a mixer fader, a MIDI note stuck or cut short when two keyboards held it, and the computer keyboard not playing at its highest octave. See `CHANGELOG.md` for the full list; it also lists what beta 3 brought.
- **Not code-signed.** Windows SmartScreen will probably warn: check the SHA-256 (`Get-FileHash` in PowerShell), then choose More info, then Run anyway.
- **Needs** the Microsoft Edge WebView2 Runtime (included in Windows 11). Windows N and KN need the Media Feature Pack.
- **Known limits:** nobody has listened critically to any output; not run by hand with a real MCP client; tested on one sound card; recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs unverified; the singer track is experimental, nobody has judged its sound good, and so far only Mandarin has been sung with a real voice. The README lists everything.

### 简体中文

Melorb 的第四个公开测试版，在 beta 3 上做安全加固和修错误：Windows 10 和 11（x64）上免费的音乐工作站和直播调音台，支持经 MCP 接入 AI agent。官网：https://link2theworld.github.io/melorb-app/

- **文件：**`Melorb-1.0.0-win64-setup.exe`（@@SETUP_MB@@ MB；安装包，按用户安装，不需要管理员权限，安装窗口有中文、英文和韩文）和 `Melorb-1.0.0-win64-portable.zip`（@@ZIP_MB@@ MB；解压后运行 `melorb_host.exe`）。校验值在下面，也在 `SHA256SUMS.txt` 里。安装包里不再有 `ui` 文件夹。
- **安全：**程序按 Windows 的漏洞利用防护来构建（控制流防护，`melorb_mcp.exe` 的硬件影子栈，不再到当前文件夹或 PATH 里找 DLL）；窗口的页面打包在 `melorb_host.exe` 里，并在内容安全策略下运行；发布版的 `melorb_host.exe` 不再接受开发用的开关；agent 接入在碰任何文件之前先检查路径，直接拒绝网络路径和设备路径，5 秒内不做认证的客户端会被断开，连接文件只有你自己能读；插件的值和保存的插件列表都有限定并会检查；`tools\get-sounds.ps1` 每次重定向都检查 https，解包前一刻再核对 SHA-256。
- **变化：**由 `melorb_mcp.exe` 启动的无窗口宿主，不再接受磁盘根目录、你的用户个人文件夹本身、`%APPDATA%` 或 `%LOCALAPPDATA%` 本身、Program Files、Windows 文件夹和“启动”文件夹作为 agent 的工作文件夹（`--work`、`--songs-dir`、`--recordings-dir`）；请用专门为这项工作准备的文件夹，例如“文档”里的一个文件夹。agent 给文件命名时也必须用长路径（8.3 短文件名会被拒绝）。
- **修复：**窗口里二十处小问题，其中有：取消的手势仍然改动了合成轨、歌曲、自动化轨或调音台推子，两个键盘同时按住的 MIDI 音符卡住或被提前切断，电脑键盘在最高八度弹不出声。完整清单见 `CHANGELOG.md`，beta 3 带来了什么也写在那里。
- **没有代码签名。**Windows SmartScreen 多半会警告：先核对 SHA-256（PowerShell 的 `Get-FileHash`），再点“更多信息”，然后点“仍要运行”。
- **需要** Microsoft Edge WebView2 运行时（Windows 11 自带）。Windows N 和 KN 版要先装“媒体功能包”。
- **已知限制：**没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过；只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证；歌声轨是实验性质，没有人评价它的声音好，真实音色目前只唱过普通话。完整清单见 README。

### 한국어

Melorb의 네 번째 공개 베타입니다. 베타 3 위에 보안을 강화하고 버그를 고쳤습니다. Windows 10·11(x64)용 무료 음악 작업 도구이자 방송용 오디오 믹서이며, MCP로 AI 에이전트를 연결할 수 있습니다. 웹사이트: https://link2theworld.github.io/melorb-app/ko/

- **파일:** `Melorb-1.0.0-win64-setup.exe`(@@SETUP_MB@@ MB, 설치 파일, 사용자 단위, 관리자 권한 불필요, 설치 창은 중국어·영어·한국어)와 `Melorb-1.0.0-win64-portable.zip`(@@ZIP_MB@@ MB, 풀고 `melorb_host.exe` 실행). 체크섬은 아래와 `SHA256SUMS.txt`에 있습니다. 패키지에 더 이상 `ui` 폴더가 없습니다.
- **보안:** 프로그램을 Windows 익스플로잇 방어 기능을 켜고 빌드했습니다(Control Flow Guard, `melorb_mcp.exe`의 하드웨어 섀도 스택, 현재 폴더나 PATH에서 DLL을 찾지 않음). 창의 화면은 `melorb_host.exe` 안에 들어 있고 콘텐츠 보안 정책 아래에서 실행됩니다. 배포판 `melorb_host.exe`는 개발용 스위치를 더 이상 받지 않습니다. 에이전트 연결은 파일에 손대기 전에 경로를 확인하고, 네트워크 경로와 장치 경로를 거부하며, 5초 안에 인증하지 않는 클라이언트를 끊고, 연결 파일은 나만 읽을 수 있게 둡니다. 플러그인 값과 저장된 플러그인 목록은 크기를 제한하고 확인합니다. `tools\get-sounds.ps1`은 리디렉션마다 https를 확인하고 압축을 풀기 직전에 SHA-256을 확인합니다.
- **달라진 것:** `melorb_mcp.exe`가 시작하는 창 없는 호스트는 드라이브 루트, 사용자 프로필 폴더 자체, `%APPDATA%`와 `%LOCALAPPDATA%` 자체, Program Files, Windows 폴더와 시작 프로그램 폴더를 에이전트 작업 폴더(`--work`, `--songs-dir`, `--recordings-dir`)로 받지 않습니다. 작업용으로 만든 폴더(예: 문서 안의 폴더)를 쓰세요. 에이전트는 파일도 긴 경로로 지정해야 합니다(8.3 짧은 이름은 거부됩니다).
- **고친 것:** 창의 작은 문제 스무 가지입니다. 취소한 제스처가 컴프, 곡, 오토메이션 레인, 믹서 페이더를 바꾸던 문제, 두 키보드로 누른 MIDI 음이 걸리거나 끊기던 문제, 컴퓨터 키보드가 가장 높은 옥타브에서 연주되지 않던 문제 등이 있습니다. 전체 목록과 베타 3에서 달라진 점은 `CHANGELOG.md`에 있습니다.
- **코드 서명이 없습니다.** Windows SmartScreen이 경고할 가능성이 높으니 SHA-256을 확인(PowerShell의 `Get-FileHash`)한 뒤 "추가 정보"와 "실행"을 선택하세요.
- **필요한 것:** Microsoft Edge WebView2 런타임(Windows 11에는 들어 있음). Windows N·KN은 미디어 기능 팩이 먼저 필요합니다.
- **알려진 한계:** 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 오디오 인터페이스 한 장에서만 테스트했습니다. 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 노래 트랙은 실험 단계이며 소리가 좋다고 평가된 적은 없고, 실제 목소리로 불러 본 것은 지금까지 중국어(표준어)뿐입니다. 전체 목록은 README에 있습니다.

### SHA-256

<!-- SHA256 -->
```
@@SETUP_SHA256@@  Melorb-1.0.0-win64-setup.exe
@@ZIP_SHA256@@  Melorb-1.0.0-win64-portable.zip
@@FLUID_SHA256@@  fluidsynth-source-melorb-1.0.0.zip
```

`fluidsynth-source-melorb-1.0.0.zip` is the FluidSynth source as used in Melorb (LGPL-2.1-or-later). · FluidSynth 的对应源码。 · Melorb에 쓰인 FluidSynth 소스입니다.

Melorb supports ASIO®. ASIO is a registered trademark of Steinberg Media Technologies GmbH.
