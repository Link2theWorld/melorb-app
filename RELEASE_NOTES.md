## Melorb 1.0.0 public beta 5 · 公开测试版 5 · 공개 베타 5

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

### English

The fifth public beta of Melorb, nine small fixes on beta 4 and now self-signed: a free music workstation and live-streaming audio mixer for Windows 10 and 11 (x64), with AI agents over MCP. Website: https://link2theworld.github.io/melorb-app/en/

- **Files:** `Melorb-1.0.0-win64-setup.exe` (20.8 MB; installer, per user, no administrator rights; its window is in Chinese, English or Korean) and `Melorb-1.0.0-win64-portable.zip` (19.3 MB; unzip and run `melorb_host.exe`). Checksums are below and in `SHA256SUMS.txt`.
- **Self-signed.** The installer, the programs and our two DLLs are signed with a self-signed certificate (subject `CN=Mint`), SHA-1 thumbprint `E8860C3A3CD5D358318CFBC74806672D886CEC37`. Windows does not trust it, so SmartScreen still warns and shows the publisher as unknown; the signature shows that the file was signed with that key and not changed afterwards. Check the SHA-256 (`Get-FileHash`), then `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`: `Thumbprint` must match and `Status` is expected to be `UnknownError`; `HashMismatch` or `NotSigned` means do not run the file. Do not import the certificate as a trusted root. Then choose More info, then Run anyway.
- **Fixed:** nine small problems: the CPU estimate for min0ise after a source plugin, the singer overwriting a WAV created while it wrote, an export refusal not shown in a reopened export dialog, a Pro effect-chain drag surviving a lost pointer, a mixer bubble not copied when Ctrl is pressed after the drag starts, keyboard focus lost from a title-bar button, sound-library details closing on a status refresh, arrow keys changing a disabled compressor's Release knob, and a pending take-crossfade edit landing on the wrong group. See `CHANGELOG.md`.
- **Needs** the Microsoft Edge WebView2 Runtime (included in Windows 11). Windows N and KN need the Media Feature Pack.
- **Known limits:** as in beta 4. Nobody has listened critically to any output; not run by hand with a real MCP client; tested on one sound card; recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs unverified; the singer track is experimental, nobody has judged its sound good, and so far only Mandarin has been sung with a real voice. The README lists everything.

### 简体中文

Melorb 的第五个公开测试版，在 beta 4 上修了九处小问题，并且文件现在带自签名：Windows 10 和 11（x64）上免费的音乐工作站和直播调音台，支持经 MCP 接入 AI agent。官网：https://link2theworld.github.io/melorb-app/

- **文件：**`Melorb-1.0.0-win64-setup.exe`（20.8 MB；安装包，按用户安装，不需要管理员权限，安装窗口有中文、英文和韩文）和 `Melorb-1.0.0-win64-portable.zip`（19.3 MB；解压后运行 `melorb_host.exe`）。校验值在下面，也在 `SHA256SUMS.txt` 里。
- **自签名。**安装包、各个程序和我们自己的两个 DLL 用一张自签名证书签名（主题 `CN=Mint`），SHA-1 指纹 `E8860C3A3CD5D358318CFBC74806672D886CEC37`。Windows 不信任它，所以 SmartScreen 仍会警告，发布者显示为未知；签名能说明文件是用这把密钥签的、签完后没有被改过。先核对 SHA-256（`Get-FileHash`），再运行 `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`：`Thumbprint` 必须一致，`Status` 预期是 `UnknownError`；如果是 `HashMismatch` 或 `NotSigned`，不要运行。不要把这张证书导入“受信任的根证书”。然后点“更多信息”，再点“仍要运行”。
- **修复：**九处小问题：源插件排在 min0ise 之前时的 CPU 估算、歌声轨覆盖写入期间新建的 WAV、导出被拒绝后重新打开窗口看不到原因、指针丢失后 Pro 效果链的拖动没有取消、开始拖动之后按 Ctrl 不会复制调音台气泡、键盘激活后标题栏按钮丢失焦点、状态刷新时音色库详情被收起、方向键能改动禁用压缩器的 Release 旋钮、尚未生效的分轨交叉淡化修改落到错误的组。见 `CHANGELOG.md`。
- **需要** Microsoft Edge WebView2 运行时（Windows 11 自带）。Windows N 和 KN 版要先装“媒体功能包”。
- **已知限制：**和 beta 4 相同。没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过；只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证；歌声轨是实验性质，没有人评价它的声音好，真实音色目前只唱过普通话。完整清单见 README。

