# TeamDesk Companion

Installers for TeamDesk Companion, the desktop app that tells your company's TeamDesk hub which files you are changing in one Git repository folder, so you and a teammate are both alerted before you change the same file.

You normally don't need this page: download the app from your TeamDesk invite or the **Download** page on the TeamDesk website.

## Install

- **macOS, Apple silicon (M1 or later):** `TeamDesk.Companion-0.2.5-arm64.dmg`. The app is not yet notarised by Apple, so macOS blocks the first launch: click **Done**, then open System Settings → Privacy & Security, scroll to **Security** and click **Open Anyway** next to TeamDesk Companion. (Right-click → Open no longer bypasses this on current macOS.) Intel Macs are not supported by this release.
- **Windows 10 and 11:** `TeamDesk.Companion.Setup.0.2.5.exe`. The installer is not yet code-signed; if SmartScreen warns, choose **More info → Run anyway**.

## Connect

Open your TeamDesk invite, choose **Open TeamDesk Companion**, pick your project folder, then **Connect & start**. Any folder works; a Git repository also reports its branch. If you have a connection code instead (your administrator can create one in the TeamDesk dashboard), paste it into the app with the hub address.

## What it sends

For the one folder you choose: file paths, the branch name, change status, timestamps and your invited name and role. Never file contents, screenshots, keystrokes, clipboard, prompts or terminal text.

The source code is kept in a private repository; this repository only hosts release files.
