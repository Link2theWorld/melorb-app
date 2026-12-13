# Changelog

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

## 1.0.0 public beta 8 (2026-12-13): macOS

### English

The eighth public beta of Melorb (tag `v1.0.0-beta.8`, a pre-release) is the first macOS version. It has only macOS files; Windows stays at public beta 7.

New:
- Melorb for macOS: `Melorb.app` for Macs with Apple silicon, macOS 26 or later, with the same window (the same pages, in macOS's own WebKit), the same 57 MCP tools and the same command-line programs as on Windows: `melorb_mcp`, `melorb_agent_host`, `melorb_backend`, and VST3 plugins in their own processes (`melorb_plugin_host`, `melorb_plugin_scanner`), all in `Melorb.app/Contents/MacOS`. Sound devices go through Core Audio; per-app capture uses Core Audio process taps and needs the "System Audio Recording Only" permission. Settings, logs and plugin lists are in `~/Library/Application Support/Melorb`, recordings in `~/Music/Melorb`, and VST3 plugins are scanned from `/Library/Audio/Plug-Ins/VST3` and `~/Library/Audio/Plug-Ins/VST3`.
- Signed with an Apple Developer ID (`Developer ID Application: YU SUHAO (H24RQWGPPP)`) with the hardened runtime, and notarized by Apple, with the ticket stapled to the app and the disk image: macOS opens it without a warning.
- Files: `Melorb-1.0.0-macos-arm64.dmg`, `Melorb-1.0.0-macos-arm64.zip`, `SHA256SUMS.txt`, and `fluidsynth-source-melorb-1.0.0.zip` (the FluidSynth source as used in the macOS build).

Fixed (in the window pages; not yet in a Windows release): 20 small fixes. Share codes and cloud history ignore stale errors and cancelled restores; pending Vibe commands are dropped when you switch mixer scenes; automation lanes keep their selection and focus through drags, undo and edits, and a drag no longer counts as a click; the scene manager works with the keyboard; ProEQ band solo, duck-depth drags and Song mixer drags end when the pointer is lost; the mini-mode toolbar stays inside the window and clear of the window buttons; onboarding keeps focus on the app choices; export cancel stays clickable and a cancelled input calibration is ignored; audition stops when its render leaves the list; Flashback save keeps focus while its timer runs; recording file actions close when the folder changes; Go Live reports an unavailable Stream output; take comping swipes stay with the pointer they started with; stale clipboard reads no longer overwrite lyrics; Tracks send clicks survive live table updates; and the nickname draft is kept after a failed save.

Not on macOS: the min0ise denoiser, ASIO® and WASAPI, and the install scripts for the sound libraries and the singer engine (put sound libraries into `~/Library/Application Support/Melorb/sounds` yourself).

Known limits: the macOS version was checked with automated tests only (the C++ tests and the app's self-tests pass on macOS 26 on Apple silicon; tests that need a sound card or the singer engine were skipped). It has not been used with a real sound card, per-app capture has not been tried with real sound, and plugin editors have only been opened off screen. Everything in beta 7's limits applies too.

### 简体中文

Melorb 的第八个公开测试版（标签 `v1.0.0-beta.8`，预发布）是第一个 macOS 版。只有 macOS 的文件；Windows 仍是公开测试版 7。

新增：
- macOS 版：给 Apple 芯片、macOS 26 或更新的 Mac 的 `Melorb.app`。窗口（同一套页面，在 macOS 自带的 WebKit 里运行）、57 个 MCP 工具和命令行程序都和 Windows 版相同：`melorb_mcp`、`melorb_agent_host`、`melorb_backend`，以及在独立进程里运行的 VST3 插件（`melorb_plugin_host`、`melorb_plugin_scanner`），都在 `Melorb.app/Contents/MacOS` 里。声卡走 Core Audio；按应用捕获用 Core Audio 的进程采集（process tap），需要“仅系统录音”权限。设置、日志和插件列表在 `~/Library/Application Support/Melorb`，录音在 `~/Music/Melorb`，VST3 插件从 `/Library/Audio/Plug-Ins/VST3` 和 `~/Library/Audio/Plug-Ins/VST3` 扫描。
- 用 Apple 的 Developer ID 签名（`Developer ID Application: YU SUHAO (H24RQWGPPP)`），开了 hardened runtime，并经过 Apple 公证，公证票据装订在应用和磁盘映像里：macOS 打开时不会拦。
- 文件：`Melorb-1.0.0-macos-arm64.dmg`、`Melorb-1.0.0-macos-arm64.zip`、`SHA256SUMS.txt`，以及 `fluidsynth-source-melorb-1.0.0.zip`（macOS 版所用的 FluidSynth 源码）。

修复（窗口页面里的，还没有进 Windows 的发布）：20 个小修复。分享码和云端历史不再被过期的错误和取消的恢复打扰；切换调音台场景时丢掉还没执行的 Vibe 命令；自动化曲线在拖动、撤销和编辑后保持选中和焦点，拖动不再算作点击；场景管理可以用键盘操作；ProEQ 频段独听、闪避深度的拖动和编曲调音台的拖动在指针丢失时结束；迷你模式的工具栏留在窗口里，也不挡窗口按钮；引导页的应用选择不丢焦点；导出时“取消”一直能点，取消的输入校准结果会被忽略；试听在它的渲染离开列表时停止；闪回保存在计时器更新时保持焦点；录音文件夹变化时关闭文件操作；开播时报告 Stream 输出不可用；take 划选只跟起始的指针；过期的剪贴板读取不再覆盖歌词；音轨表实时更新时发送按钮的点击不丢；资料保存失败后保留昵称草稿。

macOS 版没有的：min0ise 降噪、ASIO® 和 WASAPI、音色库和歌声引擎的安装脚本（音色库请自己放进 `~/Library/Application Support/Melorb/sounds`）。

已知限制：macOS 版只经过自动测试（C++ 测试和应用自检在 Apple 芯片的 macOS 26 上通过；需要声卡或歌声引擎的测试跳过了）。还没有接真声卡用过，按应用捕获没有用真实声音试过，插件编辑器只在屏幕外打开过。beta 7 的已知限制也都适用。

### 한국어

Melorb의 여덟 번째 공개 베타(태그 `v1.0.0-beta.8`, 사전 릴리스)는 첫 macOS 버전입니다. macOS 파일만 있고, Windows는 공개 베타 7 그대로입니다.

새로운 것:
- macOS용 Melorb: Apple 실리콘, macOS 26 이상의 Mac을 위한 `Melorb.app`. 창(같은 화면을 macOS 자체 WebKit에서 실행), MCP 도구 57개, 명령줄 프로그램이 Windows 버전과 같습니다. `melorb_mcp`, `melorb_agent_host`, `melorb_backend`, 그리고 별도 프로세스에서 도는 VST3 플러그인(`melorb_plugin_host`, `melorb_plugin_scanner`)이 모두 `Melorb.app/Contents/MacOS`에 있습니다. 오디오 장치는 Core Audio를 쓰고, 앱별 캡처는 Core Audio 프로세스 탭을 쓰며 "시스템 오디오 녹음만" 권한이 필요합니다. 설정·로그·플러그인 목록은 `~/Library/Application Support/Melorb`, 녹음은 `~/Music/Melorb`에 있고, VST3 플러그인은 `/Library/Audio/Plug-Ins/VST3`와 `~/Library/Audio/Plug-Ins/VST3`에서 찾습니다.
- Apple Developer ID(`Developer ID Application: YU SUHAO (H24RQWGPPP)`)로 hardened runtime과 함께 서명했고, Apple의 공증을 받아 공증 티켓을 앱과 디스크 이미지에 붙였습니다. macOS가 경고 없이 엽니다.
- 파일: `Melorb-1.0.0-macos-arm64.dmg`, `Melorb-1.0.0-macos-arm64.zip`, `SHA256SUMS.txt`, 그리고 `fluidsynth-source-melorb-1.0.0.zip`(macOS 빌드에 쓰인 FluidSynth 소스).

고친 것(창 화면, 아직 Windows 릴리스에는 없음): 작은 수정 20개. 공유 코드와 클라우드 기록이 오래된 오류와 취소된 복원에 흔들리지 않습니다. 믹서 장면을 바꾸면 아직 실행되지 않은 Vibe 명령을 버립니다. 오토메이션 레인은 드래그·실행 취소·편집 뒤에도 선택과 포커스를 유지하고, 드래그를 클릭으로 세지 않습니다. 장면 관리자를 키보드로 쓸 수 있습니다. ProEQ 밴드 솔로, 더킹 깊이 드래그, 곡 믹서 드래그는 포인터를 놓치면 끝납니다. 미니 모드 도구 막대가 창 안에 머물고 창 버튼을 가리지 않습니다. 온보딩의 앱 선택에서 포커스가 사라지지 않습니다. 내보내기 중에도 취소를 누를 수 있고, 취소한 입력 보정 결과는 무시합니다. 미리 듣기는 렌더가 목록에서 빠지면 멈춥니다. 플래시백 저장은 타이머가 바뀌어도 포커스를 유지합니다. 녹음 폴더가 바뀌면 파일 작업을 닫습니다. 방송 시작 때 Stream 출력을 쓸 수 없으면 알려 줍니다. 테이크 스와이프는 처음 누른 포인터만 따릅니다. 오래된 클립보드 읽기가 가사를 덮어쓰지 않습니다. 트랙 표가 실시간으로 바뀌어도 보내기 버튼 클릭이 사라지지 않습니다. 프로필 저장에 실패해도 닉네임 초안이 남습니다.

macOS에 없는 것: min0ise 노이즈 제거, ASIO®와 WASAPI, 음색 라이브러리와 노래 엔진 설치 스크립트(음색 라이브러리는 `~/Library/Application Support/Melorb/sounds`에 직접 넣으세요).

알려진 한계: macOS 버전은 자동 테스트로만 확인했습니다(C++ 테스트와 앱 자체 테스트가 Apple 실리콘의 macOS 26에서 통과했고, 오디오 인터페이스나 노래 엔진이 필요한 테스트는 건너뛰었습니다). 실제 오디오 인터페이스로는 아직 써 보지 않았고, 앱별 캡처는 실제 소리로 시험하지 않았으며, 플러그인 편집기는 화면 밖에서만 열어 봤습니다. 베타 7의 알려진 한계도 모두 해당합니다.

## 1.0.0 public beta 7 (2026-12-04)

### English

The seventh public beta of Melorb (tag `v1.0.0-beta.7`, a pre-release): a redesigned Pro mixer, so that scenes with many tracks stay easy to work with. Nothing else changed. Same file names.

New in the Pro mixer:
- A track panel lists every source with the volume and ducking state of each of its sends. Click a cell to open that source's or that output's controls. The panel is folded by default; opened, it takes its own column (above the outputs in a narrow window) instead of covering Stream and Monitor. In a window 1080 pixels or wider it stays open after a click. Arrow keys, Home and End move through it, and with four outputs it scrolls sideways while the source column stays put.
- Ducking is chosen per send: Auto (follows the nearest voice), Off, or a fixed voice. If the fixed voice goes away, ducking pauses instead of switching to someone else. Choosing the trigger or changing the depth no longer moves the bubble or changes the send volume. Older scenes keep their distance-based behaviour, and the Simple mode switch stays. The new choices are saved with the scene and carried into copies and cloud sync.

Changed:
- When an output orb holds six or more source bubbles, only the bubbles and names that would overlap are moved apart; the others stay where their volume puts them. A moved bubble is joined by a thin line to a dot at its real send position, and when you drag it, it lands where the small ring shows. Only the selected track's ducking lines and depth labels are drawn.
- In a very narrow window the mixer shows one output at a time, with tabs.
- Ducking state is shown with icons; the words are in tooltips and screen-reader labels.

Known limits: the new Pro mixer was checked with automated tests in a browser, and has not yet been used through a real stream. Everything else is as in beta 6.

### 简体中文

Melorb 的第七个公开测试版（标签 `v1.0.0-beta.7`，预发布）：重新设计了专业调音台，轨道多的场景也好操作。其他没有变化，文件名不变。

专业调音台新增：
- 音轨面板：列出每个音源，以及它每一路发送的音量和闪避状态。点一格就打开那个音源或那个输出的控制。面板默认收起；展开后单独占一栏（窄窗口里排在输出上方），不再盖住 Stream 和 Monitor。窗口宽 1080 像素以上时，点完面板不收起。可以用方向键、Home、End 在表里移动；四个输出时表格横向滚动，音源那一列固定不动。
- 闪避按每一路发送单独选：自动（跟着附近的人声）、关闭，或指定一个人声。指定的人声不在时，闪避暂停，不会换成别人。选触发源、改深度不再移动泡泡，也不改发送音量。旧场景保持原来按距离闪避的行为，简单模式的开关还在。新的选择随场景保存，复制场景和云同步也会带上。

变化：
- 一个输出里有六个或更多音源泡泡时，只把会互相压住的泡泡和名字挪开，其余的留在音量决定的位置。被挪开的泡泡用细线连到一个圆点，圆点才是它真实的发送位置；拖它时，它落在小圆圈标出的地方。只画选中音轨的闪避连线和深度标签。
- 窗口很窄时一次显示一个输出，用选项卡切换。
- 闪避状态改用图标显示，文字放进悬停提示和读屏标签。

已知限制：新的专业调音台只用浏览器里的自动测试检查过，还没有在真实直播里用过。其余和 beta 6 相同。

### 한국어

Melorb의 일곱 번째 공개 베타입니다(태그 `v1.0.0-beta.7`, 사전 릴리스). 트랙이 많은 장면도 다루기 쉽도록 프로 믹서를 다시 설계했습니다. 그 밖에는 바뀐 것이 없고 파일 이름도 같습니다.

프로 믹서에 새로 생긴 것:
- 트랙 패널은 모든 소스와, 소스마다 각 보내기의 음량과 더킹 상태를 보여 줍니다. 칸을 누르면 그 소스나 그 출력의 컨트롤이 열립니다. 패널은 기본으로 접혀 있고, 펼치면 따로 한 열을 차지해(좁은 창에서는 출력 위에) Stream과 Monitor를 가리지 않습니다. 창 너비가 1080픽셀 이상이면 누른 뒤에도 접히지 않습니다. 방향 키, Home, End로 표 안을 이동할 수 있고, 출력이 네 개이면 가로로 스크롤되며 소스 열은 고정됩니다.
- 더킹을 보내기마다 고릅니다. 자동(가까운 음성을 따라감), 끔, 또는 지정한 음성입니다. 지정한 음성이 없어지면 다른 음성으로 바꾸지 않고 더킹을 멈춥니다. 트리거를 고르거나 깊이를 바꿔도 버블이 움직이거나 보내기 음량이 바뀌지 않습니다. 예전 장면은 거리에 따른 동작을 그대로 쓰고, 간단 모드 스위치도 남아 있습니다. 새 선택은 장면과 함께 저장되고 장면 복사와 클라우드 동기화에도 따라갑니다.

바뀐 것:
- 한 출력에 소스 버블이 여섯 개 이상이면 서로 겹치는 버블과 이름만 비켜 놓고, 나머지는 음량이 정한 자리에 그대로 둡니다. 비켜 놓은 버블은 가는 선으로 점에 이어지며, 그 점이 실제 보내기 위치입니다. 끌면 작은 원이 보여 주는 곳에 놓입니다. 선택한 트랙의 더킹 선과 깊이 라벨만 그립니다.
- 창이 아주 좁으면 출력을 하나씩 보여 주고 탭으로 바꿉니다.
- 더킹 상태는 아이콘으로 보여 주고, 글은 툴팁과 화면 낭독기 라벨에 넣었습니다.

알려진 한계: 새 프로 믹서는 브라우저에서 자동 테스트로만 확인했고, 실제 방송에서는 아직 써 보지 않았습니다. 나머지는 베타 6과 같습니다.

## 1.0.0 public beta 6 (2026-12-03)

### English

The sixth public beta of Melorb (tag `v1.0.0-beta.6`, a pre-release): optional accounts with sponsoring and cloud sync, a change to Vibe, and ten small interface fixes. Same file names.

New: accounts, sponsoring and cloud sync (all optional):
- An account is optional: you can use our cloud server to sync your settings, or never sign in. Sign up with a code sent to your e-mail; sign in with a code or, if you set one, a password. There is no third-party sign-in.
- Without signing in, everything that existed before beta 6 keeps working, except Vibe (see "Changed"), and Melorb itself makes no network requests (the optional sound libraries download only when you choose to install them).
- Sponsor us: ¥99 for one year, paid once by scanning a WeChat Pay code shown in Melorb. It does not renew by itself.
- Sponsors can sync their mixer scenes and a few preferences across their computers, keep up to 30 earlier versions of each scene (for 30 days), recover deleted scenes within 30 days, and share a mixer scene with a share code that binds to the first account that claims it.
- Nothing audible is uploaded: no recordings, flashback audio, song projects, sounds or voice files. Only scene settings and a few preferences sync.
- When a year ends, nothing on your computer changes; the copy in the cloud becomes read-only.

Changed:
- Vibe (type a sentence such as "warmer mic" and the mixer changes) was free and worked offline up to beta 5. From beta 6 it needs a signed-in sponsor account and a network connection, because the sentence is matched on Melorb's server. The server does not store the sentence.

Fixed:
- The AI mailbox says "Copied" only after the text was really written to the clipboard; if it cannot be written, a selected read-only box is shown to copy from.
- The checked state of segmented choice controls, as read by screen readers, now follows the highlighted option.
- Leaving the shortcuts section cancels a shortcut that was being recorded.
- With the on-screen piano open, the "no live track" notice now appears and disappears as the live track changes, without rebuilding the keys.
- The button of a recording that is being previewed is named "Stop" for screen readers.
- When you return to the song page, a singer job started elsewhere is found again. A render started by an agent can no longer be cancelled with the singer track's "Stop singing".
- Cancelling a drag of a marker, a section boundary or an interleave boundary takes back the preview and commits no edit.
- Renaming a marker or a section no longer reacts to Enter and Escape while the input method is still composing text.
- A song list that arrives after you have left the DAW no longer pops up the song menu.
- A notice that has a button with keyboard focus no longer disappears by itself.

Corrected text:
- The default sound-library install is 15 libraries (about 336.5 MiB), not 16 as earlier README versions said.
- Added devices add about 33 to 55 ms of delay on the test machine (earlier text said up to 62 ms for virtual devices).

Known limits of the account features: the terms of service and the privacy notice for accounts are drafts, not final. Everything else, including the other known limits, is as in beta 5.

### 简体中文

Melorb 的第六个公开测试版（标签 `v1.0.0-beta.6`，预发布）：新增可选的账号、赞助和云同步，Vibe 有变化，另修了十处界面上的小问题。文件名不变。

新增：账号、赞助和云同步（都是可选的）：
- 账号是可选的：可以用我们的云服务器同步您的设置。用邮箱收一个验证码就能注册；登录用验证码，也可以另设一个密码登录。没有第三方登录。
- 不登录时，beta 6 以前就有的功能照常用（Vibe 除外，见“变化”），Melorb 自己也不发任何网络请求（可选的声音库只在你点了安装时才下载）。
- 赞助我们：¥99 管一年，在 Melorb 里用微信支付扫码，一次付清，不会自动续费。
- 赞助者可以在自己的电脑之间同步调音台场景和少数偏好；每个场景最多留 30 个早先的版本（保存 30 天）；删掉的场景 30 天内能找回；还能用分享码把一个调音台场景发给别人，码绑定第一个收下它的账号。
- 不上传任何声音：录音、回溯音频、歌曲工程、音色和人声文件都不上传，同步的只有场景设置和少数偏好。
- 一年到期以后，这台电脑上的一切都不变，云上的那份变成只读。

变化：
- Vibe（说一句“麦克风温暖一点”，调音台就跟着变）到 beta 5 为止是免费的，也不用联网。从 beta 6 起，它需要登录赞助者账号并联网，因为你说的那一句话要在 Melorb 的服务器上匹配。服务器不保存这句话。

修复：
- AI 信箱的复制按钮，只有文字真的写进剪贴板才显示“已复制”；写不进去时，会给出一个已选中的只读框供你复制。
- 分段选择控件的选中状态（读屏软件读到的）现在跟着高亮的那一项走。
- 离开“快捷键”分区时，会取消正在录入的快捷键。
- 屏幕钢琴开着时，实时轨一变，“没有实时轨”的提醒就跟着显示或隐藏，不再重建琴键。
- 正在试听的录音，它的按钮对读屏软件叫“停止”。
- 回到歌曲页时，会重新找到在别处起的歌声任务。agent 起的渲染任务不能再被歌声轨的“停止唱”取消。
- 取消标记、段落边界或穿插边界的拖动时，会撤回预览，不提交编辑。
- 给标记或段落改名时，输入法还在组合文字，就不再响应 Enter 和 Escape。
- 离开 DAW 之后才到的歌曲列表，不再弹出歌曲菜单。
- 带按钮的提示条，按钮有键盘焦点时不再自己消失。

更正的文字：
- 默认安装的声音库是 15 个（约 336.5 MiB），不是早先 README 里写的 16 个。
- 附加设备在测试机上多约 33 到 55 ms 的延迟（早先的文字说虚拟设备最多到 62 ms）。

账号功能的已知限制：账号的服务条款和隐私说明还是草稿，不是定稿。其余内容，包括其他已知限制，和 beta 5 相同。

### 한국어

Melorb의 여섯 번째 공개 베타입니다(태그 `v1.0.0-beta.6`, 사전 릴리스). 선택 사항인 계정, 후원, 클라우드 동기화가 추가되었고, Vibe가 바뀌었으며, 화면의 작은 문제 열 가지를 고쳤습니다. 파일 이름은 같습니다.

새로운 것: 계정, 후원, 클라우드 동기화(모두 선택 사항):
- 계정은 선택 사항입니다. 저희 클라우드 서버로 설정을 동기화할 수 있고, 로그인하지 않아도 됩니다. 이메일로 받은 인증 코드로 가입하고, 로그인은 코드로 하거나 설정해 둔 비밀번호로 합니다. 다른 서비스 계정으로 로그인하는 방식은 없습니다.
- 로그인하지 않으면 beta 6 이전부터 있던 기능은 그대로 쓸 수 있고(Vibe는 예외, "바뀐 것" 참고) Melorb 자체는 네트워크 요청도 보내지 않습니다(선택 사항인 사운드 라이브러리는 설치를 선택했을 때만 내려받습니다).
- 후원하기: 1년에 ¥99이고, Melorb에 표시되는 QR 코드를 WeChat Pay로 스캔해 한 번 결제합니다. 자동으로 갱신되지 않습니다.
- 후원자는 여러 컴퓨터 사이에서 믹서 장면과 몇 가지 환경설정을 동기화하고, 장면마다 이전 버전을 최대 30개까지(30일 동안) 보관하며, 지운 장면을 30일 안에 복구할 수 있습니다. 가장 먼저 받은 계정에 묶이는 공유 코드로 믹서 장면을 공유할 수도 있습니다.
- 소리는 올리지 않습니다. 녹음, 최근 180초 저장 오디오, 곡 프로젝트, 음색, 음성 파일은 올리지 않고, 동기화되는 것은 장면 설정과 몇 가지 환경설정뿐입니다.
- 후원 기간이 1년 지나도 컴퓨터에 있는 것은 아무것도 바뀌지 않고, 클라우드에 있는 사본은 읽기 전용이 됩니다.

바뀐 것:
- Vibe("마이크를 따뜻하게"처럼 한 문장을 말하면 믹서가 바뀌는 기능)는 beta 5까지 무료였고 오프라인에서도 쓸 수 있었습니다. beta 6부터는 로그인한 후원자 계정과 네트워크 연결이 필요합니다. 말한 문장을 Melorb 서버에서 맞춰 보기 때문이며, 서버는 그 문장을 저장하지 않습니다.

고친 것:
- AI 요청함의 복사 버튼은 텍스트가 클립보드에 실제로 써졌을 때만 "복사했어요"를 표시하고, 쓸 수 없으면 선택된 읽기 전용 상자를 보여 줘서 거기서 복사할 수 있습니다.
- 구간 선택 컨트롤의 선택 상태(화면 낭독기가 읽는 값)가 강조 표시된 항목을 따릅니다.
- 단축키 구역을 벗어나면 입력 중이던 단축키가 취소됩니다.
- 화면 피아노가 열려 있을 때, 실시간 트랙이 바뀌면 "실시간 트랙 없음" 안내가 건반을 다시 만들지 않고 나타났다 사라집니다.
- 미리 듣고 있는 녹음의 버튼은 화면 낭독기에서 "정지"로 읽힙니다.
- 곡 페이지로 돌아오면 다른 곳에서 시작한 노래 작업을 다시 찾습니다. 에이전트가 시작한 렌더링은 노래 트랙의 "노래 멈추기"로 더 이상 취소되지 않습니다.
- 마커, 구간 경계, 교차 경계를 드래그하다 취소하면 미리 보기를 되돌리고 편집을 적용하지 않습니다.
- 마커나 구간 이름을 바꿀 때 입력기가 아직 글자를 조합하는 중이면 Enter와 Esc에 반응하지 않습니다.
- DAW를 떠난 뒤에 도착한 곡 목록이 곡 메뉴를 띄우지 않습니다.
- 키보드 포커스가 있는 버튼이 들어 있는 알림은 저절로 사라지지 않습니다.

바로잡은 글:
- 기본으로 설치되는 사운드 라이브러리는 이전 README에 쓰인 16개가 아니라 15개(약 336.5 MiB)입니다.
- 추가한 장치는 테스트 컴퓨터에서 약 33~55 ms의 지연을 더합니다(이전 글에는 가상 장치가 최대 62 ms라고 되어 있었습니다).

계정 기능의 알려진 한계: 계정의 이용약관과 개인정보 안내는 초안이며 확정본이 아닙니다. 그 밖의 모든 것은 다른 알려진 한계를 포함해 beta 5와 같습니다.

## 1.0.0 public beta 5 (2026-12-03)

### English

The fifth public beta of Melorb (tag `v1.0.0-beta.5`, a pre-release): nine small fixes on top of beta 4, and the files are now self-signed. Same file names.

Signing:
- The installer, the programs and our two DLLs (`libfluidsynth-3.dll`, `min0ise.dll`) are signed with a self-signed certificate: subject `CN=Mint`, thumbprint `E8860C3A3CD5D358318CFBC74806672D886CEC37`. Windows does not trust it, so SmartScreen still warns and shows the publisher as unknown. The signature shows that a file was signed with that key and not changed afterwards.
- Check it in PowerShell: `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`. `Thumbprint` must be the one above and `Status` is expected to be `UnknownError`; `HashMismatch` or `NotSigned` means do not run the file. Do not import the certificate as a trusted root.

Fixed:
- The CPU estimate prices min0ise as stereo when a source plugin runs before it.
- The singer no longer overwrites a WAV that was created while it was writing.
- An export that was refused shows the reason when the export dialog is reopened.
- A drag in the Pro effect chain is cancelled when the pointer is lost.
- A mixer bubble is copied when Ctrl is pressed after the drag has already started.
- Keyboard focus stays on a title-bar button after you activate it with the keyboard.
- Open sound-library details stay open when the host status refreshes.
- The arrow keys no longer change the Release knob of a disabled compressor.
- A pending take-crossfade edit is applied to the recording group it was made in.

Everything else, including the known limits, is as in beta 4.

### 简体中文

Melorb 的第五个公开测试版（标签 `v1.0.0-beta.5`，预发布）：在 beta 4 上修了九处小问题，文件现在带自签名。文件名不变。

签名：
- 安装包、各个程序和我们自己的两个 DLL（`libfluidsynth-3.dll`、`min0ise.dll`）用一张自签名证书签名：主题 `CN=Mint`，指纹 `E8860C3A3CD5D358318CFBC74806672D886CEC37`。Windows 不信任它，所以 SmartScreen 仍会警告，发布者显示为未知。签名能说明文件是用这把密钥签的、签完后没有被改过。
- 在 PowerShell 里核对：`Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`。`Thumbprint` 必须等于上面的指纹，`Status` 预期是 `UnknownError`；如果是 `HashMismatch` 或 `NotSigned`，不要运行。不要把这张证书导入“受信任的根证书”。

修复：
- 估算 CPU 时，源插件排在 min0ise 之前的话，按立体声计算 min0ise 的开销。
- 歌声轨写 WAV 的过程中，如果同名 WAV 已被别处创建，不再覆盖它。
- 导出被拒绝后重新打开导出窗口，仍会显示被拒绝的原因。
- Pro 效果链里拖动时，指针丢失会取消这次拖动。
- 开始拖动之后才按下 Ctrl，调音台气泡也会被复制。
- 用键盘激活标题栏按钮之后，键盘焦点留在这个按钮上。
- 主程序状态刷新时，已展开的音色库详情不会被收起。
- 禁用的压缩器上，方向键不再改动它的 Release 旋钮。
- 尚未生效的分轨交叉淡化修改，会应用到它所属的那组录音上。

其余内容，包括已知限制，和 beta 4 相同。

### 한국어

Melorb의 다섯 번째 공개 베타입니다(태그 `v1.0.0-beta.5`, 사전 릴리스). 베타 4 위에 작은 버그 아홉 가지를 고쳤고, 파일에 자체 서명이 붙었습니다. 파일 이름은 같습니다.

서명:
- 설치 파일, 프로그램, 그리고 직접 만든 DLL 두 개(`libfluidsynth-3.dll`, `min0ise.dll`)를 자체 서명 인증서(주체 `CN=Mint`, 지문 `E8860C3A3CD5D358318CFBC74806672D886CEC37`)로 서명했습니다. Windows는 이 인증서를 신뢰하지 않으므로 SmartScreen은 계속 경고하고 게시자를 알 수 없다고 표시합니다. 서명은 파일이 그 키로 서명되었고 그 뒤에 바뀌지 않았다는 것을 보여 줍니다.
- PowerShell에서 확인하세요: `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`. `Thumbprint`는 위 지문과 같아야 하고 `Status`는 `UnknownError`가 정상입니다. `HashMismatch`나 `NotSigned`이면 실행하지 마세요. 이 인증서를 신뢰할 수 있는 루트 인증서로 가져오지 마세요.

고친 것:
- 소스 플러그인이 min0ise보다 앞에 있으면 CPU 추정에서 min0ise를 스테레오로 계산합니다.
- 노래 트랙이 WAV를 쓰는 동안 같은 이름의 WAV가 만들어졌다면 그것을 덮어쓰지 않습니다.
- 거부된 내보내기의 이유가 내보내기 창을 다시 열어도 표시됩니다.
- Pro 이펙트 체인에서 드래그 중 포인터를 잃으면 드래그가 취소됩니다.
- 드래그를 시작한 뒤에 Ctrl을 눌러도 믹서 버블이 복사됩니다.
- 키보드로 제목 표시줄 버튼을 누른 뒤에도 키보드 포커스가 그 버튼에 남습니다.
- 호스트 상태가 갱신될 때 펼쳐 둔 사운드 라이브러리 상세 정보가 닫히지 않습니다.
- 비활성화된 컴프레서의 Release 노브를 방향키로 바꿀 수 없습니다.
- 아직 적용되지 않은 테이크 크로스페이드 수정이 그 수정을 한 녹음 그룹에 적용됩니다.

그 밖의 모든 것은 알려진 한계를 포함해 베타 4와 같습니다.

## 1.0.0 public beta 4 (2026-12-02)

### English

The fourth public beta of Melorb (tag `v1.0.0-beta.4`, a pre-release): a security and fix release on top of beta 3. Same file names; one visible change in the package: there is no `ui` folder any more.

Security:
- The programs are built with Windows exploit protections: Control Flow Guard in every executable, hardware shadow stacks (CET) in `melorb_mcp.exe`, and stricter compiler security checks. They no longer look in the current folder or on PATH for DLLs.
- The window's page is now packed inside `melorb_host.exe` (minified and stored encrypted) instead of shipping as a readable `ui` folder, and it runs under a Content-Security-Policy: the page cannot navigate frames elsewhere, start downloads or get device permissions (only reading the clipboard for pasting lyrics is allowed). Nothing of the page is written to the browser cache on disk.
- The released `melorb_host.exe` no longer accepts the development switches (`--dev`, `--ui` and the test-only ones) and ignores the WebView2 debugging environment variables.
- Agent link (MCP): a path given by an agent is checked against the allowed folders before any file is touched, so network paths (`\\host\share\...`) and device paths are refused outright; a client that connects without authenticating is dropped after 5 seconds; the connection file that holds the session token is created readable by the current user only.
- Plugins: values the main program reads from a plugin's worker process are read once and bounded, and the saved plugin list is checked again when it is loaded.
- The optional sound-library script `tools\get-sounds.ps1` checks https on every redirect and re-checks an archive's SHA-256 immediately before unpacking it.

Changed:
- The headless host that `melorb_mcp.exe` starts refuses, as an agent work folder (`--work`, also `--songs-dir` and `--recordings-dir`), a drive root, the user profile folder itself, `%APPDATA%` or `%LOCALAPPDATA%` themselves, Program Files, and the Windows and Startup folders; it prints why and exits. Use a folder made for the work, for example one inside Documents.

Fixed:
- A take-lane swipe that is cancelled no longer changes the comp.
- A MIDI note held by both the on-screen keyboard and the computer keyboard stays on until every key is released.
- The Automation panel's labels follow a renamed track or send.
- Clicking a mixer send's fader handle no longer changes its gain.
- The piano-roll note tools stay inside the selected pitch range.
- Undo of "optimize voice" from an old scene no longer changes a new scene.
- A recording preview stops when the library switches folders.
- An agent flag's hover timer keeps running while the pointer stays on the same source.
- Go Live's "Add to Stream" adds the microphone to Stream only.
- A new device notice replaces one that is still fading out.
- Dragging a note sideways in the piano roll no longer changes its pitch.
- The ProEQ shape shortcut no longer leaves a notch set to Brickwall.
- A cancelled gesture on an Automation or MIDI CC lane no longer commits the edit.
- ProEQ's frequency field accepts the note names it shows, including octave 10 (C10).
- Note ends are quantized in the window the same way the engine does it.
- The arrangement's render panel is repainted after the song view is rebuilt.
- A closed popover in the song view no longer dismisses the one that replaced it.
- In a zoomed-out MIDI clip preview a short note no longer hides a sustained one.
- A cancelled drag on a song mixer control no longer changes the song.
- The computer-keyboard MIDI input stays playable at its highest octave.

Everything else, including the known limits, is as in beta 3. The files are still not code-signed.

### 简体中文

Melorb 的第四个公开测试版（标签 `v1.0.0-beta.4`，预发布）：在 beta 3 上做安全加固和修错误的版本。文件名不变；安装包里有一处看得见的变化：不再有 `ui` 文件夹。

安全加固：
- 程序按 Windows 的漏洞利用防护来构建：每个可执行文件都开启控制流防护（Control Flow Guard），`melorb_mcp.exe` 还开启硬件影子栈（CET），编译器的安全检查也更严格。程序不再到当前文件夹或 PATH 里找 DLL。
- 窗口的页面现在打包在 `melorb_host.exe` 里（压缩后加密存放），不再以可直接读取的 `ui` 文件夹发布，并且在内容安全策略（Content-Security-Policy）下运行：页面不能把框架导航到别处，不能发起下载，也拿不到设备权限（只允许为粘贴歌词而读取剪贴板）。页面的任何内容都不会写进磁盘上的浏览器缓存。
- 发布版的 `melorb_host.exe` 不再接受开发用的开关（`--dev`、`--ui` 和仅供测试的开关），也忽略 WebView2 的调试环境变量。
- agent 接入（MCP）：agent 给出的路径在碰任何文件之前，先对照允许的文件夹检查，所以网络路径（`\\host\share\...`）和设备路径会被直接拒绝；连上后不做认证的客户端 5 秒后会被断开；存放会话令牌的连接文件只有当前用户能读。
- 插件：主程序从插件工作进程读到的值只读一次并限定大小，保存的插件列表在加载时会再检查一遍。
- 可选的声音库脚本 `tools\get-sounds.ps1`：每次重定向都检查是 https，解包前一刻再核对压缩包的 SHA-256。

变化：
- 由 `melorb_mcp.exe` 启动的无窗口宿主，不再接受把下面这些位置当作 agent 的工作文件夹（`--work`，也包括 `--songs-dir` 和 `--recordings-dir`）：磁盘根目录、用户个人文件夹本身、`%APPDATA%` 或 `%LOCALAPPDATA%` 本身、Program Files、Windows 文件夹和“启动”文件夹；它会打印原因并退出。请用专门为这项工作准备的文件夹，例如“文档”里的一个文件夹。

修复：
- 取消的取音轨滑动不再改动合成轨。
- 屏幕键盘和电脑键盘同时按住的 MIDI 音符，会一直响到所有按键都松开。
- 自动化面板里的标签会跟着改过名的轨道或发送一起变。
- 点一下调音台发送推子的把手，不再改变它的增益。
- 钢琴卷帘的音符工具不会超出选定的音高范围。
- 从旧场景撤销“优化人声”，不再改动新场景。
- 资料库切换文件夹时，录音试听会停下。
- 停在同一个音源上时，agent 标记的悬停计时会继续走。
- 开播页的“加入 Stream”只把麦克风加到 Stream。
- 新的设备提示会替换还在淡出的旧提示。
- 在钢琴卷帘里把音符横向拖动，不再改变它的音高。
- ProEQ 的形状快捷键不再把陷波留在 Brickwall。
- 在自动化或 MIDI CC 轨上取消的手势，不再提交修改。
- ProEQ 的频率输入框接受它显示出来的音名，包括第 10 个八度（C10）。
- 窗口里音符结尾的量化方式和引擎一致。
- 重建歌曲视图之后，编曲的渲染面板会重新绘制。
- 歌曲视图里关掉的弹出层，不再把顶替它的那一个弹出层关掉。
- 缩小显示的 MIDI 片段预览里，短音符不再盖住持续的长音。
- 在歌曲调音台的控件上取消的拖动，不再改动歌曲。
- 电脑键盘的 MIDI 输入在最高的八度仍然可以弹。

其余一切，包括已知限制，都和 beta 3 一样。文件仍然没有代码签名。

### 한국어

Melorb의 네 번째 공개 베타입니다(태그 `v1.0.0-beta.4`, 사전 릴리스). 베타 3 위에 보안을 강화하고 버그를 고친 릴리스입니다. 파일 이름은 같고, 패키지에서 눈에 보이는 변화는 하나입니다. 이제 `ui` 폴더가 없습니다.

보안 강화:
- 프로그램을 Windows 익스플로잇 방어 기능을 켜고 빌드했습니다. 모든 실행 파일에 Control Flow Guard를 적용하고, `melorb_mcp.exe`에는 하드웨어 섀도 스택(CET)을 적용했으며, 컴파일러 보안 검사도 더 엄격해졌습니다. DLL을 현재 폴더나 PATH에서 찾지 않습니다.
- 창의 화면이 이제 `melorb_host.exe` 안에 들어 있고(최소화한 뒤 암호화해 저장), 읽을 수 있는 `ui` 폴더로 배포되지 않습니다. 화면은 콘텐츠 보안 정책(Content-Security-Policy) 아래에서 실행되어, 프레임을 다른 곳으로 이동시키거나 다운로드를 시작하거나 장치 권한을 얻을 수 없습니다(가사를 붙여넣기 위한 클립보드 읽기만 허용). 화면의 내용은 디스크의 브라우저 캐시에 남지 않습니다.
- 배포판 `melorb_host.exe`는 개발용 스위치(`--dev`, `--ui`, 테스트 전용 스위치)를 더 이상 받지 않고 WebView2 디버깅 환경 변수도 무시합니다.
- 에이전트 연결(MCP): 에이전트가 준 경로는 파일에 손대기 전에 허용된 폴더와 대조하므로 네트워크 경로(`\\host\share\...`)와 장치 경로는 곧바로 거부됩니다. 인증하지 않고 연결한 클라이언트는 5초 뒤에 끊깁니다. 세션 토큰이 든 연결 파일은 현재 사용자만 읽을 수 있게 만들어집니다.
- 플러그인: 메인 프로그램이 플러그인 작업 프로세스에서 읽는 값은 한 번만 읽고 크기를 제한하며, 저장된 플러그인 목록은 불러올 때 다시 확인합니다.
- 선택 사항인 사운드 라이브러리 스크립트 `tools\get-sounds.ps1`: 리디렉션마다 https인지 확인하고, 압축을 풀기 직전에 파일의 SHA-256을 다시 확인합니다.

달라진 것:
- `melorb_mcp.exe`가 시작하는 창 없는 호스트는 다음 위치를 에이전트 작업 폴더(`--work`, `--songs-dir`, `--recordings-dir` 포함)로 받지 않습니다. 드라이브 루트, 사용자 프로필 폴더 자체, `%APPDATA%`와 `%LOCALAPPDATA%` 자체, Program Files, Windows 폴더와 시작 프로그램 폴더입니다. 이유를 출력하고 종료합니다. 작업용으로 만든 폴더(예: 문서 안의 폴더)를 쓰세요.

고친 것:
- 취소한 테이크 레인 스와이프가 더 이상 컴프를 바꾸지 않습니다.
- 화면 건반과 컴퓨터 키보드로 동시에 누른 MIDI 음은 모든 키를 뗄 때까지 켜져 있습니다.
- 오토메이션 패널의 라벨이 이름을 바꾼 트랙이나 센드를 따라갑니다.
- 믹서 센드의 페이더 손잡이를 클릭해도 게인이 바뀌지 않습니다.
- 피아노 롤의 음표 도구가 선택한 음높이 범위를 벗어나지 않습니다.
- 오래된 씬에서 "목소리 최적화"를 실행 취소해도 새 씬이 바뀌지 않습니다.
- 라이브러리가 폴더를 바꾸면 녹음 미리듣기가 멈춥니다.
- 포인터가 같은 소스 위에 있는 동안 에이전트 깃발의 호버 타이머가 계속 흘러갑니다.
- Go Live의 "Add to Stream"은 마이크를 Stream에만 추가합니다.
- 새 장치 알림이 아직 사라지는 중인 알림을 대체합니다.
- 피아노 롤에서 음표를 옆으로 끌어도 음높이가 바뀌지 않습니다.
- ProEQ 모양 단축키가 더 이상 노치를 Brickwall로 남겨 두지 않습니다.
- 오토메이션이나 MIDI CC 레인에서 취소한 제스처가 더 이상 편집을 확정하지 않습니다.
- ProEQ의 주파수 입력란이 표시되는 음 이름을 받아들이며, 옥타브 10(C10)도 됩니다.
- 창에서 음표 끝의 퀀타이즈가 엔진과 같은 방식으로 이루어집니다.
- 곡 보기를 다시 만든 뒤 편곡의 렌더 패널을 다시 그립니다.
- 곡 보기에서 닫은 팝오버가 그 자리를 대신한 팝오버를 닫지 않습니다.
- 축소한 MIDI 클립 미리보기에서 짧은 음이 길게 이어지는 음을 가리지 않습니다.
- 곡 믹서 컨트롤에서 취소한 드래그가 더 이상 곡을 바꾸지 않습니다.
- 컴퓨터 키보드 MIDI 입력이 가장 높은 옥타브에서도 연주됩니다.

그 밖의 모든 것은 알려진 한계를 포함해 베타 3과 같습니다. 파일에는 아직 코드 서명이 없습니다.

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
