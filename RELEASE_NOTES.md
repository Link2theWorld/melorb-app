## Melorb 1.0.0 public beta · 公开测试版 · 공개 베타

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

### English

The first public release of Melorb: a free music workstation and live-streaming audio mixer for Windows 10 and 11 (x64), with AI agents over MCP. Website: https://link2theworld.github.io/melorb-app/en/

- **Files:** `Melorb-1.0.0-win64-setup.exe` (installer, per user, no administrator rights) and `Melorb-1.0.0-win64-portable.zip` (unzip and run `melorb_host.exe`). Checksums are below and in `SHA256SUMS.txt`.
- **Not code-signed.** Windows SmartScreen will probably warn: check the SHA-256 (`Get-FileHash` in PowerShell), then choose More info, then Run anyway.
- **Needs** the Microsoft Edge WebView2 Runtime (included in Windows 11). Windows N and KN need the Media Feature Pack.
- **Known limits:** nobody has listened critically to any output; not run by hand with a real MCP client; tested on one sound card; recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs unverified. The README lists everything.

### 简体中文

Melorb 的第一个公开版本：Windows 10 和 11（x64）上免费的音乐工作站和直播调音台，支持经 MCP 接入 AI agent。官网：https://link2theworld.github.io/melorb-app/

- **文件：**`Melorb-1.0.0-win64-setup.exe`（安装包，按用户安装，不需要管理员权限）和 `Melorb-1.0.0-win64-portable.zip`（解压后运行 `melorb_host.exe`）。校验值在下面，也在 `SHA256SUMS.txt` 里。
- **没有代码签名。**Windows SmartScreen 多半会警告：先核对 SHA-256（PowerShell 的 `Get-FileHash`），再点“更多信息”，然后点“仍要运行”。
- **需要** Microsoft Edge WebView2 运行时（Windows 11 自带）。Windows N 和 KN 版要先装“媒体功能包”。
- **已知限制：**没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过；只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证。完整清单见 README。

### 한국어

Melorb의 첫 공개 버전입니다. Windows 10·11(x64)용 무료 음악 작업 도구이자 방송용 오디오 믹서이며, MCP로 AI 에이전트를 연결할 수 있습니다. 웹사이트: https://link2theworld.github.io/melorb-app/ko/

- **파일:** `Melorb-1.0.0-win64-setup.exe`(설치 파일, 사용자 단위, 관리자 권한 불필요)와 `Melorb-1.0.0-win64-portable.zip`(풀고 `melorb_host.exe` 실행). 체크섬은 아래와 `SHA256SUMS.txt`에 있습니다.
- **코드 서명이 없습니다.** Windows SmartScreen이 경고할 가능성이 높으니 SHA-256을 확인(PowerShell의 `Get-FileHash`)한 뒤 "추가 정보"와 "실행"을 선택하세요.
- **필요한 것:** Microsoft Edge WebView2 런타임(Windows 11에는 들어 있음). Windows N·KN은 미디어 기능 팩이 먼저 필요합니다.
- **알려진 한계:** 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 오디오 인터페이스 한 장에서만 테스트했습니다. 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 전체 목록은 README에 있습니다.

### SHA-256

```
6017dff84c082fd510533d319fe0221c95bc2841d9c4f91be16b163d2fcf97f9  Melorb-1.0.0-win64-setup.exe
6069737f8a3e9fd777c6d15254f4768a560dcabae8d0ec624a7b2e87487cf161  Melorb-1.0.0-win64-portable.zip
4853cc360859b5fe96c05c49b99c072a2238b9736b9e286bf2c501900abb3c23  fluidsynth-source-melorb-1.0.0.zip
```

`fluidsynth-source-melorb-1.0.0.zip` is the FluidSynth source as used in Melorb (LGPL-2.1-or-later). · FluidSynth 的对应源码。 · Melorb에 쓰인 FluidSynth 소스입니다.

Melorb supports ASIO®. ASIO is a registered trademark of Steinberg Media Technologies GmbH.
