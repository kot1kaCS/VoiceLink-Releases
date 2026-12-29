# VoiceLink for Windows

[**Download the latest portable ZIP**](https://github.com/kot1kaCS/VoiceLink-Releases/releases/latest/download/VoiceLink-Portable-Win64.zip) · [All releases](https://github.com/kot1kaCS/VoiceLink-Releases/releases)

This is the public download page for a private Discord community. VoiceLink runs on Windows 11 x64 with the Microsoft Edge WebView2 Runtime and a personal Discord bot application. It works on the configured server. Never share your bot token.

## First install or upgrade from 2.0

Extract the entire portable ZIP to a new folder. Open **Start.cmd**. The embedded runtimes are included. Keep all folders together. The automatic GitHub source archives do not contain the application.

Spotify is selected by default. Click **Change source** before connecting to choose another application. Audio from multiple browser tabs or windows can be captured together. Use a separate browser for music. Connect your bot and use **/sp** in Discord to start streaming. Use **/spstop** to stop.

**Tools/Check.cmd** runs offline tests. **Tools/Audio-Check.cmd** tests playback locally without a bot token. See README.txt in the portable folder for audio setup.

## Screen sharing and diagnostics

When a virtual cable is reserved for Windows calls and no other output is available, choose **Fix call output** to temporarily move calls to the displayed device. VoiceLink retries if an output becomes busy. Pause playback if you see **Mute unconfirmed**.

For troubleshooting, enable **Settings → Diagnostics → Collect local diagnostics** before reproducing a problem. Preview the report and use **Export JSON** to save a copy. Collection is optional and reports stay on your PC unless you share them.

## Updates

The desktop app checks for updates at launch. Choose **Install update** or **Later**. Click **Check for updates** to check manually. A successful check with no newer version shows **No updates available**. Restart when ready to end the current session.

For version 2.1 or to update outside the app, follow these steps.

1. Close VoiceLink and run **Update.cmd**.
2. Wait for verification and local checks to finish.
3. Run **Start.cmd** again. On the first start after updating from 2.1.0, the extra commands move into **Tools**.

**Tools/Rollback.cmd** switches back to the previous installed version. A failed download does not replace the active build. No GitHub login is needed. The updater verifies signed release metadata and the ZIP checksum.

Anyone with access to /sp on the configured server can stream the selected app from the host PC. Only share audio you are authorized to stream. This project is independent of Spotify and Discord.
