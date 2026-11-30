<p align="center"><img src="replynoti.png" width="96" alt="ReplyNoti logo"></p>
<h1 align="center">ReplyNoti</h1>
<p align="center"><strong>Your reply is ready.</strong><br>Get notified when the ChatGPT Windows desktop app finishes generating a reply in Chat mode.</p>
<p align="center">English · <a href="README.md">한국어</a></p>
<p align="center">
<a href="https://github.com/1wxxk/replynoti-for-chatgpt/actions/workflows/ci.yml"><img src="https://github.com/1wxxk/replynoti-for-chatgpt/actions/workflows/ci.yml/badge.svg" alt="Windows CI"></a>
<img src="https://img.shields.io/badge/Windows-11%20x64-3265E6" alt="Windows 11 x64">
<img src="https://img.shields.io/badge/status-experimental%20beta-orange" alt="Experimental beta">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT"></a>
</p>

Start a reply, switch to another task, and let ReplyNoti tell you when generation appears to end. No API key, extra account, or browser extension required.

> **Unofficial, experimental beta.** Not affiliated with or endorsed by OpenAI. ReplyNoti is a separate Windows utility, not a replacement ChatGPT client. Detection is best effort.

> [!IMPORTANT]
> **ReplyNoti is exclusively for the ChatGPT Windows desktop app.**
> Only Chat mode in the installed official app is supported. Browser-based ChatGPT (chatgpt.com), macOS and mobile apps, and Codex mode are not supported.

## Download

