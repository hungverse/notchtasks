<div align="center">

<img src=".github/assets/icon.png" width="112" alt="NotchTasks icon" />

# NotchTasks

### Your agents ask. The notch answers.

Claude Code, Codex and Gemini stop to ask before they run a command.<br />
NotchTasks puts that question at the top of your screen, so you can allow it without hunting for the right terminal.

[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-000000?style=flat-square&logo=apple&logoColor=white)](#install)
[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=flat-square&logo=windows11&logoColor=white)](#install)
[![iPhone](https://img.shields.io/badge/App%20Store-iPhone-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/us/app/notchtasks-ai-agent-remote/id6831539007)
[![Android](https://img.shields.io/badge/Google%20Play-Android-34A853?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.notchtasks.android)
![Free](https://img.shields.io/badge/price-free-FF9F0A?style=flat-square)
![No account](https://img.shields.io/badge/account-none-8E8E93?style=flat-square)
[![MIT license](https://img.shields.io/badge/license-MIT-30D158?style=flat-square)](LICENSE)

**[Website](https://notchtasks.web.app)** · **[Install](#install)** · **[Features](#features)** · **[Phone app](#phone-app)** · **[Privacy](#privacy)** · **[Questions](#questions)**

<br />

<img src=".github/assets/notch-macos.gif" width="760" alt="NotchTasks in the MacBook notch: animated icons, a build running, Claude asking to run git push, then charging and AirPods" />

</div>

<br />

## Why NotchTasks

- **You see the exact command.** `git push origin main`, a file edit, a question: the notch shows what the agent wants before you say yes.
- **One place for every agent.** Two Claude Code sessions, a Codex run and a Gemini task all show up in the same list.
- **Answer from your phone.** On iPhone and Android, the question lands on the Lock Screen. Allow it from the kitchen.
- **Hear it, don't watch it.** A different sound when an agent asks, when CI fails and when a task is done. Use any sound file you like.
- **Know your limits.** Claude's and Codex's 5-hour and weekly usage, always one glance away.
- **Nothing to sign up for.** No account, free, MIT licensed.

## How it works

| 1 · Your agent works | 2 · It stops to ask | 3 · You answer |
|:--|:--|:--|
| Claude Code, Codex or Gemini runs in the background. The notch shows each session and how long it has been working. | Before it runs `git push` or edits a file, the notch opens with the exact command. | **Allow**, **Deny** or pick an answer. The agent carries on at once. Away from the desk? Answer from your phone. |

## Features

<table>
<tr>
<td width="50%" valign="top">

### 🙋 Answer your agents
Allow, deny or pick an answer when an agent stops to ask. Codex desktop and CLI sessions show while they run.

</td>
<td width="50%" valign="top">

### 📊 AI plan limits
Claude's and Codex's 5-hour and weekly usage as rings on the notch and on your phone.

</td>
</tr>
<tr>
<td valign="top">

### 🔨 Builds and CI
Xcode, Gradle, npm, Flutter, GitHub Actions and more are found on their own. One line when they finish or fail.

</td>
<td valign="top">

### 🔔 Sounds for every event
One sound when an agent asks, another when CI fails, another when a task is done. Pick any sound file, or turn each one off.

</td>
</tr>
<tr>
<td valign="top">

### 🎧 Everyday glance
Now playing, devices and battery, meetings with a Join button, a focus timer, a file shelf and your computer's temperature.

</td>
<td valign="top">

### 👾 Make it yours
Animated pixel icons and buddies, themes, shapes and colors, set from the computer or from your phone.

</td>
</tr>
<tr>
<td valign="top">

### 📱 Phone companion
Pair once with a QR code, then answer from the Lock Screen. Direct on the same Wi‑Fi, end-to-end encrypted elsewhere.

</td>
<td valign="top">

### ⚡ Native and light
Swift and SwiftUI on the Mac, WPF on Windows. In 16 languages.

</td>
</tr>
</table>

### Supported agents

| Agent | Approve commands | Approve file edits | Answer questions |
|:--|:--:|:--:|:--:|
| Claude Code | ✅ | ✅ | ✅ |
| Gemini CLI | ✅ | ✅ | ✅ |
| Antigravity | ✅ | ✅ | ✅ |
| Codex | ✅ | ✅ | |
| OpenCode | ✅ | ✅ | |
| Cursor | ✅ | | |

Turn each one on in **Watching** in the settings. NotchTasks adds one entry to the agent's config and backs up the old file first. Turn it off and only that entry is removed.

## Install

<table>
<tr>
<th width="50%">🍎 macOS 14 or later</th>
<th width="50%">🪟 Windows 10 or 11 (64-bit)</th>
</tr>
<tr>
<td valign="top">

Paste this in **Terminal**:

```sh
curl -fsSL https://notchtasks.web.app/install.sh | bash
```

It installs NotchTasks into Applications and opens it.<br />
Or [download the disk image](https://notchtasks.web.app/assets/NotchTasks.dmg).

</td>
<td valign="top">

Paste this in **PowerShell**:

```powershell
irm https://notchtasks.web.app/install.ps1 | iex
```

It checks the download's SHA-256, installs for your user only (no administrator rights) and opens NotchTasks.<br />
Or [download the installer](https://notchtasks.web.app/assets/NotchTasks-Setup.exe).

</td>
</tr>
</table>

> [!TIP]
> Like to read a script before running it? Download [install.sh](https://notchtasks.web.app/install.sh) or [install.ps1](https://notchtasks.web.app/install.ps1) and open it in a text editor first.

> [!NOTE]
> The Windows installer is not code-signed yet. If Windows protects your PC, choose **More info**, then **Run anyway**. Linux is paused for now.

<details>
<summary><b>What it looks like on Windows</b></summary>
<br />
<div align="center">
<img src=".github/assets/pill-windows.gif" width="760" alt="NotchTasks on Windows: a floating pill with a build running, Claude asking to run git push and the push allowed, then AirPods connected" />
<br />
<sub>A floating pill at the top of the screen</sub>
</div>
</details>

## Phone app

Answer your agents and see your limits when you are away from the computer. Install the app, then pair it from **Pairing** in the NotchTasks settings.

<table>
<tr>
<td align="center" width="33%"><img src=".github/assets/phone-lock.jpg" width="220" alt="iPhone Lock Screen showing Claude needs your approval for git push origin main, with Deny and Allow buttons" /><br /><sub><b>Approve from the Lock Screen</b></sub></td>
<td align="center" width="33%"><img src=".github/assets/phone-limits.jpg" width="220" alt="Phone app listing running tasks, CI results and Claude, Codex and Antigravity usage limits" /><br /><sub><b>Every agent, every limit</b></sub></td>
<td align="center" width="33%"><img src=".github/assets/phone-pets.jpg" width="220" alt="Phone app pets screen with a fox buddy, its stats and perks that unlock by level" /><br /><sub><b>A tiny friend while you focus</b></sub></td>
</tr>
</table>

<table>
<tr>
<td align="center" width="200"><a href="https://apps.apple.com/us/app/notchtasks-ai-agent-remote/id6831539007"><img src=".github/assets/qr-app-store.png" width="140" alt="QR code for NotchTasks on the App Store" /></a><br /><a href="https://apps.apple.com/us/app/notchtasks-ai-agent-remote/id6831539007"><b>iPhone · App Store</b></a></td>
<td align="center" width="200"><a href="https://play.google.com/store/apps/details?id=com.notchtasks.android"><img src=".github/assets/qr-google-play.png" width="140" alt="QR code for NotchTasks on Google Play" /></a><br /><a href="https://play.google.com/store/apps/details?id=com.notchtasks.android"><b>Android · Google Play</b></a></td>
</tr>
</table>

## Privacy

| | |
|:--|:--|
| **Your commands and code** | Stay on your computer. They only reach your phone if you pair one. |
| **Phone on the same Wi‑Fi** | Talks to your computer directly. Nothing leaves your network. |
| **Phone elsewhere** | Messages are end-to-end encrypted before they are relayed. The key never leaves your paired devices. |
| **Usage statistics** | Anonymous counts, like which screens are opened, tied to a random install ID, never to you. Turn off **Send anonymous usage statistics** in the settings. |
| **Account** | None. |

Full details in the [privacy policy](https://notchtasks.web.app/privacy.html).

## Questions

<details>
<summary><b>My screen has no notch. Does it work?</b></summary>
<br />
Yes. Without a notch, NotchTasks appears as a small floating pill at the top of the screen and works the same way.
</details>

<details>
<summary><b>What if NotchTasks is closed when an agent asks?</b></summary>
<br />
The agent asks in its own window as usual. NotchTasks never blocks an agent.
</details>

<details>
<summary><b>How do I remove it from an agent?</b></summary>
<br />
Turn the agent off in <b>Watching</b>. Only the NotchTasks entry is removed; the rest of the agent's config stays as it was.
</details>

<details>
<summary><b>How is this different from a system notification?</b></summary>
<br />
You answer right there instead of switching windows, you see the full command, and you know which agent and which project is waiting.
</details>

## Build from source

```sh
mac/build.sh                         # macOS app → mac/build/NotchTasks.app
pwsh windows/installer/build.ps1     # Windows installer (.NET 10 SDK, Inno Setup 6) → windows/installer/out/
dotnet test windows/NotchTasks.sln   # Windows tests
```

| Folder | What it is |
|:--|:--|
| [`mac/`](mac) | The Mac app: Swift, AppKit and SwiftUI |
| [`windows/`](windows) | The Windows app: C#, WPF on .NET 10 ([release steps](windows/installer/README.md)) |
| [`l10n/`](l10n) | Translations; run `python3 l10n/build.py` after editing a table |

Found a bug or have an idea? [Open an issue](https://github.com/hungverse/notchtasks/issues).

## License

[MIT](LICENSE). The NotchTasks name and icon are not covered by it: please use your own for a fork. Third-party parts keep their own licenses ([Fluent System Icons](windows/src/NotchTasks/Resources/Fonts/LICENSE), MIT).

<div align="center">
<br />
<sub>Made by Hung Nguyen · <a href="https://notchtasks.web.app">notchtasks.web.app</a> · <a href="mailto:notchtasks.app@gmail.com">notchtasks.app@gmail.com</a></sub>
</div>
