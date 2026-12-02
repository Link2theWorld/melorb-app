## Melorb 1.0.0 public beta 3 · 公开测试版 3 · 공개 베타 3

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

### English

The third public beta of Melorb, a small fix release on beta 2: a free music workstation and live-streaming audio mixer for Windows 10 and 11 (x64), with AI agents over MCP. Website: https://link2theworld.github.io/melorb-app/en/

- **Files:** `Melorb-1.0.0-win64-setup.exe` (19.7 MB; installer, per user, no administrator rights; its window is in Chinese, English or Korean) and `Melorb-1.0.0-win64-portable.zip` (18.7 MB; unzip and run `melorb_host.exe`). Checksums are below and in `SHA256SUMS.txt`.
- **Fixed:** pasting lyrics on a singer track (punctuation after an explicit pronunciation), the agent activity log (Stream and Monitor sends shown as one), the length of very long songs (stopped at 20,000 bars), and a 1 MiB CRLF request line refused by the singer engine. See `CHANGELOG.md`; it also lists what beta 2 brought.
- **Not code-signed.** Windows SmartScreen will probably warn: check the SHA-256 (`Get-FileHash` in PowerShell), then choose More info, then Run anyway.
- **Needs** the Microsoft Edge WebView2 Runtime (included in Windows 11). Windows N and KN need the Media Feature Pack.
- **Known limits:** nobody has listened critically to any output; not run by hand with a real MCP client; tested on one sound card; recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs unverified; the singer track is experimental, nobody has judged its sound good, and so far only Mandarin has been sung with a real voice. The README lists everything.

### 简体中文

Melorb 的第三个公开测试版，在 beta 2 上只修错误：Windows 10 和 11（x64）上免费的音乐工作站和直播调音台，支持经 MCP 接入 AI agent。官网：https://link2theworld.github.io/melorb-app/

- **文件：**`Melorb-1.0.0-win64-setup.exe`（19.7 MB；安装包，按用户安装，不需要管理员权限，安装窗口有中文、英文和韩文）和 `Melorb-1.0.0-win64-portable.zip`（18.7 MB；解压后运行 `melorb_host.exe`）。校验值在下面，也在 `SHA256SUMS.txt` 里。
- **修复：**在歌声轨上粘贴歌词（读音后面的标点）、代理活动记录（Stream 和 Monitor 的发送量显示成一条）、很长的歌的长度（停在 20,000 小节）、歌声引擎拒绝 1 MiB 且以 CRLF 结尾的请求行。详见 `CHANGELOG.md`，beta 2 带来了什么也写在那里。
- **没有代码签名。**Windows SmartScreen 多半会警告：先核对 SHA-256（PowerShell 的 `Get-FileHash`），再点“更多信息”，然后点“仍要运行”。
- **需要** Microsoft Edge WebView2 运行时（Windows 11 自带）。Windows N 和 KN 版要先装“媒体功能包”。
- **已知限制：**没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过；只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证；歌声轨是实验性质，没有人评价它的声音好，真实音色目前只唱过普通话。完整清单见 README。

### 한국어

Melorb의 세 번째 공개 베타입니다. 베타 2 위에 버그만 고쳤습니다. Windows 10·11(x64)용 무료 음악 작업 도구이자 방송용 오디오 믹서이며, MCP로 AI 에이전트를 연결할 수 있습니다. 웹사이트: https://link2theworld.github.io/melorb-app/ko/

- **파일:** `Melorb-1.0.0-win64-setup.exe`(19.7 MB, 설치 파일, 사용자 단위, 관리자 권한 불필요, 설치 창은 중국어·영어·한국어)와 `Melorb-1.0.0-win64-portable.zip`(18.7 MB, 풀고 `melorb_host.exe` 실행). 체크섬은 아래와 `SHA256SUMS.txt`에 있습니다.
- **고친 것:** 노래 트랙에 가사 붙여넣기(발음 뒤의 문장 부호), 에이전트 활동 기록(Stream과 Monitor 센드가 하나로 표시됨), 아주 긴 곡의 길이(20,000마디에서 멈춤), 노래 엔진이 1 MiB CRLF 요청 줄을 거부하던 문제. 자세한 내용과 베타 2에서 달라진 점은 `CHANGELOG.md`에 있습니다.
- **코드 서명이 없습니다.** Windows SmartScreen이 경고할 가능성이 높으니 SHA-256을 확인(PowerShell의 `Get-FileHash`)한 뒤 "추가 정보"와 "실행"을 선택하세요.
- **필요한 것:** Microsoft Edge WebView2 런타임(Windows 11에는 들어 있음). Windows N·KN은 미디어 기능 팩이 먼저 필요합니다.
- **알려진 한계:** 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 오디오 인터페이스 한 장에서만 테스트했습니다. 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 노래 트랙은 실험 단계이며 소리가 좋다고 평가된 적은 없고, 실제 목소리로 불러 본 것은 지금까지 중국어(표준어)뿐입니다. 전체 목록은 README에 있습니다.

### SHA-256

<!-- SHA256 -->
```
51ed6524270547d90ed4dcd7651cef542a19dca34f4357af2659a270fcf8dd66  Melorb-1.0.0-win64-setup.exe
aa4aa6d41881a30823ec32e50a73e37c4c034b8e8d494c4fb00c00741ca524c2  Melorb-1.0.0-win64-portable.zip
148729bc8511e9a727ee3082a1e42ac1005a18d8cb908d8a4ab1652bb0806331  fluidsynth-source-melorb-1.0.0.zip
```

`fluidsynth-source-melorb-1.0.0.zip` is the FluidSynth source as used in Melorb (LGPL-2.1-or-later). · FluidSynth 的对应源码。 · Melorb에 쓰인 FluidSynth 소스입니다.

Melorb supports ASIO®. ASIO is a registered trademark of Steinberg Media Technologies GmbH.
