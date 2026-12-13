[English](README.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko.md)

# Melorb: free DAW, AI music workstation and live-streaming audio mixer for Windows and macOS

Melorb (弥洛) is a free DAW and live-streaming audio mixer for Windows 10 and 11, and from public beta 8 for macOS on Apple silicon. It hosts VST3 plugins, has built-in noise suppression, and comes with an MCP server, so an AI agent such as Claude Code can compose and mix with you. Play, edit and record songs in its window, or mix a stream: games, music and voice chat in, one mix for OBS and one for your headphones out. Version 1.0.0 is a public beta, and Melorb is closed-source freeware.

Website: <https://link2theworld.github.io/melorb-app/en/> · [Release page](https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.7)

## Key facts

| | |
|---|---|
| What it is | A free DAW (music workstation) and live-streaming audio mixer |
| Version | 1.0.0, public beta |
| Platform | Windows 10 and 11, 64-bit (x64); macOS 26 or later on Apple silicon (from public beta 8) |
| Price and licence | Free for personal and commercial use; closed-source freeware, copyright YUSUHAO (Mint) |
| Accounts | Optional. Sponsoring is optional too: ¥99 for one year, paid once, no automatic renewal; it adds cloud sync, sharing and Vibe |
| Audio drivers | ASIO® and WASAPI on Windows; Core Audio on macOS |
| Plugins and instruments | VST3 effects and instruments, SFZ and SoundFont instruments, 16 built-in effect types |
| Noise suppression | Built-in min0ise voice denoiser (Windows only) |
| AI agents | MCP server `melorb_mcp.exe` with 57 tools, for any MCP client |
| Interface languages | Chinese, English, Korean |
| Self-signed | Windows does not trust the certificate, so SmartScreen warns; check the SHA-256 and the signer thumbprint (see below) |
| Signed on macOS | Apple Developer ID, notarized by Apple: macOS opens it without a warning |

## Download Melorb for Windows

