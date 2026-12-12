# Amphetamine Privacy Policy

Last updated: December 12, 2026

**Amphetamine does not collect, send or share any data. Everything it knows stays on your Mac.**

## In short

- There are no accounts, no analytics, no advertising and no tracking, and no third-party code that does any of those things.
- Amphetamine contains no code that sends data over a network. It does not check for updates, report crashes or count how it is used.
- A link in the app (Support, Privacy Policy and so on) opens in your browser only when you click it.

## What stays on your Mac

- Your settings, your triggers, and how long Amphetamine has kept your Mac awake are stored in Amphetamine's own folder on your Mac. Removing the app and its folder removes them.
- Amphetamine writes short messages to the macOS system log on your Mac (you can read them in the Console app). They stay there under macOS's own rules. Nothing reads them out or sends them anywhere.
- Amphetamine also keeps its own short record of what it did, for Help → Logs: in memory while it runs, and, only while you turn on Detailed logging, in a small file in Amphetamine's own folder (about 1 MB at most; Detailed turns itself off after 24 hours). The record can include names you gave things (a trigger, a network, a drive). You can read it in Help → Logs and clear it there. It goes nowhere unless you copy or export it yourself; when you do, Amphetamine asks whether to remove names and other personal details first.

## What Amphetamine can look at, and why

Amphetamine reads some things on your Mac only so that a feature you turned on can work. macOS asks you first where it requires permission, and you can take a permission back in System Settings at any time. Nothing below is copied, saved elsewhere or sent anywhere.

| Access | What it is used for |
|---|---|
| Location | Only to read the name of the Wi-Fi network you are on, so a trigger can tell whether you are on a network you chose. It does not look up or store where you are. |
| Bluetooth | Whether a device you chose in a trigger is connected. |
| Calendar | Whether a meeting is on right now, for the trigger that watches for one. Amphetamine does not change or delete events. |
| Camera and microphone | Only whether one is in use (a trigger can wait for a call). Amphetamine never turns one on, records or captures anything. |
| Focus filter | Whether a Focus that has Amphetamine's filter is on (and the name you gave the filter), so a trigger can start a session. It needs no permission and does not change your Focus. |
| USB devices and drives | Which devices and drives are connected, and the ones you chose to keep awake. |
| Network connections | Only the port number and state of the connections your Mac has open (is something connected to port 22, is something listening), for the trigger that watches a port. Amphetamine does not see which app or person is behind a connection, the other computer's address, or anything that is sent. |
| Folders you choose | Only when the files in a folder you picked last changed (their sizes, counts and dates), for the trigger that watches a folder. Amphetamine never opens or reads a file, and it can look only at the folders you chose with the system's open panel. |
| Running apps and processes | Their names, so a trigger or the screen saver can tell whether one is running. |
| Battery, Low Power Mode and temperature | Whether the battery is low, Low Power Mode is on, or the Mac has reached the heat level you chose, only so Amphetamine can end a session or hold triggers when you have asked it to. Nothing is saved or sent. |
| Power requests | Which apps are asking your Mac not to sleep, to answer "What's Keeping My Mac Awake?". The list is shown to you and stays on your Mac. |
| Accessibility | Only to carry out features you turn on that act for you: moving the mouse and locking the screen. It does not read what is on your screen. |
| Notifications | To show banners on your Mac. |
| Files and folders | Only folders you choose (for example the Hookaffeine scripts folder). macOS remembers your choice for Amphetamine. |

## Things you do yourself

- **Hookaffeine scripts.** A script you put in the scripts folder runs on your Mac with the access any script has. What it does is up to you. Amphetamine does not send your scripts or their results anywhere.
- **Input scripts.** A script with a manifest runs every few seconds, only while a trigger you made uses it. Amphetamine reads the first line it prints (on or off) to start or end a session, and keeps nothing else.
- **Hooks for coding tools.** Copy Prompt/Hook puts text on your clipboard. Amphetamine never edits another tool's settings. The helper script you or your agent save only opens links to Amphetamine on your Mac (`amphetamine://signal?...`); nothing is sent over the network.
- **Copy Report.** In Help, What's Keeping My Mac Awake? can copy a plain-text report to your clipboard (the version, macOS version, and what is holding your Mac awake). It goes nowhere unless you paste it. If you post it in a support request on GitHub, it is public there and GitHub's own policy applies to it.

## PowerProtect (optional)

PowerProtect is a separate, optional download that Closed-Display Mode can use. It runs on your Mac and makes no network connections. It changes the system's sleep setting while a session needs it, and puts it back afterwards. Amphetamine reads PowerProtect's version number on your Mac to tell you when an update matters; it does not check online.

## The Mac App Store

If you got Amphetamine from the Mac App Store, Apple handles the download. If you have allowed it in macOS, Apple may give developers aggregated crash and usage reports from people who opted in. Those come from Apple, not from Amphetamine, and they do not identify you.

## Children

Amphetamine collects nothing from anyone, including children.

## Changes

If Amphetamine ever sends data anywhere, this page and the app will say so first, and the date above will change.

## Contact

Questions about this policy: open an issue at <https://github.com/x74353/Amphetamine/issues>.