### 한국어

Melorb의 다섯 번째 공개 베타입니다. 베타 4 위에 작은 버그 아홉 가지를 고쳤고 이제 자체 서명이 붙습니다. Windows 10·11(x64)용 무료 음악 작업 도구이자 방송용 오디오 믹서이며, MCP로 AI 에이전트를 연결할 수 있습니다. 웹사이트: https://link2theworld.github.io/melorb-app/ko/

- **파일:** `Melorb-1.0.0-win64-setup.exe`(20.8 MB, 설치 파일, 사용자 단위, 관리자 권한 불필요, 설치 창은 중국어·영어·한국어)와 `Melorb-1.0.0-win64-portable.zip`(19.3 MB, 풀고 `melorb_host.exe` 실행). 체크섬은 아래와 `SHA256SUMS.txt`에 있습니다.
- **자체 서명.** 설치 파일, 프로그램, 직접 만든 DLL 두 개를 자체 서명 인증서(주체 `CN=Mint`)로 서명했고 SHA-1 지문은 `E8860C3A3CD5D358318CFBC74806672D886CEC37`입니다. Windows는 이 인증서를 신뢰하지 않으므로 SmartScreen은 계속 경고하고 게시자를 알 수 없다고 표시합니다. 서명은 파일이 그 키로 서명되었고 그 뒤에 바뀌지 않았다는 것을 보여 줍니다. SHA-256을 확인(`Get-FileHash`)한 뒤 `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`를 실행하세요. `Thumbprint`가 일치해야 하고 `Status`는 `UnknownError`가 정상입니다. `HashMismatch`나 `NotSigned`이면 실행하지 마세요. 이 인증서를 신뢰할 수 있는 루트 인증서로 가져오지 마세요. 그다음 "추가 정보"와 "실행"을 선택하세요.
- **고친 것:** 작은 문제 아홉 가지입니다. 소스 플러그인 뒤의 min0ise CPU 추정, 쓰는 동안 만들어진 WAV를 노래 트랙이 덮어쓰던 문제, 거부된 내보내기 이유가 다시 연 창에 보이지 않던 문제, 포인터를 잃어도 Pro 이펙트 체인 드래그가 취소되지 않던 문제, 드래그 시작 후 Ctrl을 눌러도 믹서 버블이 복사되지 않던 문제, 키보드로 누른 제목 표시줄 버튼의 포커스가 사라지던 문제, 상태 갱신 때 사운드 라이브러리 상세 정보가 닫히던 문제, 방향키로 비활성 컴프레서의 Release 노브가 바뀌던 문제, 아직 적용되지 않은 테이크 크로스페이드 수정이 엉뚱한 그룹에 적용되던 문제입니다. `CHANGELOG.md`를 보세요.
- **필요한 것:** Microsoft Edge WebView2 런타임(Windows 11에는 들어 있음). Windows N·KN은 미디어 기능 팩이 먼저 필요합니다.
- **알려진 한계:** 베타 4와 같습니다. 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 오디오 인터페이스 한 장에서만 테스트했습니다. 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 노래 트랙은 실험 단계이며 소리가 좋다고 평가된 적은 없고, 실제 목소리로 불러 본 것은 지금까지 중국어(표준어)뿐입니다. 전체 목록은 README에 있습니다.

### SHA-256

<!-- SHA256 -->
```
355880a957e0a0a6b1154888ea701f0171e96d24fe9199d6cf89b274fd28d43a  Melorb-1.0.0-win64-setup.exe
eb2866447cd4d2b5e4861dbd4c82ef7b4c14219034f38732d87a8e50d381b4fb  Melorb-1.0.0-win64-portable.zip
efb5bea7c2bb7b38899a702a374eca15c80556a1e9590c4022b7b76f4ce6eb36  fluidsynth-source-melorb-1.0.0.zip
```

`fluidsynth-source-melorb-1.0.0.zip` is the FluidSynth source as used in Melorb (LGPL-2.1-or-later). · FluidSynth 的对应源码。 · Melorb에 쓰인 FluidSynth 소스입니다.

Melorb supports ASIO®. ASIO is a registered trademark of Steinberg Media Technologies GmbH.
