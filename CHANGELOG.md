# Changelog

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

## 1.0.0 public beta 3 (2026-12-02)

### English

The third public beta of Melorb (tag `v1.0.0-beta.3`, a pre-release): a small fix release on top of beta 2. Same file names; nothing new and nothing removed.

Fixed:
- Pasting lyrics on a singer track: punctuation right after an explicit pronunciation (as in `行:xing2」` or `好:hao3.`) was taken as part of the pronunciation, and a `~` after one stuck to the next word.
- Agent activity log: when one batch changed a source's send to both Stream and Monitor, the two were shown as one (the later replaced the earlier), and the detail line was cut after 8 fields.
- Very long songs: the shown length and bar count stopped at the ruler's 20,000-bar drawing limit; bar selection and bar snapping no longer depend on that limit.
- Singer engine protocol (the Python package in `tools\singer`): a request line of exactly 1 MiB ending in CRLF was refused.

Everything else, including the known limits, is as in beta 2.

### 简体中文

Melorb 的第三个公开测试版（标签 `v1.0.0-beta.3`，预发布）：在 beta 2 上只修错误的小版本。文件名不变，没有新增，也没有移除。

修复：
- 在歌声轨上粘贴歌词：明确写出的读音后面紧跟的标点（比如 `行:xing2」` 或 `好:hao3.`）被当成了读音的一部分，读音后面的 `~` 会粘到下一个字上。
- 代理活动记录：同一批改动把一个音源送往 Stream 和 Monitor 的发送量都改了时，两条显示成一条（后一条盖掉前一条），详情行在 8 个字段后被截断。
- 很长的歌：显示的长度和小节数停在小节尺 20,000 小节的绘制上限；现在选小节和对齐小节不再受这个上限影响。
- 歌声引擎的协议（`tools\singer` 里的 Python 包）：恰好 1 MiB 且以 CRLF 结尾的请求行被拒绝。

其余一切，包括已知限制，都和 beta 2 一样。

### 한국어

Melorb의 세 번째 공개 베타입니다(태그 `v1.0.0-beta.3`, 사전 릴리스). 베타 2 위에 버그만 고친 작은 릴리스입니다. 파일 이름은 같고, 새로 생긴 것도 없어진 것도 없습니다.

고친 것:
- 노래 트랙에 가사 붙여넣기: 명시한 발음 바로 뒤의 문장 부호(예: `行:xing2」`, `好:hao3.`)가 발음의 일부로 처리되었고, 발음 뒤의 `~`가 다음 글자에 붙었습니다.
- 에이전트 활동 기록: 한 묶음에서 소스의 Stream과 Monitor 센드를 모두 바꾸면 둘이 하나로 표시되었고(나중 것이 앞의 것을 덮어씀), 자세히 보기 줄이 8개 항목에서 잘렸습니다.
- 아주 긴 곡: 표시되는 길이와 마디 수가 눈금자의 20,000마디 그리기 한도에서 멈췄습니다. 이제 마디 선택과 마디 맞춤은 이 한도와 상관없습니다.
- 노래 엔진 프로토콜(`tools\singer`의 Python 패키지): 정확히 1 MiB이고 CRLF로 끝나는 요청 줄이 거부되었습니다.

그 밖의 모든 것은 알려진 한계를 포함해 베타 2와 같습니다.

## 1.0.0 public beta 2 (2026-12-02)

### English

The second public beta of Melorb (tag `v1.0.0-beta.2`, a pre-release). Same file names as the first beta; the installer and the program were rebuilt.