- [Melorb-1.0.0-win64-setup.exe](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/Melorb-1.0.0-win64-setup.exe): installer, per user, no administrator rights needed; its window is in Chinese, English or Korean.
- [Melorb-1.0.0-win64-portable.zip](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/Melorb-1.0.0-win64-portable.zip): unzip anywhere and run `melorb_host.exe`.
- [SHA256SUMS.txt](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.7/SHA256SUMS.txt): the SHA-256 of the release files.
- [All releases](https://github.com/Link2theWorld/melorb-app/releases)

**Public beta, self-signed.** The files are signed with a self-signed certificate (subject `CN=Mint`, thumbprint `E8860C3A3CD5D358318CFBC74806672D886CEC37`). Windows does not trust it, so SmartScreen still warns and shows the publisher as unknown. Windows SmartScreen will probably show "Windows protected your PC" when you run the installer or `melorb_host.exe`. If you downloaded from the release page and the SHA-256 matches, choose **More info**, then **Run anyway**. A checksum shows the file is intact and is the one on the release page; it does not show who built it. The signature does show that the file was signed with the key whose thumbprint is above, and that it was not changed afterwards; it does not make the key trusted.

Check the file first, in PowerShell, in the folder you downloaded to, and compare with the matching line in `SHA256SUMS.txt`:

```powershell
Get-FileHash .\Melorb-1.0.0-win64-setup.exe -Algorithm SHA256
```

Then check the signature:

```powershell
Get-AuthenticodeSignature .\Melorb-1.0.0-win64-setup.exe | Format-List Status, @{n='Thumbprint';e={$_.SignerCertificate.Thumbprint}}
```

`Thumbprint` must be `E8860C3A3CD5D358318CFBC74806672D886CEC37`, and `Status` is expected to be `UnknownError` (Windows does not trust the root). `HashMismatch` (the file was changed) or `NotSigned`: do not run it. Do not import the certificate as a trusted root.

## Download Melorb for macOS

From public beta 8 there is a macOS version for Macs with Apple silicon, macOS 26 or later. It has its own release with only macOS files, built from newer code than Windows beta 7 (with 20 small fixes to the window pages); Windows stays at beta 7.

- [Melorb-1.0.0-macos-arm64.dmg](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/Melorb-1.0.0-macos-arm64.dmg): disk image; open it and drag Melorb into Applications.
- [Melorb-1.0.0-macos-arm64.zip](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/Melorb-1.0.0-macos-arm64.zip): the same app as a zip.
- [SHA256SUMS.txt](https://github.com/Link2theWorld/melorb-app/releases/download/v1.0.0-beta.8/SHA256SUMS.txt): the SHA-256 of the macOS release files.
- [macOS release page](https://github.com/Link2theWorld/melorb-app/releases/tag/v1.0.0-beta.8)

**Signed and notarized.** Melorb.app and every program in it are signed with an Apple Developer ID (`Developer ID Application: YU SUHAO (H24RQWGPPP)`) and notarized by Apple, so macOS opens it without a warning. In Terminal, compare the hash with the matching line in the `SHA256SUMS.txt` of the macOS release, and after installing check the app:

```sh
shasum -a 256 Melorb-1.0.0-macos-arm64.dmg
spctl --assess --verbose=2 /Applications/Melorb.app
```

`spctl` should print `accepted` and `source=Notarized Developer ID`.

## System requirements

- Windows 10 or 11, 64-bit (x64).
- The Microsoft Edge WebView2 Runtime for the window: included in Windows 11; on Windows 10 the installer tells you if it is missing but does not download it.
- Windows N and KN editions need the Media Feature Pack first.
- Per-app audio capture needs Windows 11, or Windows 10 build 20348 or later.
- macOS: macOS 26 or later on Apple silicon (M1 or newer); there is no version for Intel Macs. macOS asks for the microphone the first time a sound card input is opened. Per-app capture needs "System Audio Recording Only" in System Settings, Privacy & Security, Screen & System Audio Recording.

## Screenshots

![Melorb song page in its DAW look: transport bar, recording and MIDI controls, five tracks on a timeline, a log of the AI's changes and a device chain](assets/daw-en.webp)

![Melorb mix page: a blue Stream orb and a pink Monitor orb with game, music, voice chat and microphone sources](assets/mix-en.webp)

Both are from the interface in a browser preview with demo data: playback is simulated and the numbers are made up.

## What Melorb does

**Live rack for streaming**
- Two output orbs: Stream (what the audience hears) and Monitor (what you hear). 8 sources, 4 outputs, each source with its own effect chain per output.
- Per-app capture of games, music and voice chat through Windows process loopback.
- Ducking per output, VocalFlex (EQ, tube colour, compression and de-essing on one two-dimensional control), one-click voice clean-up, and a 180-second flashback on F9.
- Noise suppression: the built-in min0ise voice denoiser (reports 0 ms delay of its own; works at 44.1 and 48 kHz, and at other sample rates no noise reduction runs).
- A simple mode in a portrait window, with a microphone, a backing music and an effects lane.

**Song, arrange, record**
- Play a song in real time, edit notes and clips on a timeline, and record sound-card input and a MIDI keyboard into it, with count-in, metronome, punch range, loop recording and comping.
- Five starter templates that need no sound pack; SFZ, SoundFont and VST3 instruments if you add them.
- Import standard MIDI, WAV, FLAC and MP3; export WAV or FLAC finished to a target loudness.
- An experimental singer track: write a lyric on each note and a separate engine sings it in Mandarin, Cantonese or English. You install the engine yourself with `tools\singer\install.ps1` (about 7 GB, an NVIDIA graphics card and 64-bit Python 3.12), and no voices are included: you make one from a recording of a voice you have the right to use. Nobody has judged the sound good yet.

**Mixing and effects**
- 16 built-in effect types (gate, compressor, EQ, de-esser, vocal rider, reverb, delay, chorus, loudness maximiser, tube saturation, 24-band ProEQ, true-peak limiter, multiband compressor, stereo tool, transient shaper, linear-phase EQ) plus VST3 effects, each plugin in its own process.
- Sidechain, buses and sends, automation, offline render with a loudness report, analysis and mastering tools.

**AI agents over MCP**
- `melorb_mcp.exe` offers 57 MCP tools. An agent creates songs, writes notes as text, picks instruments, adds effects, renders, analyses and records, in batches of up to 48 kinds of edit that apply completely or not at all, with undo.
- The agent only reaches the folders you allow, cannot change your sound card or overwrite files, and everything it does shows in the window. Melorb has no text-to-music model: the agent uses the same tools a person would.

**Accounts, sponsoring and cloud sync (optional)**
- An account is optional: you can use our cloud server to sync your settings, or never sign in. Without signing in everything that existed before beta 6 keeps working, except Vibe (below), and Melorb itself makes no network requests (the optional sound libraries download only when you choose to install them). Sign up with a code sent to your e-mail; a password is optional; there is no third-party sign-in.
- Sponsor us: ¥99 for one year, paid once by scanning a WeChat Pay code shown in Melorb, with no automatic renewal. Sponsors sync mixer scenes and a few preferences across their computers, keep up to 30 earlier versions of each scene for 30 days, recover deleted scenes within 30 days, share a mixer scene with a share code that binds to the first account that claims it, and use Vibe tuning: say a sentence such as "warmer mic" and Melorb adjusts the sound.
- Nothing audible is uploaded: no recordings, flashback audio, song projects, sounds or voice files. When a year ends nothing on your computer changes; the cloud copy becomes read-only.
- **Vibe changed in beta 6.** It was free and worked offline. From beta 6 it needs a signed-in sponsor account and a network connection, because the sentence is matched on Melorb's server, which does not store it.

**Audio devices, multi-device card and ASIO®**
- Choose ASIO® or WASAPI on the device page. ASIO has the lowest delay; WASAPI shares the card with other programs.
- In WASAPI mode Melorb uses all Windows devices of one sound card together, and lets you add devices of other cards (up to 8), as one card. On the test machine an added output added about 43 to 47 ms, an added input about 33 ms and virtual devices about 45 to 55 ms: it is not the low-latency path.

![ASIO Compatible logo](assets/asio-compatible.png)

ASIO is a registered trademark of Steinberg Media Technologies GmbH. VST is a trademark of Steinberg Media Technologies GmbH.

## Quick start

1. Install Melorb (or unzip the portable zip) and start it from the Start menu (or `melorb_host.exe`). The first run asks for the language: Chinese, English or Korean. On a Mac, drag Melorb.app into Applications and open it.
2. Open **Settings**, then **Sound devices**, and choose your audio interface. The window says in colour whether hearing yourself is fast.
3. To let an AI agent in, follow the next section.
4. Optional sounds for the SFZ and SoundFont instruments: run `powershell -ExecutionPolicy Bypass -File tools\get-sounds.ps1` yourself (15 libraries, about 336.5 MiB, CC0, CC BY and MIT). Melorb itself downloads nothing. The script is for Windows; on a Mac, put sound libraries into `~/Library/Application Support/Melorb/sounds` yourself.

## Connect an AI agent to Melorb (MCP server)

`melorb_mcp.exe` sits next to `melorb_host.exe` and is Melorb's MCP server. Register it in your MCP client, for example Claude Code. This is your own step; Melorb never edits a client's configuration:

```json
{ "mcpServers": { "melorb": { "command": "C:\\path\\to\\melorb_mcp.exe", "args": ["--work", "D:\\audio"] } } }
```

`--work` is a folder the agent may use and can be repeated. To let the agent adjust the live rack or record, start the window with `melorb_host.exe --agent`. The agent then creates songs, writes notes as text, adds effects, renders, analyses and records through the 57 tools, and you see every change in the window and can undo it.

On a Mac the server is `/Applications/Melorb.app/Contents/MacOS/melorb_mcp` (use it as the `command`), and the window with the agent link is `/Applications/Melorb.app/Contents/MacOS/Melorb --agent`.

## Current status and known limits

This is a public beta. The state on 2026-12-03:

- Vibe changed: from beta 6 it needs a signed-in sponsor account and a network connection (it was free and offline up to beta 5).
- The terms of service and the privacy notice for accounts are drafts, not final.
- Nobody has listened critically to any output: processors, instruments, templates, mastering, recordings, noise suppression.
- Not yet run by hand with a real MCP client; only scripts and simulated clients connected.
- Real-hardware tests used one sound card (Antelope Zen Quadro, ASIO and WASAPI) and virtual cables. A physical microphone, long sessions, other cards and the acoustic round-trip delay were not tested.
- Recording alignment and latency compensation are unverified (the card input was digital silence in the runs). No hardware MIDI keyboard was tried; real third-party VST3 instruments inside songs were never run.
- The multi-device card was tested on one machine at 48 kHz. Unplugging cards, other sample rates and faulty added devices are not verified.
- min0ise was measured on a test set and on one sound card, not listened to; many sources, 64-frame buffers and 96 kHz were not tested.
- The singer track is experimental. It needs the optional engine and your own recording of a voice you may use, and no voices are included. Nobody has judged its sound good; the only verdict so far was unfavourable. So far only Mandarin has been sung with a real voice, English only briefly, and Cantonese never. A render or sing job started through `melorb_mcp.exe` belongs to that process, so a client that starts a new process for every call cannot poll it.
- Known limits: with plugins in a song, editing while playing cuts sounding notes and reverb tails; playback starts about 0.1 s late; the metronome has no volume control.
- The macOS version (public beta 8) was checked with automated tests only: it has not been used with a real sound card, per-app capture has not been tried with real sound, and plugin editors have only been opened off screen. It has no min0ise denoiser and no ASIO, and the install scripts for sounds and the singer engine are Windows only.
- Not in this release: text-to-music (by design), pitch correction, multitrack alignment, convolution reverb, MP3 and Opus export. The default sound pack has no concert grand, Rhodes, choir, acoustic bass or steel-string guitar.

## FAQ

- **Is it free?** Yes, to download and use, for personal and commercial work. Sponsoring is optional: ¥99 for one year, paid once with no automatic renewal, buys cloud sync, sharing and Vibe tuning (see above).
- **Do I need an account?** No. Without signing in everything that existed before beta 6 keeps working and Melorb itself makes no network requests, except Vibe. An account is made with an e-mail code, and you can set a password.
- **Why does Vibe need me to sign in?** Up to beta 5 Vibe was free and worked offline. From beta 6 it needs a signed-in sponsor account and a network connection, because the sentence you say is matched on Melorb's server. The server does not store the sentence.
- **Is it safe to run?** The files are self-signed (thumbprint `E8860C3A3CD5D358318CFBC74806672D886CEC37`), which Windows does not trust, so SmartScreen warns. Download only from this repository's release page and check the SHA-256 as above. The macOS version is signed with an Apple Developer ID and notarized by Apple.
- **Which AI clients connect?** Any MCP client can register `melorb_mcp.exe`; Claude Code and Antigravity are named in the documentation. None has been run by hand yet.
- **Can I use several outputs of one audio interface at once?** Yes, in WASAPI mode (see the multi-device card above). Use ASIO when you need low delay.
- **Is Melorb a VST3 host?** Yes. It loads VST3 effects and instruments, and each plugin runs in its own process.
- **Can I use it as a mixer for OBS?** Melorb started as a live-streaming mixer: it takes games, music and voice chat in per app, mixes them for OBS, and lets you hear yourself in your headphones.
- **Does it remove background noise?** Yes: the built-in min0ise voice denoiser, which works at 44.1 and 48 kHz. Nobody has listened critically to it yet (see the limits above).
- **Does it make a whole song from one sentence?** No, by design. The agent works step by step with tools you can see and undo.
- **Is there a macOS version?** Yes, from public beta 8, for Apple silicon and macOS 26 or later (see "Download Melorb for macOS"). It uses Core Audio and has no min0ise denoiser and no ASIO.

More questions are answered on the website: <https://link2theworld.github.io/melorb-app/en/#faq>.

## Feedback

Please open an issue in this repository: <https://github.com/Link2theWorld/melorb-app/issues/new/choose>. Include your Windows or macOS version, your audio interface, whether you use WASAPI or ASIO, and the content of `VERSION.txt` from the Melorb folder (on a Mac, say that it is public beta 8).

## Cite Melorb

Suggested citation: Melorb (弥洛), version 1.0.0 public beta, by YUSUHAO (Mint). <https://link2theworld.github.io/melorb-app/> (last updated 2026-12-03). GitHub's "Cite this repository" button uses `CITATION.cff`. For AI assistants, the website also has a short fact sheet, <https://link2theworld.github.io/melorb-app/llms.txt>, and a longer one in three languages, <https://link2theworld.github.io/melorb-app/llms-full.txt>.

## Licence

Melorb is closed-source freeware, copyright YUSUHAO (Mint). It is free to use for personal and commercial work under its end-user licence (the `LICENSE` file in the release files and in this repository), which does not allow modifying, decompiling, reverse engineering or redistributing it. Third-party components keep their own licences, listed in `THIRD-PARTY-NOTICES.md`. FluidSynth ships as a replaceable `libfluidsynth-3.dll` under the LGPL-2.1-or-later; its source as used in Melorb is attached to the release as `fluidsynth-source-melorb-1.0.0.zip`, and can also be requested from the author as `LICENSE` section 4 describes.

## 联系 · Contact

问题和建议请提 [Issue](https://github.com/Link2theWorld/melorb-app/issues)，也欢迎 Pull Request；其他事情请发邮件到 [i@fand.dev](mailto:i@fand.dev)。

Questions and suggestions: open an [issue](https://github.com/Link2theWorld/melorb-app/issues); pull requests are welcome. Anything else: [i@fand.dev](mailto:i@fand.dev).
