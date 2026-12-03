## Melorb 1.0.0 public beta 6 · 公开测试版 6 · 공개 베타 6

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

### English

The sixth public beta of Melorb: optional accounts with sponsoring and cloud sync, a change to Vibe, and ten small interface fixes on beta 5. A free music workstation and live-streaming audio mixer for Windows 10 and 11 (x64), with AI agents over MCP. Website: https://link2theworld.github.io/melorb-app/en/

- **Files:** `Melorb-1.0.0-win64-setup.exe` (22.6 MB; installer, per user, no administrator rights; its window is in Chinese, English or Korean) and `Melorb-1.0.0-win64-portable.zip` (21.2 MB; unzip and run `melorb_host.exe`). Checksums are below and in `SHA256SUMS.txt`.
- **Self-signed.** The installer, the programs and our two DLLs are signed with a self-signed certificate (subject `CN=Mint`), SHA-1 thumbprint `E8860C3A3CD5D358318CFBC74806672D886CEC37`. Windows does not trust it, so SmartScreen still warns and shows the publisher as unknown; the signature shows that the file was signed with that key and not changed afterwards. Check the SHA-256 (`Get-FileHash`), then `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`: `Thumbprint` must match and `Status` is expected to be `UnknownError`; `HashMismatch` or `NotSigned` means do not run the file. Do not import the certificate as a trusted root. Then choose More info, then Run anyway.
- **New: accounts, sponsoring and cloud sync, all optional.** You can use our cloud server to sync your settings, or never sign in; without signing in Melorb itself makes no network requests. Sign up with an e-mail code; a password is optional. Sponsor us: ¥99 for one year, paid once by scanning a WeChat Pay code shown in Melorb, no automatic renewal. Sponsors sync mixer scenes and a few preferences, keep earlier versions and recover deleted scenes for 30 days, and share a mixer scene with a share code that the first account to claim it keeps. Nothing audible is uploaded.
- **Changed: Vibe.** It was free and worked offline up to beta 5. From beta 6 it needs a signed-in sponsor account and a network connection, because the sentence is matched on Melorb's server (which does not store it).
- **Fixed:** ten small interface problems: the AI mailbox saying "Copied" before the text was written, the checked state of segmented controls, a shortcut still being recorded after leaving its section, the "no live track" notice with the on-screen piano, the name of the preview button, a singer job started elsewhere not found again, drag previews not taken back on cancel, Enter and Escape while an input method is composing, a late song list opening the song menu, and notices disappearing under a focused button. Also corrected: the default sound-library install is 15 libraries (336.5 MiB), and added devices add about 33 to 55 ms. See `CHANGELOG.md`.
- **Needs** the Microsoft Edge WebView2 Runtime (included in Windows 11). Windows N and KN need the Media Feature Pack.
- **Known limits:** the terms of service and the privacy notice for accounts are drafts, not final. Otherwise as in beta 5: nobody has listened critically to any output; not run by hand with a real MCP client; tested on one sound card; recording alignment, hardware MIDI keyboards and third-party VST3 instruments in songs unverified; the singer track is experimental, nobody has judged its sound good, and so far only Mandarin has been sung with a real voice. The README lists everything.

### 简体中文

Melorb 的第六个公开测试版：新增可选的账号、赞助和云同步，Vibe 有变化，并在 beta 5 上修了十处界面上的小问题。Windows 10 和 11（x64）上免费的音乐工作站和直播调音台，支持经 MCP 接入 AI agent。官网：https://link2theworld.github.io/melorb-app/

