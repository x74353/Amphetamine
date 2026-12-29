<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/icon-dark.png">
  <img src="assets/icon-light.png" width="128" alt="The Amphetamine app icon: an orange pill">
</picture>

<h1 align="center">Amphetamine<br><sup><sub>Keeps your Mac awake, from the menu bar. Choose a duration, or let triggers do it for you.</sub></sup><br><a href="#get-amphetamine-"><img src="https://img.shields.io/badge/macOS-27%2B-1c1c1e?logo=apple&logoColor=white" alt="macOS 27+"></a> <a href="#privacy-"><img src="https://img.shields.io/badge/price-free%2C%20always-ff9a3c" alt="Free, always"></a> <a href="PRIVACY.md"><img src="https://img.shields.io/badge/tracking-none-34c759" alt="No tracking"></a></h1>

**Get Amphetamine**

<a href="https://testflight.apple.com/join/rDcVRnge"><img src="assets/get-testflight.svg" width="280" alt="Amphetamine 6 beta, for macOS 27 or later. Available on TestFlight. Available only through TestFlight, for now."></a>
&nbsp;&nbsp;
<a href="https://apps.apple.com/app/id937984704"><img src="assets/get-appstore.svg" width="280" alt="Amphetamine 5, for earlier macOS. Download on the Mac App Store. The current version on the Mac App Store."></a>
<br>
<a href="../../releases/download/powerprotect-v3.0.1-beta.4/Install-PowerProtect.pkg"><img src="assets/powerprotect-6.svg" width="280" alt="PowerProtect for Amphetamine 6, optional, for Closed-Display Mode, beta. Download."></a>
&nbsp;&nbsp;
<a href="https://github.com/x74353/Amphetamine-Power-Protect/raw/main/DMG/Power%20Protect%20for%20Amphetamine.dmg"><img src="assets/powerprotect-5.svg" width="280" alt="PowerProtect for Amphetamine 5.x, optional, for Closed-Display Mode. Download."></a>

<sub>PowerProtect keeps a MacBook awake with the lid closed. <a href="#powerprotect-for-amphetamine-6-">What is it, and which one do I need?</a></sub>

<br>

