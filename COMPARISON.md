# How Amphetamine compares

Every app on this page keeps a Mac awake. They differ in what else they do, what it costs, and what you have to give up to get it.
This page sets the facts side by side, then explains where I think Amphetamine is the better choice, and where another tool may suit
you better.

**Facts checked on 29 December 2026** from each maker's own website, App Store listing, GitHub repository or documentation (linked
below). Apps change; if something here is out of date, please [open an issue](../../issues) and I'll fix it.

[**At a glance**](#at-a-glance) · [**Why Amphetamine**](#why-amphetamine) · [**Help built in**](#help-built-in) · [**Recognition**](#recognition) · [**App by app**](#app-by-app) · [**When another tool fits better**](#when-another-tool-fits-better) · [**Sources**](#sources)

## At a glance

The best-known alternatives first, then other keep-awake menu bar apps, in short tables by theme. Amphetamine is the first column in each.
✓ built in. – not offered, or not documented by the maker. Numbers in brackets point to the [notes](#notes) below the tables.

### Amphetamine and the best-known alternatives

#### The basics

| | **Amphetamine** | Keepresso | KeepingYouAwake | Lungo | `caffeinate` |
|:--|:--:|:--:|:--:|:--:|:--:|
| **Price** | **Free** | Free | Free | $4 | Built in |
| **Source code** | GPL-3.0 [1] | GPL-3.0 | MIT | Closed | – |
| **macOS** | 27+ [2] | 14+ | 10.13+ | 26+ | Any |
| **Timed sessions** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Until a clock time** | ✓ | ✓ | – | Shortcuts | – |
| **While an app runs** | ✓ | ✓ | – | – | ✓ |
| **While a file downloads** | ✓ | ✓ | – | – | – |

#### Automatic and scripted

| | **Amphetamine** | Keepresso | KeepingYouAwake | Lungo | `caffeinate` |
|:--|:--:|:--:|:--:|:--:|:--:|
| **Automatic triggers** | ✓ 25 kinds | ✓ About 20 | Display only | Shortcuts | – |
| **Combine conditions** | ✓ Nested | ✓ Groups | – | Shortcuts | – |
| **AI coding agents** | ✓ [5] | ✓ | – | – | – |
| **AppleScript** | ✓ | – | – | – | – |
| **Shortcuts** | ✓ | ✓ | – | ✓ | – |
| **Links (URL scheme)** | ✓ | ✓ | ✓ | ✓ | – |
| **Command line** | Links [6] | ✓ | Links [6] | ✓ | ✓ |

#### Closed lid, safety and extras

| | **Amphetamine** | Keepresso | KeepingYouAwake | Lungo | `caffeinate` |
|:--|:--:|:--:|:--:|:--:|:--:|
| **Closed lid, no display** | ✓ [3] | ✓ Admin [4] | – | – | – |
| **Battery limit** | ✓ | ✓ | ✓ | Off on battery | – |
| **Heat limit** | ✓ | Lid closed | – | – | – |
| **What keeps it awake** | ✓ | ✓ | – | – | – |
| **Keeps drives awake** | ✓ | ✓ | – | – | – |
| **Help in the app** | ✓ [7] | Setup guides | – | – | man page |
| **Look and sound** | ✓ Icons, text, sounds [10] | Text, menu layout | Custom icons | – | – |
| **Languages** | English [8] | 15 | 22 | – | – |

### Amphetamine and other keep-awake apps

#### The basics

| | **Amphetamine** | Caffeine | Theine | Caffeinated | Jolt of Caffeine |
|:--|:--:|:--:|:--:|:--:|:--:|
| **Price** | **Free** | Free | $8.99 | $3.99 | Free |
| **Source code** | GPL-3.0 [1] | MIT | Closed | Closed | Closed |
| **macOS** | 27+ [2] | 11+ | 15.6+ | 15+ | 12+ |
| **Timed sessions** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Until a clock time** | ✓ | – | – | – | – |
| **Automatic triggers** | ✓ 25 kinds | – | – | After wake | – |

#### Closed lid, scripting and safety

| | **Amphetamine** | Caffeine | Theine | Caffeinated | Jolt of Caffeine |
|:--|:--:|:--:|:--:|:--:|:--:|
| **Closed lid, no display** | ✓ [3] | – | – | ✓ [9] | – |
| **AppleScript** | ✓ | – | – | ✓ | – |
| **Shortcuts** | ✓ | – | ✓ | ✓ | – |
| **Command line** | Links [6] | – | – | ✓ | – |
| **Battery limit** | ✓ | – | – | – | ✓ |
| **Look and sound** | ✓ [10] | – | Icon color | Icon color | Icon choice |
| **Languages** | English [8] | 12+ | – | 27 | – |

Where to get them: Amphetamine from the [Mac App Store](https://apps.apple.com/app/id937984704) (version 5) or
[TestFlight](https://testflight.apple.com/join/rDcVRnge) (version 6 beta); Keepresso from its website or Homebrew; KeepingYouAwake from
GitHub or Homebrew; Lungo from the App Store or Setapp; Caffeine from its website; Theine, Caffeinated and Jolt of Caffeine from the App
Store; `caffeinate` is already on every Mac.

#### Notes

1. Amphetamine 6 is licensed under the GPL, version 3 or later. Its source code will be published when the beta ends. Amphetamine 5,
   the current Mac App Store version, is closed source.
2. **Amphetamine 6** is a ground-up rebuild for macOS 27, in [beta on TestFlight](https://testflight.apple.com/join/rDcVRnge).
   **Amphetamine 5** (version 5.3.2) is on the [Mac App Store](https://apps.apple.com/app/id937984704) for macOS 10.13 and later, and
   already has triggers, closed-display mode, Drive Alive and AppleScript. The rest of this page describes Amphetamine 6.
3. Closed-Display Mode works on its own, on battery and on power, with no password, inside the App Store's sandbox. One case needs the
   optional [PowerProtect](README.md#powerprotect-for-amphetamine-6-) helper, installed once with your password: connecting power while
   the lid is already closed, which otherwise lets the Mac sleep a few seconds later.
4. Keepresso changes the whole Mac's power settings, so it asks for an administrator password each time, or once to install a helper.
5. Ready-made hooks for Claude Code, Cursor and Codex, and a signal any other tool can use. See [AI agents](#built-for-automation-and-ai-agents).
6. Through its links from a terminal or a script, for example `open -g "amphetamine://start?minutes=60"`. Amphetamine also takes AppleScript
   commands through `osascript`.
7. A Help window with more than 40 questions answered, a help button on every trigger condition, and a live check of what is keeping
   the Mac awake. See [Help built in](#help-built-in). Keepresso has guided setup screens in the app and help pages on its website; KeepingYouAwake
   and Lungo have a README or an FAQ page on the web.
8. The Amphetamine 6 beta is in English for now; translations are on the way. Amphetamine 5 has 10 languages.
9. Caffeinated doesn't publish how its closed-lid option works, or whether it needs a charger or a display.
10. Four families of menu bar icons, or your own images or any SF Symbol; the time left in the menu bar in eight styles; status
    emoji; a menu bar symbol for each trigger; your choice of start, end and extend sounds. See [Make it yours](#make-it-yours). Keepresso instead lets you rearrange and resize its
    menu in detail.

## Why Amphetamine

### Simple when you want it simple

Some apps describe themselves as the simple choice, and say that a feature-rich app is too much. Amphetamine doesn't make you choose.
Out of the box it is a menu bar icon: click it, pick a duration, done. Triggers, scripts, Drive Alive and the extra menu items stay out
of sight until you turn them on.

Simple shouldn't cost you either. Lungo, a well-made minimal app, is $4 and needs macOS 26. Amphetamine is free, has no in-app
purchases, and asks for nothing in return. Lungo's own FAQ says it plainly: "Amphetamine is free and has many more features"
([Lungo FAQ](https://sindresorhus.com/lungo)).

### Features you don't use cost nothing

A long feature list is only a burden if the features run whether you use them or not. In Amphetamine they don't:

- **Nothing runs at rest.** With no session running, Amphetamine has no repeating timer at all. Measured on a MacBook Pro (M4 Pro, macOS 27.3): 0.03%
  CPU over five minutes, no timer wakeups, about 24 MB of memory at launch.
- **A trigger condition starts only when a trigger uses it.** The Bluetooth check, the network watch, the calendar reader: none of them
  exist until an enabled trigger needs them.
- **Amphetamine waits for macOS to say something changed** (power, apps, displays, drives, Wi-Fi, USB, the lid) instead of asking over
  and over. During a timed session it uses about 0.1% CPU.
- **It reads the Mac's state directly,** without starting other programs to do it.

I haven't measured the other apps, so I don't quote numbers for them. Their designs differ: Keepresso, for example, re-checks its state
once a second for as long as it runs ([`SessionTicker.swift`](https://github.com/gyorgysh/keepresso/blob/main/Sources/Keepresso/SessionTicker.swift)),
and starts the `ps` command every few seconds while a process or AI agent rule is in use.

### Triggers that cover real life

Most keep-awake apps stop at "on" and "off". Amphetamine's triggers start and end sessions by themselves, with **25 kinds of
condition** including:

- **Time:** a schedule, or a meeting in your calendar (with lead and tail times, and filters for declined, free and all-day events).
- **The Mac:** power source, battery level, Low Power Mode, displays, idle time, CPU load, sound playing, camera or microphone in use,
  a Focus.
- **Apps and work:** an app running or in front, activity in a folder, a signal from a script or an AI agent.
- **Devices:** a USB device, a Bluetooth device, an audio output, a drive.
- **Network:** Wi-Fi network, IP address, VPN, DNS server, network traffic, a remote session (Screen Sharing).

Conditions combine into groups (all of, any of, none of), groups nest, and triggers have a priority: when two want the Mac awake, the
higher one owns the session and its options. Each trigger can keep the display awake or not, allow the screen saver, use Closed-Display
Mode, show its own menu bar symbol, and do something when it ends (sleep, lock, turn off the display, or ask).

Several apps here offer one automatic rule, or hand the job to Shortcuts. Shortcuts is a fine tool, but every rule becomes a pair of
automations to build and keep in step (one to start, one to stop), with no priorities and no per-rule session options.

### Closed lid, inside the sandbox

Keeping a MacBook awake with the lid closed and no external display is the feature people ask for most, and the hardest to get right.
Lungo's FAQ explains it isn't allowed for App Store apps; KeepingYouAwake, Theine and Jolt of Caffeine don't offer it; Keepresso asks for
your administrator password each time, or installs a helper, because it changes the Mac's power settings for the whole system.

Amphetamine's Closed-Display Mode works inside the App Store's sandbox, with no password, on battery or on power, with its own battery
limit and, if you want one, a warning tone while the lid is closed (a reminder that the Mac is awake in a bag). One case it can't cover
alone: connecting power while the lid is already closed, when macOS can still put the Mac to sleep a few seconds later. For that, the
optional [PowerProtect](README.md#powerprotect-for-amphetamine-6-) helper, installed once with your password, keeps the Mac awake. It acts
only while Amphetamine asks it to, and undoes its change if Amphetamine quits or crashes.

### Built for automation and AI agents

- **AppleScript**, with a full dictionary; **`amphetamine://` links**; **Shortcuts and Spotlight** actions; **hot keys** to start, end,
  start for a set time, open the menu, pause triggers and more.
- **Signals:** a named switch any script, link or tool can turn on and off. For **Claude Code, Cursor and Codex**, Amphetamine copies a
  ready-made hook (or a prompt that asks the agent to set it up itself). A small heartbeat script keeps the Mac awake through long tasks
  (for Claude Code, even background tasks after a turn ends) and lets it sleep when the agent is done.
- **Your own scripts** can run when a session starts or ends, and **input scripts** can feed a trigger facts Amphetamine can't see
  itself: an SSH login, a fan speed, a Time Machine backup.

### Safety built in

Amphetamine ends a session before the battery runs flat (it asks first, and ends on its own if you're away), ends it at once if the Mac
gets too hot, and can stand down in Low Power Mode. A safety end is always announced and never runs a sleep or lock action you didn't
expect.

### Make it yours

Amphetamine fits your menu bar, not the other way round. Pick the icon from four families (the classic pill, modern symbols such as a
moon and sun or a cup, the legacy drawings, or your own two images or any SF Symbol), choose a filled icon while it's idle, or dim it.
Show the time left next to the icon in one of eight styles (numbers or letters, with or without seconds, fixed width or compact,
leaving out hours that read zero) and at the size you like. Give each trigger its own menu bar symbol, so a glance tells you which one is keeping the Mac awake. Add
status emoji, and decide what a left or a right click does.

It can sound the way you like, too. Pick a sound for starting, ending and extending a session from the ten that come with Amphetamine
(two owls, a coffee pour, a spoon and cup, a heartbeat and more), the macOS sounds, or your own files (WAV, MP3, AIFF, M4A, AAC or CAF).
Sounds play even with notifications off, for automatic sessions only or for yours as well, and each trigger can play them or stay
quiet. Closed-Display Mode has a warning tone of its own, with a repeat and a volume you choose.

### Help built in

When something doesn't work the way you expect, the answer is in the app, not on a forum. Amphetamine's Help window (Help in the menu)
answers more than 40 questions in plain words, from "Why did my session end by itself?" to closed-lid mode and scripting, and most answers have a
button that takes you straight to the right setting. Every trigger condition has its own help button that says what it watches and how.
**What's Keeping My Mac Awake?** shows, live, which apps are holding your Mac awake (and whether Amphetamine is one of them), with a Copy
Report button for a bug report. And a Logs page shows what Amphetamine did, if you want to dig deeper. It all works offline, and it is
updated with every release.

### And the rest

Drive Alive for external and network drives, System Control (lock the screen or move the mouse after a time away), an **Awake Check**
that shows which apps are holding your Mac awake, local statistics, sounds, a choice of menu bar icons, a searchable Settings window, and
export and import of triggers. Nothing collected, nothing sent: see the [privacy policy](PRIVACY.md).

## Recognition

Amphetamine has been on the Mac App Store since November 2014:

- **More than 7.4 million downloads** from the Mac App Store since November 2014 (my App Store Connect figures, December 2026).
- **Rated 4.8 out of 5** from about 3,300 ratings, as the Mac App Store app shows it (December 2026; the App Store's web page shows no
  rating summary, so open the listing in the App Store app). ([Mac App Store](https://apps.apple.com/app/id937984704))
- **Featured by Apple** in a Mac App Store story, "Customize Your Mac's Sleep Settings": "Amphetamine gives you granular control."
  ([App Store story](https://apps.apple.com/us/story/id1470456860))
- **A Macworld Mac Gem:** Glenn Fleishman picked it for Macworld's Mac Gems series in November 2021.
  ([Macworld](https://www.macworld.com/article/548594/amphetamine-review.html))
- **#3 of the day on Product Hunt** when it launched, on 2 May 2015. ([Product Hunt](https://www.producthunt.com/products/amphetamine/awards))
- **"The Ultimate Mac Utility to Keep Your Computer Awake":** the title of Jon Brown's review and walkthrough, January 2025.
  ([jonbrown.org](https://jonbrown.org/blog/amphetamine-review-and-walkthrough/))

## App by app

**Keepresso** ([keepresso.com](https://keepresso.com), version 1.31.0, December 2026). The closest in scope: triggers with Any/All groups,
closed-lid mode, detection of AI coding agents (including without hooks), an MCP server and a CLI, fan control and a toolkit for headless
Macs. Free and open source (GPL-3.0), for macOS 14 and later, from its website or Homebrew, not the App Store (it says the App Sandbox
blocks what it needs). Closed-lid mode changes the Mac's power settings, so it asks for an administrator password each time, or once to
install a privileged helper.

**KeepingYouAwake** ([keepingyouawake.app](https://keepingyouawake.app), version 1.6.8, September 2025). A small, free, open-source (MIT)
app that runs Apple's `caffeinate` for you. Timed or indefinite sessions, activation when an external display is connected, a battery
cutoff and links for scripting. No closed-lid support: its README says it keeps a portable Mac awake only with the lid open. 22 languages.

**Lungo** ([sindresorhus.com/lungo](https://sindresorhus.com/lungo), version 2.8.3, September 2026). A polished minimal app by Sindre
Sorhus, $4 on the App Store and Setapp, macOS 26 and later. Preset durations, Shortcuts actions, links and a CLI; anything automatic is
built in Shortcuts. It turns off when the Mac switches to battery. No closed-lid mode.

**Caffeine** ([caffeine-app.net](https://www.caffeine-app.net/en/), version 1.6.4, April 2026). The descendant of the classic Caffeine,
now kept up by Dominic Rodemer. Free and open source (MIT), macOS 11 and later. Click to toggle, a timeout from the menu, and an option
to keep apps from marking you away. No triggers, scripting or battery cutoff.

**Theine** ([appahead.studio](https://appahead.studio/apps/theine/), version 4.4, December 2026). $8.99 on the App Store, macOS 15.6 and
later. Timed or indefinite sessions, Shortcuts, plus desktop extras (Hide Desktop, Focus Dim). Its listing says it can't keep a closed
MacBook awake without a display attached.

**Caffeinated** ([App Store](https://apps.apple.com/us/app/caffeinated-anti-sleep-app/id1362171212), version 3.5.0, December 2026).
$3.99, macOS 15 and later, 27 languages. Timed sessions, AppleScript, Shortcuts, a CLI, activation after wake, and a closed-lid option
(how it works isn't published).

**Jolt of Caffeine** ([App Store](https://apps.apple.com/us/app/id1437130425), version 1.13, 2026). Free, macOS 12 and later. Timed
sessions, a menu bar countdown and a low-battery cutoff. No triggers or scripting.

**`caffeinate`** (part of macOS). A command: `caffeinate -di` keeps the display and system awake until you stop it, `-t 3600` for an
hour, `-w <pid>` while a process runs. Nothing to install and perfect in a script, but no menu, no triggers, and no closed-lid mode
(`-s` works on power only).

**All-in-one menu bar toolkits.** Vorssaint, OnlySwitch and One Switch each include a keep-awake switch among many other tools. If you
already use one, its switch may be all you need; they aren't dedicated keep-awake apps, so I don't compare them row by row.

## When another tool fits better

I'd rather you pick the right tool than the one on this page.

- **You're on a Mac that can't run macOS 27.** Amphetamine 6 needs macOS 27. [Amphetamine 5](https://apps.apple.com/app/id937984704)
  still runs on macOS 10.13 and later, with triggers and closed-display mode, but it won't get Amphetamine 6's new features. Keepresso
  (macOS 14+) and KeepingYouAwake (10.13+) are good open-source options on older systems.
- **You need it in your language today.** The Amphetamine 6 beta is English only for now; translations are on the way. Caffeinated (27
  languages), KeepingYouAwake (22) and Keepresso (15) cover more languages right now.
- **You drive everything from a terminal or an MCP client.** `caffeinate` is already on your Mac, and Keepresso ships a CLI and an MCP
  server. Amphetamine is scripted through AppleScript, links, Shortcuts and signals instead.
- **You run a headless Mac and want fan control.** Keepresso has a headless-setup checklist and fan control through its privileged helper.
  Amphetamine keeps to the App Store's sandbox and doesn't control fans.
- **You want the source code today.** Amphetamine 6's source will be published when the beta ends. Until then, Keepresso,
  KeepingYouAwake and Caffeine are open source now.

For everyone else, from "keep it awake for an hour" to "stay awake while my agent works, but only on power and Wi-Fi at the office",
I think Amphetamine is the best keep-awake app on the Mac, and it costs nothing. [Get it here](README.md#get-amphetamine-).

## Sources

All checked on 29 December 2026.

- Amphetamine: this repository's [README](README.md); [App Store listing](https://apps.apple.com/app/id937984704) (version 5.3.2, macOS
  10.13 or later, 10 languages). Resource figures are my own measurements of Amphetamine 6 (Instruments and `powermetrics`).
  Downloads: App Store Connect, Sales and Trends, lifetime units, 29 December 2026. Rating: as the Mac App Store app shows it, 29 December 2026. Recognition: [App Store story](https://apps.apple.com/us/story/id1470456860), [Macworld](https://www.macworld.com/article/548594/amphetamine-review.html),
  [Product Hunt](https://www.producthunt.com/products/amphetamine/awards), [jonbrown.org](https://jonbrown.org/blog/amphetamine-review-and-walkthrough/).
- Keepresso: [keepresso.com](https://keepresso.com), [GitHub](https://github.com/gyorgysh/keepresso) (README, releases, source).
- KeepingYouAwake: [keepingyouawake.app](https://keepingyouawake.app), [GitHub](https://github.com/newmarcel/KeepingYouAwake) (README,
  releases, source).
- Lungo: [sindresorhus.com/lungo](https://sindresorhus.com/lungo), [App Store](https://apps.apple.com/us/app/lungo/id1263070803).
- Caffeine: [caffeine-app.net](https://www.caffeine-app.net/en/), [GitHub](https://github.com/domzilla/Caffeine) (README, changelog).
- Theine: [appahead.studio](https://appahead.studio/apps/theine/), [App Store](https://apps.apple.com/us/app/theine/id955848755).
- Caffeinated: [App Store](https://apps.apple.com/us/app/caffeinated-anti-sleep-app/id1362171212).
- Jolt of Caffeine: [App Store](https://apps.apple.com/us/app/id1437130425).
- `caffeinate`: `man caffeinate` on macOS 27, also at [ss64.com](https://ss64.com/mac/caffeinate.html).
- Vorssaint: [GitHub](https://github.com/vorssaint/vorssaint-utils); OnlySwitch: [GitHub](https://github.com/jacklandrin/OnlySwitch); One
  Switch: [fireball.studio](https://fireball.studio/oneswitch).

The names above belong to their owners. This page compares features; it isn't affiliated with or endorsed by any of them.