New:
- An experimental singer track: write a lyric on each note and a separate engine sings it in Mandarin, Cantonese or English. The engine is optional and not in the package: you install it yourself with `tools\singer\install.ps1` (about 7 GB, an NVIDIA graphics card and 64-bit Python 3.12). No voices are included; you make one from a recording of a voice you have the right to use. Three new MCP tools (57 in total) and two new edit operations (`set_lyrics`, `set_clip`; 48 in total).
- A new look for the program: its own title bar instead of the Windows one, a Melorb logo and icon on every program file, and an illustrated installer ("Melorb Setup") in Chinese, English and Korean (the first beta's installer was English only). Installing over an older version removes the files that version left behind, and it never closes a running Melorb for you.
- The processing chain of each source can be reordered by dragging; one-click voice tuning first measures your noise floor and your speaking level.
- Mixer: a right-click menu on orbs (duplicate, also send to another output, remove from this output, delete), deleting can be undone, and "Add sound" lists the real inputs of your sound card.
- Interface text was shortened and made consistent in all three languages, and the first-run guide skips the language page when Windows is already in one of them.
- The website has an intro film.

Changed:
- Noise suppression is min0ise only. If min0ise cannot run (other sample rates, missing file) no noise reduction runs and the window says so. Racks saved with a removed engine open on min0ise.

Fixed:
- Paths with characters outside the Windows system code page (for example on a non-Chinese Windows) broke the singer cache and `melorb_mcp.exe`; the argument quoting in `tools\get-sounds.ps1` was corrected too.
- A round of 47 fixes from a bug hunt, among them: a MIDI note-off arriving in the same batch as its note-on left the note stuck; closing the window while recording lost the take, which is now saved; turning off the loop during playback stopped the song early; a plain click on a mixer fader could change the volume; ProEQ edits were applied twice with the engine connected; one broken saved copy made the whole saved rack unreadable; an unreadable settings file was overwritten by defaults on the next save and is now kept as `.bad`; a FLAC file with an ID3 tag was refused; moving several clips or notes to a boundary squashed their spacing.
- The reported playback position could briefly jump when the player was held up.
- The Vibe box no longer shows "this setting did not take effect" after a change that did take effect.
- Four interface problems: log lines in English on the Chinese interface, the side-chain note covering the card title, lyrics fixed at one size, and the automation lane scale fixed at -60 to +12 dB.

Removed:
- SpeexDSP and RNNoise noise suppression, and the automatic fall-back between them under load.
- Lethe noise suppression and the ONNX Runtime it needed (both were in the package of the first beta). These four components are no longer in the package or in its notices.

Known limits: as before, nobody has listened critically to any output, it has not been run by hand with a real MCP client (only scripts and simulated clients), real-hardware tests used one sound card only, and recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs are unverified. The singer track is experimental: it needs the optional engine and your own recording of a voice you may use, and nobody has judged its sound good (the only verdict so far was unfavourable). So far only Mandarin has been sung with a real voice, English only briefly, and Cantonese never. A render or sing job started through `melorb_mcp.exe` belongs to that process, so a client that starts a new process for every call cannot see its progress. The files are still not code-signed. There is no text-to-music, pitch correction, MP3 or Opus export, or macOS version. See the README for the full list.

ASIO® is supported. ASIO is a registered trademark of Steinberg Media Technologies GmbH.

### 简体中文

Melorb 的第二个公开测试版（标签 `v1.0.0-beta.2`，预发布）。文件名和第一个测试版相同，安装包和程序都重新构建过。

新增：
- 实验性的歌声轨：在每个音符上写歌词，由一个单独的引擎用普通话、粤语或英语唱出来。引擎是可选的，不在安装包里：你自己运行 `tools\singer\install.ps1` 安装（约 7 GB，需要 NVIDIA 显卡和 64 位 Python 3.12）。不带任何音色，音色要用你有权使用的人声录音来做。新增 3 个 MCP 工具（共 57 个）和 2 种编辑操作（`set_lyrics`、`set_clip`，共 48 种）。
- 程序换了新面貌：用自己的标题栏代替 Windows 的，所有程序文件都有 Melorb 标志和图标，安装程序（“Melorb Setup”）带插画，有中文、英文和韩文（第一个测试版的安装程序只有英文）。覆盖安装旧版本时会清掉旧版留下的文件，也不会替你关掉正在运行的 Melorb。
- 每个音源的处理链可以拖动换顺序；一键调音会先测你的底噪和说话电平。
- 混音页：泡泡右键菜单（复制、也送到别的输出、从这个输出拿出来、删除），删除可以撤销，“添加声音”列出声卡真实的输入。
- 界面文字缩短、三种语言用词统一；系统语言已经是其中一种时，首次引导跳过语言页。
- 官网有了介绍片。

改动：
- 降噪只剩 min0ise。min0ise 跑不了时（别的采样率、文件缺失）不做降噪，窗口会说明。存档里用过已删除引擎的，打开时改用 min0ise。

修复：
- 路径里有系统代码页没有的字（比如非中文的 Windows）时，歌声缓存和 `melorb_mcp.exe` 会出错；`tools\get-sounds.ps1` 的参数引号也改对了。
- 一轮找 bug 修了 47 处，其中有：同一批里先到的 MIDI 松开把音符卡住；录音时关窗口丢掉整段录音（现在会保存）；播放中关循环歌会提前停；单击一下混音台推子就可能改掉音量；连着引擎时 ProEQ 的编辑被执行两遍；存档里一个坏掉的分身让整份存档读不出来；读不了的设置文件在下次保存时被默认值盖掉（现在留成 `.bad`）；带 ID3 标签的 FLAC 被拒绝；把多个片段或音符往边界挪时间距被压扁。
- 播放器被拖慢时，上报的播放位置可能短暂跳一下。
- Vibe 输入框在改动已生效时，不再弹“这项设置没有生效”。
- 四处界面问题：中文界面里的记录小字是英文、侧链说明盖住卡片标题、歌词字号固定、自动化泳道刻度固定为 -60 到 +12 dB。

移除：
- SpeexDSP 和 RNNoise 降噪，以及它们在过载时互相替换的自动降级。
- Lethe 降噪和它需要的 ONNX Runtime（第一个测试版的安装包里都带着）。这四项不再出现在安装包和它的许可声明里。

已知限制：和之前一样，没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过（只有脚本和模拟客户端）；真实硬件只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证。歌声轨是实验性质：需要另装的可选引擎和你自己有权使用的人声录音，没有人评价它的声音好（目前唯一的评价是不好）。到目前为止，真实音色只唱过普通话，英语只短暂试过，粤语从来没唱过。用 `melorb_mcp.exe` 开始的渲染或演唱任务属于那个进程，所以每次调用都新起一个进程的客户端看不到它的进度。文件仍然没有代码签名。没有文生音乐、音高修正、MP3 和 Opus 导出，也没有 macOS 版。完整清单见 README。

支持 ASIO®。ASIO is a registered trademark of Steinberg Media Technologies GmbH.（ASIO 是 Steinberg Media Technologies GmbH 的注册商标。）

### 한국어

Melorb의 두 번째 공개 베타입니다(태그 `v1.0.0-beta.2`, 사전 릴리스). 파일 이름은 첫 베타와 같고 설치 파일과 프로그램을 다시 빌드했습니다.

새로 생긴 것:
- 실험 단계의 노래 트랙: 음표마다 가사를 쓰면 따로 설치하는 엔진이 중국어(표준어)·광둥어·영어로 불러 줍니다. 엔진은 선택 사항이며 패키지에 들어 있지 않습니다. `tools\singer\install.ps1`을 직접 실행해 설치합니다(약 7 GB, NVIDIA 그래픽 카드와 64비트 Python 3.12 필요). 목소리는 들어 있지 않으니, 사용할 권리가 있는 목소리를 녹음해 직접 만들어야 합니다. MCP 도구 3개(총 57개)와 편집 작업 2가지(`set_lyrics`, `set_clip`, 총 48가지)가 늘었습니다.
- 프로그램의 새 모습: Windows 기본 제목 표시줄 대신 자체 제목 표시줄, 모든 프로그램 파일에 Melorb 로고와 아이콘, 일러스트가 들어간 설치 프로그램("Melorb Setup")이 중국어·영어·한국어로 나옵니다(첫 베타의 설치 프로그램은 영어뿐이었습니다). 이전 버전 위에 설치하면 이전 버전이 남긴 파일을 지우고, 실행 중인 Melorb를 대신 닫지 않습니다.
- 소스마다 처리 체인의 순서를 끌어서 바꿀 수 있고, 한 번에 목소리 정리는 먼저 배경 소음과 말하는 레벨을 잽니다.
- 믹싱 화면: 버블 오른쪽 클릭 메뉴(복제, 다른 출력에도 보내기, 이 출력에서 빼기, 삭제), 삭제 되돌리기, "소리 추가"에 오디오 인터페이스의 실제 입력이 나옵니다.
- 화면 문구를 줄이고 세 언어의 용어를 맞췄으며, Windows 언어가 이미 셋 중 하나이면 첫 실행 안내가 언어 선택 화면을 건너뜁니다.
- 웹사이트에 소개 영상이 생겼습니다.

바뀐 것:
- 노이즈 제거는 min0ise뿐입니다. min0ise가 동작하지 못하면(다른 샘플레이트, 파일 없음) 노이즈 제거가 꺼지고 창이 알려 줍니다. 없어진 엔진으로 저장된 랙은 min0ise로 열립니다.

고친 것:
- 시스템 코드 페이지에 없는 글자가 경로에 있으면(예: 중국어가 아닌 Windows) 노래 캐시와 `melorb_mcp.exe`가 오류를 냈습니다. `tools\get-sounds.ps1`의 인자 따옴표 처리도 바로잡았습니다.
- 버그 사냥에서 47건을 고쳤습니다. 예: 같은 묶음에서 노트 오프가 먼저 도착하면 음이 멈추지 않던 문제, 녹음 중에 창을 닫으면 녹음이 사라지던 문제(이제 저장됩니다), 재생 중에 루프를 끄면 곡이 일찍 멈추던 문제, 믹서 페이더를 한 번 누르기만 해도 볼륨이 바뀔 수 있던 문제, 엔진에 연결됐을 때 ProEQ 편집이 두 번 적용되던 문제, 저장된 복제본 하나가 깨지면 저장 전체를 못 읽던 문제, 읽을 수 없는 설정 파일이 다음 저장 때 기본값으로 덮어써지던 문제(이제 `.bad`로 남습니다), ID3 태그가 붙은 FLAC을 거부하던 문제, 클립이나 음표 여러 개를 경계로 옮길 때 간격이 뭉개지던 문제.
- 플레이어가 지연될 때 보고되는 재생 위치가 잠깐 튈 수 있던 문제를 고쳤습니다.
- 변경이 적용되었는데도 Vibe 입력창에서 "이 설정이 적용되지 않았습니다"가 뜨던 문제를 고쳤습니다.
- 화면 문제 네 가지: 중국어 화면의 기록 문구가 영어였던 것, 사이드체인 설명이 카드 제목을 가리던 것, 고정된 가사 글자 크기, -60~+12 dB로 고정된 오토메이션 눈금.

제거된 것:
- SpeexDSP와 RNNoise 노이즈 제거, 그리고 부하가 걸릴 때 둘을 서로 바꿔 주던 자동 전환.
- Lethe 노이즈 제거와 그것이 쓰던 ONNX Runtime(둘 다 첫 베타의 패키지에 들어 있었습니다). 이 네 가지는 이제 패키지와 라이선스 고지에 없습니다.

알려진 한계: 이전과 같이 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고(스크립트와 가상 클라이언트만), 실제 장비 테스트는 오디오 인터페이스 한 장뿐이며, 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 노래 트랙은 실험 단계입니다. 따로 설치하는 선택 엔진과 사용할 권리가 있는 목소리를 직접 녹음한 파일이 필요하고, 소리가 좋다고 평가된 적은 없습니다(지금까지 유일한 평가는 좋지 않다는 것이었습니다). 지금까지 실제 목소리로 불러 본 것은 중국어(표준어)뿐이고, 영어는 잠깐만 해 보았으며 광둥어는 한 번도 해 보지 않았습니다. `melorb_mcp.exe`로 시작한 렌더링이나 노래 작업은 그 프로세스에 속하므로, 호출마다 새 프로세스를 띄우는 클라이언트는 진행 상황을 볼 수 없습니다. 파일에는 여전히 코드 서명이 없습니다. 텍스트로 곡 만들기, 피치 보정, MP3·Opus 내보내기, macOS는 없습니다. 전체 목록은 README에 있습니다.

ASIO®를 지원합니다. ASIO는 Steinberg Media Technologies GmbH의 등록 상표입니다.

## 1.0.0 public beta (2026-11-28)

### English

First public release of Melorb, a free music workstation and live-streaming audio mixer for Windows (tag `v1.0.0-beta.1`, a pre-release).

What is in it:
- Live-streaming rack with Stream and Monitor outputs, per-app capture, ducking per output, VocalFlex, one-click voice clean-up, a 180-second flashback and a simple mode.
- A song page that plays in real time, edits notes and clips, and records sound-card input and a MIDI keyboard into the timeline; VST3 instruments and effects; mixer view; WAV and FLAC export to a target loudness; five starter templates.
- `melorb_mcp.exe` with 54 MCP tools for AI agents: batches of up to 46 kinds of song edit, offline render with loudness report, analysis, mastering, audio editing, multitrack recording of up to 16 tracks.
- 16 built-in effect types plus VST3; min0ise noise suppression and SpeexDSP.
- ASIO® and WASAPI, and a multi-device card that joins all Windows devices of one sound card and devices of other cards (WASAPI mode).
- The window speaks Chinese, English and Korean. Installer (per user) and portable zip; the files are not code-signed.

Known limits: nobody has listened critically to any output; not run by hand with a real MCP client; real-hardware tests on one sound card only; recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs unverified; no text-to-music, pitch correction, MP3 or Opus export, macOS. See the README for the full list.

ASIO is a registered trademark of Steinberg Media Technologies GmbH.

### 简体中文

Melorb 的第一个公开版本：Windows 上免费的音乐工作站和直播调音台（标签 `v1.0.0-beta.1`，预发布）。

包含：
- 直播机架：Stream 和 Monitor 输出、按应用捕获、每个输出独立闪避、VocalFlex、一键优化人声、180 秒回溯、简单模式。
- 编曲页：实时播放、编辑音符和片段、把声卡输入和 MIDI 键盘录进时间线；VST3 乐器和效果；混音台视图；按目标响度导出 WAV 和 FLAC；五个起步模板。
- `melorb_mcp.exe` 提供 54 个 MCP 工具：一批最多 46 种歌曲编辑操作、带响度报告的离线渲染、分析、母带处理、音频剪辑、最多 16 轨的分轨录音。
- 16 种内置效果加 VST3；min0ise 降噪和 SpeexDSP。
- ASIO® 和 WASAPI，以及多设备声卡（WASAPI 模式下把一张卡的所有 Windows 设备和别的卡的设备合成一张卡）。
- 窗口有中文、英文和韩文。安装包（按用户安装）和免安装压缩包；文件没有代码签名。

已知限制：没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过；真实硬件只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证；没有文生音乐、音高修正、MP3 和 Opus 导出、macOS。完整清单见 README。

ASIO is a registered trademark of Steinberg Media Technologies GmbH.（ASIO 是 Steinberg Media Technologies GmbH 的注册商标。）

### 한국어

Melorb의 첫 공개 버전입니다. Windows용 무료 음악 작업 도구이자 방송용 오디오 믹서입니다(태그 `v1.0.0-beta.1`, 사전 릴리스).

포함된 것:
- 방송용 믹서 랙: Stream·Monitor 출력, 앱별 캡처, 출력별 더킹, VocalFlex, 한 번에 목소리 정리, 180초 플래시백, 간편 모드.
- 작곡 화면: 실시간 재생, 음표·클립 편집, 오디오 인터페이스 입력과 MIDI 키보드를 타임라인에 녹음. VST3 악기와 이펙트, 믹서 화면, 목표 라우드니스로 WAV·FLAC 내보내기, 시작용 템플릿 5개.
- `melorb_mcp.exe`가 MCP 도구 54개를 제공: 최대 46가지 곡 편집 작업을 묶음으로 적용, 라우드니스 보고서가 붙는 오프라인 렌더링, 분석, 마스터링, 오디오 편집, 최대 16트랙 멀티트랙 녹음.
- 내장 이펙트 16종과 VST3, min0ise 노이즈 제거와 SpeexDSP.
- ASIO®와 WASAPI, 그리고 멀티 장치 카드(WASAPI 모드에서 카드 하나의 모든 Windows 장치와 다른 카드의 장치를 하나로 묶음).
- 창은 중국어·영어·한국어를 지원합니다. 설치 파일(사용자 단위)과 압축 파일이 있으며 파일에 코드 서명은 없습니다.

알려진 한계: 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 실제 장비 테스트는 오디오 인터페이스 한 장뿐입니다. 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 텍스트로 곡 만들기, 피치 보정, MP3·Opus 내보내기, macOS는 없습니다. 전체 목록은 README에 있습니다.

ASIO는 Steinberg Media Technologies GmbH의 등록 상표입니다.
