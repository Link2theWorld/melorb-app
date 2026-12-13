[English](README.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko.md)

# Melorb: 무료 DAW, AI 작곡, 방송용 오디오 믹서 (Windows·macOS)

Melorb(弥洛)는 Windows 10·11용(공개 베타 8부터는 Apple 실리콘 Mac용도 있음) 무료 DAW(음악 작업 도구)이자 방송용 오디오 믹서입니다. VST3 플러그인을 불러 쓸 수 있고, 노이즈 제거가 내장되어 있으며, MCP 서버가 들어 있어서 Claude Code 같은 MCP 지원 AI 에이전트와 함께 작곡하고 믹싱할 수 있습니다. 창에서 곡을 재생하고 편집하고 녹음할 수 있고, 방송 믹싱도 됩니다. 게임·음악·음성 채팅을 받아 OBS로 보낼 믹스와 내 헤드폰용 믹스를 따로 만듭니다. 1.0.0은 공개 베타이며, Melorb는 소스를 공개하지 않는 무료 소프트웨어입니다.

웹사이트: <https://link2theworld.github.io/melorb-app/ko/> · [릴리스 페이지](https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.7)

## 핵심 정보

| | |
|---|---|
| 무엇인가 | 무료 DAW(음악 작업 도구)이자 방송용 오디오 믹서 |
| 버전 | 1.0.0, 공개 베타 |
| 플랫폼 | Windows 10·11, 64비트(x64). macOS 26 이상, Apple 실리콘(공개 베타 8부터) |
| 가격과 라이선스 | 개인·상업 용도 모두 무료. 소스를 공개하지 않는 무료 소프트웨어, 저작권 YUSUHAO(Mint) |
| 계정 | 선택 사항. 후원도 선택입니다. 1년에 ¥99, 한 번 결제, 자동 갱신 없음. 클라우드 동기화, 공유, Vibe를 쓸 수 있습니다 |
| 오디오 드라이버 | ASIO®, WASAPI |
| 플러그인과 악기 | VST3 이펙트와 악기, SFZ·SoundFont 악기, 내장 이펙트 16종 |
| 노이즈 제거 | 내장 min0ise 음성 노이즈 제거 |
| AI 에이전트 | MCP 서버 `melorb_mcp.exe`, 도구 57개, 모든 MCP 클라이언트에서 사용 |
| 화면 언어 | 중국어, 영어, 한국어 |
| 자체 서명 | Windows가 이 인증서를 신뢰하지 않아 SmartScreen이 경고함. SHA-256과 서명 지문을 확인하세요(아래 참고) |

## Melorb 다운로드 (Windows)