[**Triggers**](#triggers-) · [**Automation**](#automation-) · [**PowerProtect**](#powerprotect-for-amphetamine-6-) · [**Privacy**](#privacy-) · [**Compare**](COMPARISON.md)

</div>

<br>

## What it does 💊

Amphetamine stops your Mac from sleeping when you don't want it to: for a duration of your choosing, or automatically via triggers, such as during a long download, a render, a meeting, a build, or an AI agent that is hard at work. It lives in the menu bar and stays out of your way.

| | |
|:--|:--|
| ⏱&nbsp;&nbsp;**Sessions** | As long as you say: a set time, until a clock time, while an app runs, while a file downloads, or until you end it. |
| ⚡&nbsp;&nbsp;**Triggers** | Start and end sessions by themselves, by Wi-Fi, power, time, apps, drives, meetings and [much more](#triggers-). |
| 🛠&nbsp;&nbsp;**Scripting** | AppleScript, `amphetamine://` links, Shortcuts, scripts that run when a session starts or ends, and scripts that [feed your triggers](#input-scripts-let-a-script-feed-a-trigger). [Details below](#automation-). |
| 🛡&nbsp;&nbsp;**Safety&nbsp;limits** | Ends a session before the battery runs flat or the Mac gets too hot, and can stand down in Low Power Mode. |
| 💾&nbsp;&nbsp;**Drive&nbsp;Alive** | Helps keep external and network drives from sleeping during a session. |
| ⌨️&nbsp;&nbsp;**Hot&nbsp;keys** | Start or end a session from the keyboard, in any app. |
| 🔒&nbsp;&nbsp;**System&nbsp;Control** | Lock the screen and move the mouse while you're away. |
| 🧩&nbsp;&nbsp;**Extensions** | Optional add-ons: [PowerProtect](#powerprotect-for-amphetamine-6-) for Closed-Display Mode, and Hookaffeine for your own scripts. |

Amphetamine is 100% free, with no ads, no in-app purchases, no accounts to sign up for and no tracking. It has always been, and will be, free for everyone. If it earns a place in your menu bar, you can [say thanks with a coffee](#say-thanks-).

## Why Amphetamine? 🏆

I think Amphetamine is the best keep-awake app for the Mac. It has been on the Mac App Store since 2014, downloaded more than 7.4 million
times and rated 4.8 out of 5, and Amphetamine 6 rebuilds it from the ground up. In short:

- **Simple by default.** Click the icon, pick a duration, done. Everything else stays out of sight, and costs nothing, until you turn it on.
- **Smarter than on and off.** 25 kinds of trigger condition, combined however you like, so the Mac stays awake exactly when it should.
- **Closed lid.** Keep a MacBook awake with the lid closed, on battery or on power, with no password. The optional [PowerProtect](#powerprotect-for-amphetamine-6-) helper also covers plugging in with the lid already closed.
- **Yours to shape.** Menu bar icons, the time-left display, a symbol for each trigger, and its sounds: built in, from macOS or your own.
- **Help built in.** More than 40 questions answered in the app, and a help button on every trigger condition.
- **Free, always.** No ads, no in-app purchases, no accounts, no tracking.

How does it stack up against Keepresso, KeepingYouAwake, Lungo, `caffeinate` and the rest? [**See the full comparison →**](COMPARISON.md)

## Get Amphetamine 🎁

| | For | |
|---|---|---|
| **Amphetamine 6 beta** (TestFlight only, for now) | macOS 27 or later | [**Join the TestFlight beta →**](https://testflight.apple.com/join/rDcVRnge) |
| **Amphetamine 5** (the current Mac App Store version) | Earlier macOS | [**Download on the Mac App Store →**](https://apps.apple.com/app/id937984704) |

Amphetamine 6 is a ground-up rebuild for macOS 27. Bugs and wishes from beta testers are very welcome: please [open an issue](../../issues).

## Triggers ⚡

A trigger is a rule: *when this is true, keep my Mac awake.* Combine conditions with **All of** and **Any of** groups, and set what each trigger does to the display, the screen saver and notifications.

<details>
<summary><b>Everything a trigger can watch</b></summary>

<br>

| | |
|---|---|
| **Time** | a schedule · a meeting is on |
| **Your Mac** | power source · battery level · Low Power Mode · number of displays · screen mirroring · idle time · CPU load · sound playing · camera or microphone in use · a Focus with the Amphetamine filter |
| **Apps and automation** | an app is running · activity in a folder · a [signal from a script or tool](#signals-let-your-tools-decide) · the answer of an [input script](#input-scripts-let-a-script-feed-a-trigger) |
| **Devices** | a USB device · a Bluetooth device · an audio output · a mounted drive |
| **Network** | Wi-Fi network · IP address · VPN · DNS · network traffic · a connection to or from a port · a remote session |

</details>

## Automation 🤖

Anything that can run a script, open a link or press a Shortcuts button can drive Amphetamine.

### AppleScript

```applescript
tell application "Amphetamine"
	if not (session is active) then
		start new session with options {duration:2, interval:hours}
	end if
end tell
```

Commands include `start new session`, `end session`, `session is active`, `session time remaining`, `enable Triggers` / `disable Triggers`, and `set signal`. Scripts written for Amphetamine 5 keep working.

### Links

```bash
open -g "amphetamine://start?minutes=45"          # a 45 minute session
open -g "amphetamine://end"                       # end it
open -g "amphetamine://triggers/pause?minutes=10" # pause all triggers for 10 minutes
```

Works from Raycast, Alfred, Hammerspoon, Shortcuts' *Open URL*, or any shell. A link can only keep your Mac awake, end a session, or pause triggers.

### Signals: let your tools decide

A **signal** is a named on/off flag. Add a *Signal* condition to a trigger, then switch the flag from anywhere:

```bash
open -g "amphetamine://signal?name=build&state=on"
open -g "amphetamine://signal?name=build&state=off"
```

That is how a coding agent such as Claude Code, Cursor or Codex can keep your Mac awake while it works and let it sleep when it stops. In the trigger editor, **Copy Prompt/Hook** gives you a prompt to hand to your agent (it sets itself up), or ready-made settings to paste for each tool.

The settings call a small helper script, `heartbeat.sh`, that turns the signal on when you send a prompt and keeps sending it every minute while the agent works, even through a long task or a background task, then turns it off when the agent is done. Set the condition's time limit to a few minutes: if the tool crashes or stalls, the signal expires on its own and your Mac can sleep. A signal link opens Amphetamine if it is quit; for the hooks you copy, you can choose to **leave it closed** instead.

### Scripts that run when a session starts or ends

Put an AppleScript or shell script in `~/Library/Application Scripts/com.if.Amphetamine/`, switch it on under **Settings → Extensions → Hookaffeine**, and Amphetamine calls it at the start and end of every session:

```applescript
on sessionStarted(info)
	do shell script "logger -t Amphetamine 'started by " & (startedBy of info) & "'"
end sessionStarted

on sessionEnded(info)
	do shell script "logger -t Amphetamine 'ended: " & (endReason of info) & "'"
end sessionEnded
```

The `info` record has the event, who started it (`manual`, `trigger`, `app` …), the trigger's name, the planned length and why it ended.

### Input scripts: let a script feed a trigger

A script that starts with a small manifest (a comment with JSON) is an **input script**. Amphetamine runs it every few seconds, only while an enabled trigger has a Signal condition for its signal, and reads the first line it prints, `on` or `off`. That lets a trigger watch anything a script can test: a fan speed, who is connected by SSH, a build server, a file you care about.

```bash
#!/bin/bash
# amphetamine-input
# {
#   "name": "SSH connections",
#   "description": "On while someone is connected to this Mac by SSH.",
#   "signal": "ssh-connections",
#   "runs": "interval",
#   "interval": 10
# }
# end-amphetamine-input
netstat -an -p tcp | grep -q '\.22 .*ESTABLISHED' && echo on || echo off
```

Each script gets its own page in **Settings → Extensions → Hookaffeine**, where the settings it offers can be changed. The Hookaffeine card's ••• menu has ready-made examples to copy.

### Shortcuts, Spotlight and Siri

Amphetamine's actions are available in the Shortcuts app (Start Session, End Session, Pause Triggers, Set Signal and more), so you can run them from Spotlight, and from Siri through a shortcut you make.

## PowerProtect for Amphetamine 6 🔌

PowerProtect is an optional installer for **Closed-Display Mode**. Without it, a MacBook with the lid closed can fall asleep a few seconds after power is connected. PowerProtect adds a small background service that runs as an administrator and stops that from happening.

### Which one do I need?

| If you use | Download |
|---|---|
| **Amphetamine 6** on macOS 27 or later | [**PowerProtect for Amphetamine 6 (beta)**](../../releases/download/powerprotect-v3.0.1-beta.4/Install-PowerProtect.pkg) · [release notes](../../releases/tag/powerprotect-v3.0.1-beta.4) |
| **Amphetamine 5** on an earlier macOS | [**PowerProtect for Amphetamine 5.x**](https://github.com/x74353/Amphetamine-Power-Protect/raw/main/DMG/Power%20Protect%20for%20Amphetamine.dmg) · [install guide](https://x74353.github.io/Amphetamine-Power-Protect/) |

### How to install the Amphetamine 6 version

1. Click the download link above. The file `Install-PowerProtect.pkg` lands in your **Downloads** folder.
2. Open it and follow the steps. You'll approve with Touch ID or your Mac password.
3. If a Closed-Display Mode session is running, end it and start a new one.

Amphetamine tells you in **Settings → Extensions** when a newer PowerProtect matters for your Mac: "Update needed" only where the one you have stops working on your macOS, and a quiet "Update available" otherwise. Nothing is forced and nothing is checked online.

It runs as an administrator, so skim the [release notes](../../releases/tag/powerprotect-v3.0.1-beta.4) first: they say exactly what it installs and how to remove it.

## Amphetamine 5.x and PowerProtect for Amphetamine 5.x 🕰

Can't move to macOS 27? Amphetamine 5.x and its PowerProtect installer keep working as before. [**Download PowerProtect for Amphetamine 5.x**](https://github.com/x74353/Amphetamine-Power-Protect/raw/main/DMG/Power%20Protect%20for%20Amphetamine.dmg), then follow the [install guide](https://x74353.github.io/Amphetamine-Power-Protect/).

## Privacy 🥸

Amphetamine collects nothing, sends nothing and shares nothing. Everything it knows stays on your Mac. [Read the privacy policy](PRIVACY.md).

## Say thanks ☕

Amphetamine will always be free. If it keeps your Mac awake when it matters and you'd like to chip in, a coffee is very welcome, and never expected.

<a href="https://www.buymeacoffee.com/x74353"><img src="assets/bmc-button.png" height="44" alt="Buy me a coffee"></a>

## License 📜

Amphetamine is a gift: free to use, and free to fork, fix and evolve.

- **Amphetamine 6 and PowerProtect for Amphetamine 6** are licensed under the [GNU General Public License](LICENSE), version 3 or (at your option) any later version. Anyone may use, change and share the code, and anything built from it must stay free and open under the same license.
- **The Amphetamine name and icon** are not part of that license. A fork needs its own name and icon: see [TRADEMARKS.md](TRADEMARKS.md).
- **PowerProtect for Amphetamine 5.x** is open source under the [MIT license](https://github.com/x74353/Amphetamine-Power-Protect/blob/main/LICENSE). That doesn't change, and copies already shared stay MIT.

## Help and feedback 💬

- 🧪 **Beta testers:** please send feedback and bug reports from TestFlight when you can (**Send Beta Feedback** in the TestFlight app). It includes your macOS version and crash details.
- 🐛 **Bugs and ideas:** [open an issue](../../issues). Please say which macOS and which Amphetamine version you use. Issues are welcome from everyone.
- 🤝 **Contributing:** see [CONTRIBUTING.md](CONTRIBUTING.md) and the short [Contributor License Agreement](CLA.md).
- 🔭 **Source:** the source for Amphetamine 6 and PowerProtect for Amphetamine 6 is planned to be published here, under the GPL.

<div align="center">

<sub>Made by <a href="https://github.com/x74353">William Gustafson</a> · © 2026 William Gustafson. Licensed under the <a href="LICENSE">GPL</a>; the name and icon are covered by <a href="TRADEMARKS.md">TRADEMARKS.md</a>.</sub>

</div>
