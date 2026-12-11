# TeamDesk Companion

Installers for TeamDesk Companion, the desktop app that tells your company's TeamDesk hub which files you are changing in one Git repository folder, so you and a teammate are both alerted before you change the same file.

You normally don't need this page: open your TeamDesk invite and use **Download companion** there.

## Install

- **macOS, Apple silicon (M1 or later):** `TeamDesk.Companion-0.2.4-arm64.dmg`. The app is not yet notarised by Apple, so the first time, right-click the app and choose **Open**, or go to System Settings → Privacy & Security → **Open Anyway**. Intel Macs are not supported by this release.
- **Windows 10 and 11:** `TeamDesk.Companion.Setup.0.2.4.exe`. The installer is not yet code-signed; if SmartScreen warns, choose **More info → Run anyway**.

## Connect

Open your TeamDesk invite, choose **Open TeamDesk Companion**, pick your repository folder, then **Connect & start**.

## What it sends

For the one folder you choose: file paths, the branch name, change status, timestamps and your invited name and role. Never file contents, screenshots, keystrokes, clipboard, prompts or terminal text.

The source code is kept in a private repository; this repository only hosts release files.
