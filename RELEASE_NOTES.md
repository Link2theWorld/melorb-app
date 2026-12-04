## Melorb 1.0.0 public beta 7 · 公开测试版 7 · 공개 베타 7

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

### English

The seventh public beta of Melorb: a redesigned Pro mixer on beta 6 (a track panel, ducking chosen per send, and crowded outputs that stay readable). A free music workstation and live-streaming audio mixer for Windows 10 and 11 (x64), with AI agents over MCP. Website: https://link2theworld.github.io/melorb-app/en/

- **Files:** `Melorb-1.0.0-win64-setup.exe` (22.6 MB; installer, per user, no administrator rights; its window is in Chinese, English or Korean) and `Melorb-1.0.0-win64-portable.zip` (21.2 MB; unzip and run `melorb_host.exe`). Checksums are below and in `SHA256SUMS.txt`.
- **Self-signed.** The installer, the programs and our two DLLs are signed with a self-signed certificate (subject `CN=Mint`), SHA-1 thumbprint `E8860C3A3CD5D358318CFBC74806672D886CEC37`. Windows does not trust it, so SmartScreen still warns and shows the publisher as unknown; the signature shows that the file was signed with that key and not changed afterwards. Check the SHA-256 (`Get-FileHash`), then `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`: `Thumbprint` must match and `Status` is expected to be `UnknownError`; `HashMismatch` or `NotSigned` means do not run the file. Do not import the certificate as a trusted root. Then choose More info, then Run anyway.
- **New: a redesigned Pro mixer.** A track panel lists every source with the volume and ducking state of each send; click a cell for that source's or that output's controls. It is folded by default and, when open, no longer covers Stream and Monitor. Ducking is chosen per send: Auto (the nearest voice), Off, or a fixed voice, which pauses instead of switching when that voice goes away; choosing the trigger or the depth no longer moves the bubble or changes its volume. Older scenes keep their behaviour, and the new choices are saved with scenes, copies and cloud sync.
- **Changed:** in an output with six or more bubbles only the ones that would overlap are moved apart, each joined by a thin line to a dot at its real send position; a very narrow window shows one output at a time, with tabs; ducking state is shown with icons. See `CHANGELOG.md`.
- **Needs** the Microsoft Edge WebView2 Runtime (included in Windows 11). Windows N and KN need the Media Feature Pack.
- **Known limits:** the new Pro mixer was checked with automated tests in a browser and has not yet been used through a real stream. The terms of service and the privacy notice for accounts are drafts, not final. Otherwise as in beta 6: nobody has listened critically to any output; not run by hand with a real MCP client; tested on one sound card; recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs unverified; the singer track is experimental, nobody has judged its sound good, and so far only Mandarin has been sung with a real voice. The README lists everything.

### 简体中文

Melorb 的第七个公开测试版：在 beta 6 上重新设计了专业调音台（音轨面板、按每一路发送选闪避、挤满的输出也看得清）。Windows 10 和 11（x64）上免费的音乐工作站和直播调音台，支持经 MCP 接入 AI agent。官网：https://link2theworld.github.io/melorb-app/

- **文件：**`Melorb-1.0.0-win64-setup.exe`（22.6 MB；安装包，按用户安装，不需要管理员权限，安装窗口有中文、英文和韩文）和 `Melorb-1.0.0-win64-portable.zip`（21.2 MB；解压后运行 `melorb_host.exe`）。校验值在下面，也在 `SHA256SUMS.txt` 里。
- **自签名。**安装包、各个程序和我们自己的两个 DLL 用一张自签名证书签名（主题 `CN=Mint`），SHA-1 指纹 `E8860C3A3CD5D358318CFBC74806672D886CEC37`。Windows 不信任它，所以 SmartScreen 仍会警告，发布者显示为未知；签名能说明文件是用这把密钥签的、签完后没有被改过。先核对 SHA-256（`Get-FileHash`），再运行 `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`：`Thumbprint` 必须一致，`Status` 预期是 `UnknownError`；如果是 `HashMismatch` 或 `NotSigned`，不要运行。不要把这张证书导入“受信任的根证书”。然后点“更多信息”，再点“仍要运行”。
- **新增：重新设计的专业调音台。**音轨面板列出每个音源和它每一路发送的音量、闪避状态，点一格就打开那个音源或那个输出的控制；默认收起，展开后不再盖住 Stream 和 Monitor。闪避按每一路发送选：自动（附近的人声）、关闭，或指定人声；指定的人声不在时闪避暂停，不换成别人；选触发源、改深度不再移动泡泡，也不改音量。旧场景保持原来的行为，新的选择随场景、复制和云同步保存。
- **变化：**一个输出里有六个或更多泡泡时，只把会互相压住的挪开，并用细线连到表示真实发送位置的圆点；窗口很窄时一次显示一个输出，用选项卡切换；闪避状态改用图标显示。见 `CHANGELOG.md`。
- **需要** Microsoft Edge WebView2 运行时（Windows 11 自带）。Windows N 和 KN 版要先装“媒体功能包”。
- **已知限制：**新的专业调音台只用浏览器里的自动测试检查过，还没有在真实直播里用过。账号的服务条款和隐私说明还是草稿，不是定稿。其余和 beta 6 相同：没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过；只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证；歌声轨是实验性质，没有人评价它的声音好，真实音色目前只唱过普通话。完整清单见 README。

