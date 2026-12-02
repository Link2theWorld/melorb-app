## Melorb 1.0.0 public beta 2 · 公开测试版 2 · 공개 베타 2

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

### English

The second public beta of Melorb: a free music workstation and live-streaming audio mixer for Windows 10 and 11 (x64), with AI agents over MCP. Website: https://link2theworld.github.io/melorb-app/en/

- **Files:** `Melorb-1.0.0-win64-setup.exe` (19.7 MB; installer, per user, no administrator rights; its window is in Chinese, English or Korean) and `Melorb-1.0.0-win64-portable.zip` (18.7 MB; unzip and run `melorb_host.exe`). Checksums are below and in `SHA256SUMS.txt`.
- **New:** an experimental singer track (a separate engine you install yourself, about 7 GB, NVIDIA graphics card, no voices included); a new look with an illustrated installer in three languages; reorderable processing chains; mixer right-click menu. 57 MCP tools and 48 edit operations.
- **Changed and removed:** noise suppression is min0ise only; SpeexDSP, RNNoise and Lethe (with ONNX Runtime) are gone.
- **Fixed:** 47 fixes from a bug hunt, paths with characters outside the system code page, a rare playback-position jump, a false error message after a Vibe change. See `CHANGELOG.md`.
- **Not code-signed.** Windows SmartScreen will probably warn: check the SHA-256 (`Get-FileHash` in PowerShell), then choose More info, then Run anyway.
- **Needs** the Microsoft Edge WebView2 Runtime (included in Windows 11). Windows N and KN need the Media Feature Pack.
- **Known limits:** nobody has listened critically to any output; not run by hand with a real MCP client; tested on one sound card; recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs unverified; the singer track is experimental, nobody has judged its sound good, and so far only Mandarin has been sung with a real voice. The README lists everything.

### 简体中文

Melorb 的第二个公开测试版：Windows 10 和 11（x64）上免费的音乐工作站和直播调音台，支持经 MCP 接入 AI agent。官网：https://link2theworld.github.io/melorb-app/

- **文件：**`Melorb-1.0.0-win64-setup.exe`（19.7 MB；安装包，按用户安装，不需要管理员权限，安装窗口有中文、英文和韩文）和 `Melorb-1.0.0-win64-portable.zip`（18.7 MB；解压后运行 `melorb_host.exe`）。校验值在下面，也在 `SHA256SUMS.txt` 里。
- **新增：**实验性的歌声轨（要自己另装引擎，约 7 GB，需要 NVIDIA 显卡，不带任何音色）；新面貌和带插画的三语安装程序；处理链可以拖动换顺序；混音页右键菜单。57 个 MCP 工具、48 种编辑操作。
- **改动和移除：**降噪只剩 min0ise；SpeexDSP、RNNoise 和 Lethe（连同 ONNX Runtime）都删了。
- **修复：**一轮找 bug 的 47 处修复、系统代码页没有的字出现在路径里的问题、偶发的播放位置跳动、改完 Vibe 后误弹的错误提示。详见 `CHANGELOG.md`。
- **没有代码签名。**Windows SmartScreen 多半会警告：先核对 SHA-256（PowerShell 的 `Get-FileHash`），再点“更多信息”，然后点“仍要运行”。
- **需要** Microsoft Edge WebView2 运行时（Windows 11 自带）。Windows N 和 KN 版要先装“媒体功能包”。
- **已知限制：**没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过；只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证；歌声轨是实验性质，没有人评价它的声音好，真实音色目前只唱过普通话。完整清单见 README。

### 한국어

Melorb의 두 번째 공개 베타입니다. Windows 10·11(x64)용 무료 음악 작업 도구이자 방송용 오디오 믹서이며, MCP로 AI 에이전트를 연결할 수 있습니다. 웹사이트: https://link2theworld.github.io/melorb-app/ko/

- **파일:** `Melorb-1.0.0-win64-setup.exe`(19.7 MB, 설치 파일, 사용자 단위, 관리자 권한 불필요, 설치 창은 중국어·영어·한국어)와 `Melorb-1.0.0-win64-portable.zip`(18.7 MB, 풀고 `melorb_host.exe` 실행). 체크섬은 아래와 `SHA256SUMS.txt`에 있습니다.
- **새로 생긴 것:** 실험 단계의 노래 트랙(따로 설치하는 엔진, 약 7 GB, NVIDIA 그래픽 카드 필요, 목소리는 들어 있지 않음), 새 모습과 일러스트가 들어간 3개 국어 설치 프로그램, 순서를 바꿀 수 있는 처리 체인, 믹싱 화면의 오른쪽 클릭 메뉴. MCP 도구 57개, 편집 작업 48가지.
- **바뀐 것과 제거된 것:** 노이즈 제거는 min0ise뿐이며 SpeexDSP, RNNoise, Lethe(와 ONNX Runtime)는 없어졌습니다.
- **고친 것:** 버그 사냥에서 47건, 시스템 코드 페이지에 없는 글자가 경로에 있을 때의 문제, 가끔 재생 위치가 튀던 문제, Vibe 변경 뒤 잘못 뜨던 오류 메시지. 자세한 내용은 `CHANGELOG.md`에 있습니다.
- **코드 서명이 없습니다.** Windows SmartScreen이 경고할 가능성이 높으니 SHA-256을 확인(PowerShell의 `Get-FileHash`)한 뒤 "추가 정보"와 "실행"을 선택하세요.
- **필요한 것:** Microsoft Edge WebView2 런타임(Windows 11에는 들어 있음). Windows N·KN은 미디어 기능 팩이 먼저 필요합니다.
- **알려진 한계:** 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 오디오 인터페이스 한 장에서만 테스트했습니다. 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 노래 트랙은 실험 단계이며 소리가 좋다고 평가된 적은 없고, 실제 목소리로 불러 본 것은 지금까지 중국어(표준어)뿐입니다. 전체 목록은 README에 있습니다.

### SHA-256

<!-- SHA256 -->
```
06aa7cd7a6c079fa4f233e0020d235d500d56243df5847934c80729bb7c36655  Melorb-1.0.0-win64-setup.exe
af6cc3e0573f0436cd196ce1bad6975382e31108515deae3f494d0e989f0d8a2  Melorb-1.0.0-win64-portable.zip
9320bef78b9564ae71d765f4895ef0adc0779ca9b957a5d2fc44f65c9dc18384  fluidsynth-source-melorb-1.0.0.zip
```

`fluidsynth-source-melorb-1.0.0.zip` is the FluidSynth source as used in Melorb (LGPL-2.1-or-later). · FluidSynth 的对应源码。 · Melorb에 쓰인 FluidSynth 소스입니다.

Melorb supports ASIO®. ASIO is a registered trademark of Steinberg Media Technologies GmbH.