[**Windows Setup EXE (recommended)**](https://github.com/1wxxk/replynoti-for-chatgpt/releases/download/v0.1.0-beta.12/ReplyNoti-Setup-x64.exe) · [Portable ZIP](https://github.com/1wxxk/replynoti-for-chatgpt/releases/download/v0.1.0-beta.12/ReplyNoti-Portable-x64.zip) · [Release notes](https://github.com/1wxxk/replynoti-for-chatgpt/releases/tag/v0.1.0-beta.12)

Experimental Windows 11 x64 beta. Unsigned: Windows may warn or block execution. Verify [SHA-256 checksums](https://github.com/1wxxk/replynoti-for-chatgpt/releases/download/v0.1.0-beta.12/SHA256SUMS.txt) and respect your system security policy. No Rust or Node.js installation is needed.

## Preview

### Notification settings

<p align="center"><img src="docs/screenshots/settings-en-light.png" width="820" alt="ReplyNoti English light theme notification settings"></p>

### Dark theme

<p align="center"><img src="docs/screenshots/settings-ko-dark.png" width="820" alt="ReplyNoti Korean dark theme notification settings"></p>

### Appearance

<p align="center"><img src="docs/screenshots/settings-appearance-en.png" width="820" alt="ReplyNoti icon and theme settings"></p>

### Installer

<p align="center"><img src="docs/screenshots/installer-ko.png" width="740" alt="ReplyNoti installer options"></p>

Settings screenshots use the actual UI with built-in demo data. The installer screenshot shows the real upgrade options.

## Quick start

**Requirements:** Windows 11 x64, the installed **ChatGPT Windows desktop app** (unified OpenAI.Codex package, Chat mode), and WebView2 for the modern settings window.

1. Download and run the Setup EXE above. Start with Windows is optional.
2. If you chose Portable ZIP, extract the entire archive and run Start-Portable.exe.
3. Open ChatGPT desktop and send a message.
4. Switch to another app. ReplyNoti watches for the end of generation and displays a Windows notification.
5. Right-click the tray icon and choose **Test notification** to check sound and notifications, or double-click it to open Settings.

### Portable usage

App files and settings stay in the extracted folder. The first launch registers the Windows notification identity, Start menu shortcut and local click-to-open protocol. Run Unregister-Portable.exe before moving or deleting the folder. Do not register installed and portable copies simultaneously. If WebView2 is missing, install it from [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).

## Features

| Feature | Description |
| --- | --- |
| Completion notifications | Native Windows toast after the tracked reply's completion indicators are confirmed |
| Smart notifications | Default: suppress the completed view, notify in the background or a different detected view, and use idle fallback when uncertain |
| Reply preview | Optional 50, 100 or 150 UTF-16 units; on by default |
| Click to open | Return to the original conversation when it can be safely identified |
| Notification sound | Windows default, custom WAV, or silent |
| Personalization | Custom display name and PNG/ICO icon |
| Settings | English, Korean or system language; light, dark or system theme |
| System tray | Quick controls, test notification, exit |
| Startup | Optional launch at Windows sign-in |
| Local-first | No telemetry or API keys; Rust watcher runs independently of the settings window |

## Settings

Double-click the tray icon or open ReplyNoti from Start.

- **Notifications:** enable alerts, toggle the reply preview, choose its length and click behavior.
- **Sound:** select Windows default, silent or a custom WAV. A known bundled completion sound can be imported from a supported locally installed app.
- **Appearance:** change the display name, icon and theme. Restore the default icon anytime.
- **General:** choose English, Korean or system language, and start at sign-in.

Select **Save changes** to apply preferences. Only import assets you have permission to use. Official app assets are not distributed with ReplyNoti.

### Notification timing

- **Smart (default):** suppress when the completed turn is verified in the foreground; notify in the background or a different detected ChatGPT view. If the view is uncertain, use the existing idle threshold (10, 30, 60 or 180 seconds). View IDs are not durable chat IDs; completion in a hidden conversation may not be detected. General settings includes a button to open the GitHub releases page, including beta releases (manual installation). A verified completion is held until eligible; a new generation, conversation change or five-minute expiry discards the held alert.
- **Always:** send verified completions regardless of focus.
- **Background only:** skip alerts when the corresponding ChatGPT window is focused.

Idle time is measured locally using Windows' last-input timestamp; no keystrokes, mouse coordinates or input text are recorded. Test notifications bypass the timing rule. A lack of input may also mean the user is reading, not away.

## Compatibility and troubleshooting

| Issue | What to check |
| --- | --- |
| No toast | Windows Settings → System → Notifications; verify notifications are enabled for ReplyNoti, then use Test notification |
| No sound | Check sound settings and Windows Do Not Disturb; custom WAV may bypass system quiet-hours behavior |
| Reply missed or duplicate | Try an ordinary reply in Chat mode; report OS/app version and reproduction steps |
| Click does not open the chat | Navigation is skipped if the conversation cannot be uniquely matched, a draft exists, or generation is active |
| Settings does not open | Ensure WebView2 and the separate settings executable are available |

Target: Windows 11 x64, interactive console session, known Korean and English accessibility labels. The development host is a Korean-language Windows 11 PC; independent PCs and English detection still need validation. Browser ChatGPT, Classic, Codex and Work modes are not supported. UI changes, short replies, minimized windows and cancellation can cause missed or false alerts. See [compatibility and testing](docs/COMPATIBILITY.md).

## Privacy

ReplyNoti observes local Windows accessibility controls rather than an official completion API. It has no account login, telemetry or network calls. Reply previews are processed locally, not written to app logs or uploaded. Windows itself may retain previews in notification history or show them on the lock screen. The sensitive-text filter is best effort. Disable previews for confidential conversations or where automated extraction is not permitted. Turning previews off does not erase earlier notifications.

See [privacy and scope](docs/PRIVACY.md).

## Build from source

Use Windows 11 x64, Rust stable (MSVC), Visual Studio C++ Build Tools, a Windows SDK, Node.js 22+ and WebView2. Run in PowerShell:

```powershell
git clone https://github.com/1wxxk/replynoti-for-chatgpt.git
cd replynoti
cargo test --release --locked
cargo build --release --locked
cd settings-ui
npm ci
npm run build
cd src-tauri
cargo build --release --locked
cd ../..
.\Install.ps1
```

Optional install flags: `-AutoStart` starts at sign-in; `-NoPreview` disables previews initially; `-NoStart` installs without launching the watcher. Per-user installation normally requires no administrator permissions. The beta is unsigned; review scripts and respect Windows security policies.

## Uninstall

Exit the tray app or run the installed uninstaller. Back up any local assets you want to keep first.

```powershell
& "$env:LOCALAPPDATA\ReplyNoti\Uninstall.ps1"
```

The uninstaller removes managed files, local settings and assets, startup registration and protocol handler. It does not modify the official ChatGPT app. Windows may retain prior notifications. To upgrade the installed version, run the new Setup EXE; it preserves preferences and custom assets. Remove via Windows Settings → Apps → Installed apps. For the portable edition, run Unregister-Portable.exe before deleting the folder.

## Contributing

Report bugs through [Issues](https://github.com/1wxxk/replynoti-for-chatgpt/issues). Include Windows build, ChatGPT app version, UI language, expected and actual behavior. Do not share prompts, replies or unreviewed logs. Contributions are welcome.

## License

[MIT](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.txt). ChatGPT is a trademark of OpenAI; this project is independent.