- **文件：**`Melorb-1.0.0-win64-setup.exe`（22.6 MB；安装包，按用户安装，不需要管理员权限，安装窗口有中文、英文和韩文）和 `Melorb-1.0.0-win64-portable.zip`（21.2 MB；解压后运行 `melorb_host.exe`）。校验值在下面，也在 `SHA256SUMS.txt` 里。
- **自签名。**安装包、各个程序和我们自己的两个 DLL 用一张自签名证书签名（主题 `CN=Mint`），SHA-1 指纹 `E8860C3A3CD5D358318CFBC74806672D886CEC37`。Windows 不信任它，所以 SmartScreen 仍会警告，发布者显示为未知；签名能说明文件是用这把密钥签的、签完后没有被改过。先核对 SHA-256（`Get-FileHash`），再运行 `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`：`Thumbprint` 必须一致，`Status` 预期是 `UnknownError`；如果是 `HashMismatch` 或 `NotSigned`，不要运行。不要把这张证书导入“受信任的根证书”。然后点“更多信息”，再点“仍要运行”。
- **新增：账号、赞助和云同步，都是可选的。**可以用我们的云服务器同步您的设置。不登录也行，不登录时 Melorb 自己不发任何网络请求。用邮箱验证码注册，密码可以再设。赞助我们：¥99 管一年，在 Melorb 里用微信支付扫码，一次付清，不自动续费。赞助者可以同步调音台场景和少数偏好，早先的版本和删掉的场景保留 30 天，还能用分享码把调音台场景发给别人，码绑定第一个收下它的账号。不上传任何声音。
- **变化：Vibe。**它到 beta 5 为止免费，也不用联网。从 beta 6 起需要登录赞助者账号并联网，因为你说的那一句话要在 Melorb 的服务器上匹配（服务器不保存这句话）。
- **修复：**十处界面上的小问题：AI 信箱在文字还没写进剪贴板时就显示“已复制”、分段选择控件的选中状态、离开分区后还在录入的快捷键、屏幕钢琴开着时的“没有实时轨”提醒、试听按钮的名称、在别处起的歌声任务找不回来、取消拖动时没有撤回预览、输入法组合文字时响应 Enter 和 Escape、迟到的歌曲列表弹出歌曲菜单、按钮有焦点时提示条自己消失。另外更正了文字：默认安装的声音库是 15 个（336.5 MiB），附加设备多约 33 到 55 ms。见 `CHANGELOG.md`。
- **需要** Microsoft Edge WebView2 运行时（Windows 11 自带）。Windows N 和 KN 版要先装“媒体功能包”。
- **已知限制：**账号的服务条款和隐私说明还是草稿，不是定稿。其余和 beta 5 相同：没有人认真听过任何输出；没有在真实的 MCP 客户端里手动跑过；只在一张声卡上测过；录音的落点、硬件 MIDI 键盘和歌里的第三方 VST3 乐器没有验证；歌声轨是实验性质，没有人评价它的声音好，真实音色目前只唱过普通话。完整清单见 README。

### 한국어

Melorb의 여섯 번째 공개 베타입니다. 선택 사항인 계정, 후원, 클라우드 동기화가 추가되었고, Vibe가 바뀌었으며, 베타 5 위에 화면의 작은 문제 열 가지를 고쳤습니다. Windows 10·11(x64)용 무료 음악 작업 도구이자 방송용 오디오 믹서이며, MCP로 AI 에이전트를 연결할 수 있습니다. 웹사이트: https://link2theworld.github.io/melorb-app/ko/

