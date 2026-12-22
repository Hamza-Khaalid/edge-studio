# Edge Studio Free for MacBook

[**Download Edge-Free-3.1.dmg**](https://github.com/Hamza-Khaalid/edge-studio/raw/refs/heads/main/Edge-Free-3.1.dmg) · [Try the browser demo](https://edge-studio-mac.sizedoleander16.chatgpt.site)

**Already installed but blocked?** [Check your Mac’s warning](#if-macos-blocks-edgefree).

Download only the **.dmg** file. You can skip `SHA256SUMS.txt` and GitHub’s “Download ZIP”. No Terminal, account or payment required.

Requires macOS 13 or later and a compatible built-in MacBook trackpad. Supports Apple silicon and Intel. This experimental 3.1 beta has an ad hoc signature and no Apple notarization. macOS may block the first launch.

## Install EdgeFree

1. Quit any running copy of Edge or EdgeFree.
2. Open **Finder → Downloads** and double-click **Edge-Free-3.1.dmg**.
3. Drag **EdgeFree** to **Applications** in the Finder sidebar. Wait for the copy to finish.
4. Eject the mounted disk in Finder. Open **Finder → Applications** and double-click **EdgeFree**.
5. If it opens, look for the **three-bar icon** in the menu bar at the top of your screen.

## If macOS blocks EdgeFree

**Read the exact alert before continuing.**

- **“Will damage your computer”, malware detected, moved to Trash automatically, or “damaged”** — Stop. Do not open the app or restore it from Trash. Report the exact message to support.
- **“Apple could not verify … is free of malware” or “developer cannot be verified”** — Apple could not verify this build. This warning alone does not tell you whether the app is safe. If you are unsure, close the alert and use the [browser demo](https://edge-studio-mac.sizedoleander16.chatgpt.site).

Only if you trust the source and are certain the app has not been tampered with, Apple offers a one-app exception for the **verification warning**.

1. Click **Done** or **Cancel** to close that warning.
2. Open **Apple menu → System Settings → Privacy & Security**.
3. Scroll down to **Security**. Find the message naming **EdgeFree** and click **Open Anyway**.
4. Authenticate if prompted. Check the app name again and select **Open** if you still want to proceed.

**No Open Anyway button?** Try opening EdgeFree from Applications once more, then check Privacy & Security immediately. If the option is still missing, leave your security settings enabled and contact support. A managed Mac may restrict this option.

[Read Apple’s guide to Mac security alerts](https://support.apple.com/en-us/102445)

## Try your first gesture

- Slide left or right on the top edge of the trackpad to adjust keyboard lighting.
- Slide up or down on the right edge to adjust volume.
- For a corner shortcut, click the three-bar icon → **Edge Studio** and choose an app for the top-left corner. Corner clicks require **System Settings → Privacy & Security → Accessibility**. Enable only the installed EdgeFree copy if you trust it with this access.

Other zones are reserved for Pro. If gestures stop after sleep, choose **Reconnect Trackpad** from the menu.

## Accessibility is on but the corner does nothing

1. Quit other copies of Edge and EdgeFree. Open **EdgeFree** from **Applications**. In Edge Studio, choose **Show app in Finder** to locate the running copy.
2. Select the **top-left corner** and assign Calculator. Choose **Run action**. If Calculator does not open, reselect the app before changing permissions.
3. If Run action works, check **Input Status**. Move one finger over the trackpad. If no touch appears, use **Reconnect Trackpad** from the menu bar.
4. If the click listener is blocked even though the switch is on, quit EdgeFree. In **System Settings → Privacy & Security → Accessibility**, remove only the stale EdgeFree entry with **−**. Use **+** to select the same installed app you located in Finder. Only approve a build you trust.
5. Reopen EdgeFree, choose **Recheck** and test with one finger. If it still fails, send support the trackpad and click status and whether Run action worked. Omit your file paths.

[Apple’s Accessibility settings guide](https://support.apple.com/guide/mac-help/mh43185/mac)

## What is SHA256SUMS.txt?

This optional text file contains a digital fingerprint of the DMG. Comparing your download’s SHA-256 checksum with [the published value](./SHA256SUMS.txt) checks whether the bytes match. If they differ, do not install the file. A match cannot prove the app is safe or remove a macOS warning.

## Support and removal

Email [sahibzadahamzakhalid@gmail.com](mailto:sahibzadahamzakhalid@gmail.com) with the exact alert, Mac model and macOS version. Leave out private details.

To uninstall, disable **Start at Login**, quit EdgeFree, remove its Accessibility permission and move the app from Applications to Trash.

This repository distributes the free Mac build. It does not include the app’s source code.