### 한국어

Melorb의 일곱 번째 공개 베타입니다. 베타 6 위에 프로 믹서를 다시 설계했습니다(트랙 패널, 보내기마다 고르는 더킹, 버블이 많은 출력도 읽기 쉽게). Windows 10·11(x64)용 무료 음악 작업 도구이자 방송용 오디오 믹서이며, MCP로 AI 에이전트를 연결할 수 있습니다. 웹사이트: https://link2theworld.github.io/melorb-app/ko/

- **파일:** `Melorb-1.0.0-win64-setup.exe`(22.6 MB, 설치 파일, 사용자 단위, 관리자 권한 불필요, 설치 창은 중국어·영어·한국어)와 `Melorb-1.0.0-win64-portable.zip`(21.2 MB, 풀고 `melorb_host.exe` 실행). 체크섬은 아래와 `SHA256SUMS.txt`에 있습니다.
- **자체 서명.** 설치 파일, 프로그램, 직접 만든 DLL 두 개를 자체 서명 인증서(주체 `CN=Mint`)로 서명했고 SHA-1 지문은 `E8860C3A3CD5D358318CFBC74806672D886CEC37`입니다. Windows는 이 인증서를 신뢰하지 않으므로 SmartScreen은 계속 경고하고 게시자를 알 수 없다고 표시합니다. 서명은 파일이 그 키로 서명되었고 그 뒤에 바뀌지 않았다는 것을 보여 줍니다. SHA-256을 확인(`Get-FileHash`)한 뒤 `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`를 실행하세요. `Thumbprint`가 일치해야 하고 `Status`는 `UnknownError`가 정상입니다. `HashMismatch`나 `NotSigned`이면 실행하지 마세요. 이 인증서를 신뢰할 수 있는 루트 인증서로 가져오지 마세요. 그다음 "추가 정보"와 "실행"을 선택하세요.
- **새로운 것: 다시 설계한 프로 믹서.** 트랙 패널은 모든 소스와 각 보내기의 음량, 더킹 상태를 보여 주고, 칸을 누르면 그 소스나 그 출력의 컨트롤이 열립니다. 기본으로 접혀 있고 펼쳐도 Stream과 Monitor를 가리지 않습니다. 더킹은 보내기마다 자동(가까운 음성), 끔, 지정한 음성 중에서 고르며, 지정한 음성이 없어지면 다른 음성으로 바꾸지 않고 멈춥니다. 트리거나 깊이를 바꿔도 버블이 움직이거나 음량이 바뀌지 않습니다. 예전 장면은 원래 동작을 유지하고, 새 선택은 장면, 복사, 클라우드 동기화에 함께 저장됩니다.
- **바뀐 것:** 한 출력에 버블이 여섯 개 이상이면 겹치는 버블만 비켜 놓고, 가는 선으로 실제 보내기 위치를 나타내는 점에 잇습니다. 창이 아주 좁으면 출력을 하나씩 탭으로 보여 줍니다. 더킹 상태는 아이콘으로 표시합니다. `CHANGELOG.md`를 보세요.
- **필요한 것:** Microsoft Edge WebView2 런타임(Windows 11에는 들어 있음). Windows N·KN은 미디어 기능 팩이 먼저 필요합니다.
- **알려진 한계:** 새 프로 믹서는 브라우저에서 자동 테스트로만 확인했고 실제 방송에서는 아직 써 보지 않았습니다. 계정의 이용약관과 개인정보 안내는 초안이며 확정본이 아닙니다. 그 밖에는 베타 6과 같습니다. 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 오디오 인터페이스 한 장에서만 테스트했습니다. 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 노래 트랙은 실험 단계이며 소리가 좋다고 평가된 적은 없고, 실제 목소리로 불러 본 것은 지금까지 중국어(표준어)뿐입니다. 전체 목록은 README에 있습니다.

### SHA-256

<!-- SHA256 -->
```
2c62ff044ea61315088221a7cd694e28ebea4cc03d1cf7be3bc08bb7137c5352  Melorb-1.0.0-win64-setup.exe
9d8db8a026f6ed445848d811215805b0e2dec38aa41f8651227d29444fd490f6  Melorb-1.0.0-win64-portable.zip
5ad99026c805dcaab4c142647446f646649a8ca686bf706a6a736244b290ff9b  fluidsynth-source-melorb-1.0.0.zip
```

`fluidsynth-source-melorb-1.0.0.zip` is the FluidSynth source as used in Melorb (LGPL-2.1-or-later). · FluidSynth 的对应源码。 · Melorb에 쓰인 FluidSynth 소스입니다.

Melorb supports ASIO®. ASIO is a registered trademark of Steinberg Media Technologies GmbH.