- [Melorb-1.0.0-win64-setup.exe](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/Melorb-1.0.0-win64-setup.exe): 설치 파일. 사용자 단위로 설치되며 관리자 권한이 필요 없고, 설치 창은 중국어·영어·한국어로 볼 수 있습니다.
- [Melorb-1.0.0-win64-portable.zip](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/Melorb-1.0.0-win64-portable.zip): 설치 없이 쓰는 압축 파일. 풀고 `melorb_host.exe`를 실행하세요.
- [SHA256SUMS.txt](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/SHA256SUMS.txt): 릴리스 파일의 SHA-256 값.
- [모든 릴리스](https://github.com/Link2theWorld/melorb-app/releases)

**공개 베타이며 자체 서명입니다.** 파일은 자체 서명 인증서(주체 `CN=Mint`, 지문 `E8860C3A3CD5D358318CFBC74806672D886CEC37`)로 서명했습니다. Windows는 이 인증서를 신뢰하지 않으므로 SmartScreen은 계속 경고하고 게시자를 알 수 없다고 표시합니다. 설치 파일이나 `melorb_host.exe`를 실행하면 Windows SmartScreen이 "Windows에서 PC를 보호했습니다" 같은 화면을 띄울 가능성이 높습니다. 릴리스 페이지에서 받은 파일이고 SHA-256 값이 일치한다면 **추가 정보**를 누른 뒤 **실행**을 선택하세요. 체크섬은 파일이 온전하고 릴리스 페이지의 파일과 같다는 것만 보여 줍니다. 누가 빌드했는지는 보여 주지 못합니다. 서명은 위 지문의 키로 서명했고 그 뒤에 바뀌지 않았다는 것을 보여 줄 뿐, 그 키를 신뢰할 수 있게 만들지는 않습니다.

먼저 파일을 확인하세요. PowerShell에서 파일을 받은 폴더로 이동해 아래 명령을 실행하고, `SHA256SUMS.txt`에서 같은 파일 이름이 적힌 줄과 비교합니다.

```powershell
Get-FileHash .\Melorb-1.0.0-win64-setup.exe -Algorithm SHA256
```

그다음 서명을 확인합니다.

```powershell
Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}
```

`Thumbprint`는 `E8860C3A3CD5D358318CFBC74806672D886CEC37`이어야 하고 `Status`는 `UnknownError`가 정상입니다(Windows가 루트 인증서를 신뢰하지 않음). `HashMismatch`(파일이 바뀜)나 `NotSigned`(서명 없음)이면 실행하지 마세요. 이 인증서를 신뢰할 수 있는 루트 인증서로 가져오지 마세요.

## Melorb 다운로드 (macOS)

공개 베타 8부터 Apple 실리콘 Mac용 macOS 버전이 있으며, macOS 26 이상이 필요합니다. macOS 파일만 담은 별도 릴리스이고, Windows 베타 7보다 새 코드로 빌드했습니다(창 화면의 작은 수정 20개 포함). Windows는 베타 7 그대로입니다.

- [Melorb-1.0.0-macos-arm64.dmg](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/Melorb-1.0.0-macos-arm64.dmg): 디스크 이미지. 열어서 Melorb를 "응용 프로그램"으로 끌어 놓으세요.
- [Melorb-1.0.0-macos-arm64.zip](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/Melorb-1.0.0-macos-arm64.zip): 같은 앱의 압축 파일.
- [SHA256SUMS.txt](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/SHA256SUMS.txt): macOS 릴리스 파일의 SHA-256 값.
- [macOS 릴리스 페이지](https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.8)

**서명과 공증.** Melorb.app과 그 안의 모든 프로그램은 Apple Developer ID(`Developer ID Application: YU SUHAO (H24RQWGPPP)`)로 서명했고 Apple의 공증을 받았으므로 macOS가 경고 없이 엽니다. 터미널에서 해시를 macOS 릴리스의 `SHA256SUMS.txt`에서 해당 줄과 비교하고, 설치한 뒤 앱을 확인하세요.

```sh
shasum -a 256 Melorb-1.0.0-macos-arm64.dmg
spctl --assess --verbose=2 /Applications/Melorb.app
```

`spctl`은 `accepted`와 `source=Notarized Developer ID`를 보여야 합니다.

## 시스템 요구 사항

- Windows 10 또는 11, 64비트(x64).
- 창을 띄우려면 Microsoft Edge WebView2 런타임이 필요합니다. Windows 11에는 들어 있고, Windows 10에서 없으면 설치 프로그램이 알려 주지만 내려받지는 않습니다.
- Windows N·KN 에디션은 먼저 미디어 기능 팩을 설치해야 합니다.
- 앱별 소리 캡처는 Windows 11 또는 Windows 10 빌드 20348 이상에서 됩니다.

- macOS: macOS 26 이상, Apple 실리콘(M1 이후) Mac. Intel Mac용 버전은 없습니다. 오디오 인터페이스 입력을 처음 열 때 macOS가 마이크 권한을 묻습니다. 앱별 캡처에는 "시스템 설정 > 개인정보 보호 및 보안 > 화면 및 시스템 오디오 녹음"에서 "시스템 오디오 녹음만" 허용이 필요합니다.

## 화면

![DAW 모양으로 본 Melorb 작곡 화면: 재생 컨트롤, 녹음·MIDI 컨트롤, 타임라인의 다섯 트랙, AI가 바꾼 내용의 기록, 장치 체인](assets/daw-ko.webp)

![Melorb 믹싱 화면: 게임·음악·음성 채팅·마이크 소스가 들어 있는 파란 Stream 버블과 분홍 Monitor 버블](assets/mix-ko.webp)

두 화면 모두 브라우저 미리보기의 데모 데이터입니다. 재생은 흉내일 뿐이고 숫자도 가짜입니다.

## Melorb로 할 수 있는 일

**방송용 믹서 랙**
- 출력 버블 두 개: Stream은 시청자가 듣는 소리, Monitor는 내가 듣는 소리입니다. 소스 8개, 출력 4개이며 소스마다 출력별로 자기 이펙트 체인이 있습니다.
- Windows 프로세스 루프백으로 게임·음악·음성 채팅을 앱별로 캡처합니다.
- 출력마다 따로 더킹, VocalFlex(EQ·진공관 색채·컴프레서·디에싱을 2차원 컨트롤 하나로), 한 번에 목소리 정리, F9로 최근 180초 플래시백.
- 노이즈 제거: 내장 min0ise 음성 노이즈 제거(자체 지연 없음, 0 ms 보고. 44.1·48 kHz에서 동작하며 다른 샘플레이트에서는 노이즈 제거가 꺼집니다).
- 간편 모드: 세로형 창에 마이크·반주·효과음 세 줄.

**작곡·편곡·녹음**
- 곡을 실시간으로 재생하고, 타임라인에서 음표와 클립을 편집하고, 오디오 인터페이스 입력과 MIDI 키보드를 녹음합니다. 카운트인, 메트로놈, 펀치 범위, 루프 녹음, 콤핑을 지원합니다.
- 음색 팩 없이 쓰는 시작용 템플릿 5개. 라이브러리를 설치하면 SFZ, SoundFont, VST3 악기도 쓸 수 있습니다.
- 표준 MIDI, WAV, FLAC, MP3를 가져오고, WAV나 FLAC로 목표 라우드니스에 맞춰 내보냅니다.
- 실험 단계의 노래 트랙: 음표마다 가사를 쓰면 따로 설치하는 엔진이 중국어(표준어)·광둥어·영어로 불러 줍니다. 엔진은 `tools\singer\install.ps1`을 직접 실행해 설치해야 하고(약 7 GB, NVIDIA 그래픽 카드와 64비트 Python 3.12 필요) 목소리는 들어 있지 않으니, 사용할 권리가 있는 목소리를 녹음해 직접 만들어야 합니다. 소리가 좋다고 평가된 적은 아직 없습니다.

**믹싱과 이펙트**
- 내장 이펙트 16종(게이트, 컴프레서, EQ, 디에서, 보컬 라이더, 리버브, 딜레이, 코러스, 라우드니스 맥시마이저, 진공관 새추레이션, 24밴드 ProEQ, 트루 피크 리미터, 멀티밴드 컴프레서, 스테레오 도구, 트랜지언트 셰이퍼, 리니어 페이즈 EQ)과 VST3 이펙트. 플러그인은 각자 별도 프로세스에서 돕니다.
- 사이드체인, 버스와 센드, 오토메이션, 라우드니스 보고서가 붙는 오프라인 렌더링, 분석·마스터링 도구.

**MCP로 AI 에이전트 연결**
- `melorb_mcp.exe`가 MCP 도구 57개를 제공합니다. 에이전트는 곡을 만들고, 음표를 텍스트로 쓰고, 악기를 고르고, 이펙트를 걸고, 렌더링·분석·녹음을 합니다. 편집은 최대 48가지 작업을 묶음 단위로 전부 적용하거나 전혀 적용하지 않으며, 되돌릴 수 있습니다.
- 에이전트는 허락한 폴더만 만질 수 있고, 오디오 인터페이스를 바꾸거나 파일을 덮어쓸 수 없으며, 하는 일은 모두 창에 보입니다. Melorb에는 텍스트로 음악을 만드는 모델이 없고, 에이전트는 사람과 같은 도구를 씁니다.

**계정, 후원, 클라우드 동기화(선택 사항)**
- 계정은 선택 사항입니다. 저희 클라우드 서버로 설정을 동기화할 수 있고, 로그인하지 않아도 Melorb는 Vibe를 빼고 그대로 쓸 수 있습니다. 로그인하지 않으면 beta 6 이전부터 있던 기능은 그대로 쓸 수 있고 Melorb 자체는 네트워크 요청도 보내지 않습니다(선택 사항인 사운드 라이브러리는 설치를 선택했을 때만 내려받습니다). 이메일로 받은 인증 코드로 가입하며 비밀번호는 따로 설정할 수 있습니다. 다른 서비스 계정으로 로그인하는 방식은 없습니다.
- 후원하기: 1년에 ¥99이고, Melorb에 표시되는 QR 코드를 WeChat Pay로 스캔해 한 번 결제합니다. 자동으로 갱신되지 않습니다. 후원자는 여러 컴퓨터 사이에서 믹서 장면과 몇 가지 환경설정을 동기화하고, 장면마다 이전 버전을 최대 30개까지 30일 동안 보관하며, 지운 장면을 30일 안에 복구할 수 있습니다. 가장 먼저 받은 계정에 묶이는 공유 코드로 믹서 장면을 공유할 수 있고, Vibe 튜닝도 쓸 수 있습니다. "마이크를 따뜻하게"처럼 한 문장을 말하면 Melorb가 소리를 조절합니다.
- 소리는 올리지 않습니다. 녹음, 최근 180초 저장 오디오, 곡 프로젝트, 음색, 음성 파일은 올리지 않습니다. 후원 기간이 1년 지나도 컴퓨터에 있는 것은 아무것도 바뀌지 않고, 클라우드에 있는 사본은 읽기 전용이 됩니다.
- **beta 6에서 Vibe가 바뀌었습니다.** 예전에는 무료였고 오프라인에서도 쓸 수 있었습니다. beta 6부터는 로그인한 후원자 계정과 네트워크 연결이 필요합니다. 말한 문장을 Melorb 서버에서 맞춰 보기 때문이며, 서버는 그 문장을 저장하지 않습니다.

**오디오 장치, 멀티 장치 카드, ASIO®**
- 장치 화면에서 ASIO®와 WASAPI 중에 고릅니다. ASIO는 지연이 가장 짧고, WASAPI는 다른 프로그램과 인터페이스를 같이 쓸 수 있습니다.
- WASAPI 모드에서 Melorb는 같은 카드의 Windows 장치를 모두 카드 한 장처럼 묶어 쓰고, 다른 카드의 장치도 최대 8개까지 더할 수 있습니다. 테스트 컴퓨터에서 추가 출력은 약 43~47 ms, 추가 입력은 약 33 ms, 가상 장치는 약 45~55 ms가 더해졌습니다. 레이턴시가 낮은 길은 아닙니다.

![ASIO Compatible 로고](assets/asio-compatible.png)

ASIO is a registered trademark of Steinberg Media Technologies GmbH. (ASIO는 Steinberg Media Technologies GmbH의 등록 상표입니다.) VST는 Steinberg Media Technologies GmbH의 상표입니다.

## 빠른 시작

1. Melorb를 설치하거나 압축 파일을 풀고, 시작 메뉴(또는 `melorb_host.exe`)에서 실행합니다. 처음 실행하면 언어를 묻습니다: 中文, English, 한국어. Mac에서는 Melorb.app을 "응용 프로그램"으로 끌어 놓고 엽니다.
2. **설정**의 **소리 장치**에서 오디오 인터페이스를 고릅니다. 내 목소리를 듣는 지연이 짧은지 창이 신호등 색으로 알려 줍니다.
3. AI 에이전트를 연결하려면 다음 절을 보세요.
4. 선택: SFZ·SoundFont 악기용 음색 라이브러리는 `powershell -ExecutionPolicy Bypass -File tools\get-sounds.ps1`을 직접 실행해 설치합니다(라이브러리 15개, 약 336.5 MiB, CC0·CC BY·MIT). Melorb 자체는 아무것도 내려받지 않습니다. 이 스크립트는 Windows용이므로, Mac에서는 음색 라이브러리를 `~/Library/Application Support/Melorb/sounds`에 직접 넣으세요.

## AI 에이전트를 Melorb에 연결하기 (MCP 서버)

`melorb_mcp.exe`는 `melorb_host.exe`와 같은 폴더에 있으며 Melorb의 MCP 서버입니다. Claude Code 같은 MCP 클라이언트에 등록하세요. 이 단계는 사용자가 직접 하며, Melorb는 클라이언트 설정을 바꾸지 않습니다.

```json
{ "mcpServers": { "melorb": { "command": "C:\\path\\to\\melorb_mcp.exe", "args": ["--work", "D:\\audio"] } } }
```

`--work`는 에이전트가 쓸 수 있는 폴더이며 여러 번 쓸 수 있습니다. 에이전트가 라이브 랙을 조정하거나 녹음하게 하려면 `melorb_host.exe --agent`로 창을 시작합니다. 연결하면 에이전트는 도구 57개로 곡을 만들고, 음표를 텍스트로 쓰고, 이펙트를 걸고, 렌더링·분석·녹음을 합니다. 하는 일은 모두 창에 보이고 되돌릴 수 있습니다.

Mac에서 서버는 `/Applications/Melorb.app/Contents/MacOS/melorb_mcp`이고(`command`에 넣으세요), 에이전트 연결이 있는 창은 `/Applications/Melorb.app/Contents/MacOS/Melorb --agent`로 시작합니다.

## 현재 상태와 알려진 한계

공개 베타입니다. 2026-12-03 기준입니다.

- Vibe가 바뀌었습니다. beta 6부터는 로그인한 후원자 계정과 네트워크 연결이 필요합니다(beta 5까지는 무료였고 오프라인에서도 쓸 수 있었습니다).
- 계정의 이용약관과 개인정보 안내는 초안이며 확정본이 아닙니다.
- 아무도 결과물을 제대로 들어 보지 못했습니다. 프로세서, 악기, 템플릿, 마스터링, 녹음, 노이즈 제거 모두 그렇습니다.
- 실제 MCP 클라이언트로 직접 돌려 보지 못했고, 스크립트와 가상 클라이언트만 연결해 봤습니다.
- 실제 장비 테스트는 오디오 인터페이스 한 장(Antelope Zen Quadro, ASIO와 WASAPI)과 가상 케이블뿐입니다. 실제 마이크, 장시간 사용, 다른 카드, 소리 왕복 레이턴시는 재지 못했습니다.
- 녹음이 놓이는 위치와 레이턴시 보정은 확인하지 못했습니다(테스트 때 입력이 디지털 무음이었습니다). 하드웨어 MIDI 키보드는 써 보지 못했고, 곡 안의 서드파티 VST3 악기는 돌려 본 적이 없습니다.
- 멀티 장치 카드는 한 대의 컴퓨터에서 48 kHz로만 테스트했습니다. 카드 뽑기, 다른 샘플레이트, 추가 장치의 고장은 확인하지 못했습니다.
- min0ise는 테스트 세트와 인터페이스 한 장에서 재 봤을 뿐 들어 보지는 못했습니다. 소스 여러 개, 64프레임 버퍼, 96 kHz는 테스트하지 못했습니다.
- 노래 트랙은 실험 단계입니다. 따로 설치하는 선택 엔진과, 사용할 권리가 있는 목소리를 직접 녹음한 파일이 필요하며 목소리는 들어 있지 않습니다. 소리가 좋다고 평가된 적은 없고, 지금까지 나온 유일한 평가는 좋지 않다는 것이었습니다. 지금까지 실제 목소리로 불러 본 것은 중국어(표준어)뿐이고, 영어는 잠깐만 해 보았으며 광둥어는 한 번도 해 보지 않았습니다. `melorb_mcp.exe`로 시작한 렌더링이나 노래 작업은 그 프로세스에 속하므로, 호출마다 새 프로세스를 띄우는 클라이언트는 진행 상황을 조회할 수 없습니다.
- 알려진 한계: 곡에 플러그인이 있으면 재생 중 편집할 때 울리는 음과 리버브 꼬리가 끊깁니다. 재생은 약 0.1초 늦게 시작하고, 메트로놈에는 볼륨 조절이 없습니다.
- macOS 버전(공개 베타 8)은 자동 테스트로만 확인했습니다. 실제 오디오 인터페이스로는 아직 써 보지 않았고, 앱별 캡처는 실제 소리로 시험하지 않았으며, 플러그인 편집기는 화면 밖에서만 열어 봤습니다. min0ise 노이즈 제거와 ASIO는 없고, 음색과 노래 엔진 설치 스크립트는 Windows용뿐입니다.
- 이번 버전에 없는 것: 텍스트로 곡 만들기(의도적), 피치 보정, 멀티트랙 정렬, 컨볼루션 리버브, MP3·Opus 내보내기. 기본 음색 팩에는 콘서트 그랜드 피아노, 로즈, 합창, 어쿠스틱 베이스, 스틸 기타가 없습니다.

## 자주 묻는 질문

- **무료인가요?** 네, 내려받아 쓰는 것은 무료이며 개인과 상업 용도 모두 가능합니다. 후원은 선택 사항입니다. 1년에 ¥99를 한 번 결제하며 자동으로 갱신되지 않고, 클라우드 동기화, 공유, Vibe 튜닝을 쓸 수 있습니다(위 참고).
- **계정이 꼭 필요한가요?** 아니요. 로그인하지 않으면 beta 6 이전부터 있던 기능은 그대로 쓸 수 있고 Melorb 자체는 네트워크 요청도 보내지 않습니다. Vibe는 예외입니다. 계정은 이메일 인증 코드로 만들고, 비밀번호는 따로 설정할 수 있습니다.
- **Vibe는 왜 이제 로그인이 필요한가요?** Vibe는 beta 5까지 무료였고 오프라인에서도 쓸 수 있었습니다. beta 6부터는 로그인한 후원자 계정과 네트워크 연결이 필요합니다. 말한 문장을 Melorb 서버에서 맞춰 보기 때문이며, 서버는 그 문장을 저장하지 않습니다.
- **실행해도 안전한가요?** 파일은 자체 서명(지문 `E8860C3A3CD5D358318CFBC74806672D886CEC37`)이라 Windows가 신뢰하지 않으므로 SmartScreen이 경고합니다. 이 저장소의 릴리스 페이지에서만 받고 위 방법으로 SHA-256을 확인하세요.
- **어떤 AI 클라이언트가 연결되나요?** MCP를 지원하는 클라이언트라면 `melorb_mcp.exe`를 등록할 수 있습니다. 문서에는 Claude Code와 Antigravity가 적혀 있고, 실제 클라이언트로 직접 돌려 본 적은 아직 없습니다.
- **오디오 인터페이스 하나의 출력을 여러 개 동시에 쓸 수 있나요?** WASAPI 모드에서는 가능합니다(위의 멀티 장치 카드). 낮은 지연이 필요하면 ASIO를 쓰세요.
- **VST3 호스트로 쓸 수 있나요?** 네. VST3 이펙트와 악기를 불러올 수 있고, 플러그인은 각자 별도 프로세스에서 돕니다.
- **OBS 방송용 믹서로 쓸 수 있나요?** Melorb는 방송용 믹서로 시작했습니다. 게임·음악·음성 채팅을 앱별로 받아 믹스해서 OBS로 보내고, 헤드폰으로는 내 목소리를 들을 수 있습니다.
- **배경 노이즈를 없애 주나요?** 내장 min0ise 음성 노이즈 제거가 있고 44.1·48 kHz에서 동작합니다. 아직 아무도 제대로 들어 보지 못했습니다(위의 한계 참고).
- **한 문장으로 곡 전체를 만들어 주나요?** 아니요, 의도적으로 뺐습니다. 에이전트는 보고 되돌릴 수 있는 도구로 한 단계씩 작업합니다.
- **macOS 버전이 있나요?** 공개 베타 8부터 Apple 실리콘, macOS 26 이상용이 있습니다("Melorb 다운로드 (macOS)" 참고). Core Audio를 쓰며 min0ise 노이즈 제거와 ASIO는 없습니다.

더 많은 질문은 웹사이트에 있습니다: <https://link2theworld.github.io/melorb-app/ko/#faq>.

## 피드백

이 저장소에 이슈를 남겨 주세요: <https://github.com/Link2theWorld/melorb-app/issues/new/choose>. Windows 또는 macOS 버전, 오디오 인터페이스, WASAPI와 ASIO 중 무엇을 쓰는지, Melorb 폴더의 `VERSION.txt` 내용(Mac에서는 공개 베타 8이라는 것)을 함께 적어 주세요.

## Melorb 인용하기

인용 예시: Melorb(弥洛), 1.0.0 공개 베타, 제작 YUSUHAO(Mint). <https://link2theworld.github.io/melorb-app/> (2026-12-03 업데이트). GitHub의 "Cite this repository" 버튼은 `CITATION.cff`를 사용합니다. AI 어시스턴트를 위해 웹사이트에는 짧은 사실 정리 <https://link2theworld.github.io/melorb-app/llms.txt>와 중국어·영어·한국어로 된 긴 정리 <https://link2theworld.github.io/melorb-app/llms-full.txt>도 있습니다.

## 라이선스

Melorb는 소스를 공개하지 않는 무료 소프트웨어이며 저작권은 YUSUHAO(Mint)에게 있습니다. 최종 사용자 라이선스(릴리스 파일과 이 저장소의 `LICENSE` 파일)에 따라 개인과 상업 용도로 무료로 쓸 수 있고, 수정·디컴파일·리버스 엔지니어링·재배포는 허용되지 않습니다. 서드파티 구성 요소는 각자의 라이선스를 따르며 `THIRD-PARTY-NOTICES.md`에 나와 있습니다. FluidSynth는 LGPL-2.1-or-later로 교체할 수 있는 `libfluidsynth-3.dll`로 제공되며, Melorb에 쓰인 소스는 릴리스에 `fluidsynth-source-melorb-1.0.0.zip`으로 첨부되어 있으며, `LICENSE` 4조에 따라 제작자에게 요청할 수도 있습니다.