- **파일:** `Melorb-1.0.0-win64-setup.exe`(22.6 MB, 설치 파일, 사용자 단위, 관리자 권한 불필요, 설치 창은 중국어·영어·한국어)와 `Melorb-1.0.0-win64-portable.zip`(21.2 MB, 풀고 `melorb_host.exe` 실행). 체크섬은 아래와 `SHA256SUMS.txt`에 있습니다.
- **자체 서명.** 설치 파일, 프로그램, 직접 만든 DLL 두 개를 자체 서명 인증서(주체 `CN=Mint`)로 서명했고 SHA-1 지문은 `E8860C3A3CD5D358318CFBC74806672D886CEC37`입니다. Windows는 이 인증서를 신뢰하지 않으므로 SmartScreen은 계속 경고하고 게시자를 알 수 없다고 표시합니다. 서명은 파일이 그 키로 서명되었고 그 뒤에 바뀌지 않았다는 것을 보여 줍니다. SHA-256을 확인(`Get-FileHash`)한 뒤 `Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}`를 실행하세요. `Thumbprint`가 일치해야 하고 `Status`는 `UnknownError`가 정상입니다. `HashMismatch`나 `NotSigned`이면 실행하지 마세요. 이 인증서를 신뢰할 수 있는 루트 인증서로 가져오지 마세요. 그다음 "추가 정보"와 "실행"을 선택하세요.
- **새로운 것: 계정, 후원, 클라우드 동기화(모두 선택 사항).** 저희 클라우드 서버로 설정을 동기화할 수 있고, 로그인하지 않아도 됩니다. 로그인하지 않으면 Melorb 자체는 네트워크 요청을 보내지 않습니다. 이메일 인증 코드로 가입하며 비밀번호는 따로 설정할 수 있습니다. 후원하기: 1년에 ¥99이고, Melorb에 표시되는 QR 코드를 WeChat Pay로 스캔해 한 번 결제하며 자동으로 갱신되지 않습니다. 후원자는 믹서 장면과 몇 가지 환경설정을 동기화하고, 이전 버전과 지운 장면을 30일 동안 보관하며, 가장 먼저 받은 계정에 묶이는 공유 코드로 믹서 장면을 공유할 수 있습니다. 소리는 올리지 않습니다.
- **바뀐 것: Vibe.** beta 5까지 무료였고 오프라인에서도 쓸 수 있었습니다. beta 6부터는 로그인한 후원자 계정과 네트워크 연결이 필요합니다. 말한 문장을 Melorb 서버에서 맞춰 보기 때문입니다(서버는 그 문장을 저장하지 않습니다).
- **고친 것:** 화면의 작은 문제 열 가지입니다. 텍스트를 쓰기 전에 "복사했어요"가 뜨던 복사 버튼, 구간 선택 컨트롤의 선택 상태, 구역을 벗어난 뒤에도 입력 중이던 단축키, 화면 피아노가 열려 있을 때의 "실시간 트랙 없음" 안내, 미리 듣기 버튼의 이름, 다른 곳에서 시작한 노래 작업을 다시 찾지 못하던 문제, 취소해도 되돌려지지 않던 드래그 미리 보기, 입력기가 글자를 조합하는 중의 Enter와 Esc, 늦게 도착한 곡 목록이 곡 메뉴를 띄우던 문제, 포커스가 있는 버튼 아래에서 사라지던 알림입니다. 글도 바로잡았습니다. 기본으로 설치되는 사운드 라이브러리는 15개(336.5 MiB)이고, 추가 장치는 약 33~55 ms를 더합니다. `CHANGELOG.md`를 보세요.
- **필요한 것:** Microsoft Edge WebView2 런타임(Windows 11에는 들어 있음). Windows N·KN은 미디어 기능 팩이 먼저 필요합니다.
- **알려진 한계:** 계정의 이용약관과 개인정보 안내는 초안이며 확정본이 아닙니다. 그 밖에는 베타 5와 같습니다. 아무도 결과물을 제대로 들어 보지 못했고, 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 오디오 인터페이스 한 장에서만 테스트했습니다. 녹음 위치, 하드웨어 MIDI 키보드, 곡 안의 서드파티 VST3 악기는 확인하지 못했습니다. 노래 트랙은 실험 단계이며 소리가 좋다고 평가된 적은 없고, 실제 목소리로 불러 본 것은 지금까지 중국어(표준어)뿐입니다. 전체 목록은 README에 있습니다.

### SHA-256

<!-- SHA256 -->
```
0a1ebb4c6a80febd19e3e32878c204f070b59898df8465b2d8a8263c85ce8bdf  Melorb-1.0.0-win64-setup.exe
5104c12fd94bbba532e5929a40d0003ea6512a0aa1e61239ba8da414b98fa5f4  Melorb-1.0.0-win64-portable.zip
d11ab6aa05fa3653665463a3e483514149811f73e84a6c322e37cc0a6d04a698  fluidsynth-source-melorb-1.0.0.zip
```

`fluidsynth-source-melorb-1.0.0.zip` is the FluidSynth source as used in Melorb (LGPL-2.1-or-later). · FluidSynth 的对应源码。 · Melorb에 쓰인 FluidSynth 소스입니다.

Melorb supports ASIO®. ASIO is a registered trademark of Steinberg Media Technologies GmbH.
