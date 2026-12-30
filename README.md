# VoiceLink

**Share what you hear.** Stream audio from a Windows app or a single browser tab directly into a Discord voice channel. Keep your microphone, game and system sounds out of the mix.

[**Download for Windows 11 x64**](https://github.com/kot1kaCS/VoiceLink-Releases/releases/latest/download/VoiceLink-Setup-x64.exe) · [**Portable ZIP**](https://github.com/kot1kaCS/VoiceLink-Releases/releases/latest/download/VoiceLink-Portable-x64.zip) · [Release history](https://github.com/kot1kaCS/VoiceLink-Releases/releases)

![VoiceLink showing the source, Discord destination and stream controls](https://github.com/kot1kaCS/VoiceLink-Releases/releases/download/v3.0.0/VoiceLink.png)

## Choose your edition

| Windows x64 | Best for | Settings |
| --- | --- | --- |
| [Installer](https://github.com/kot1kaCS/VoiceLink-Releases/releases/latest/download/VoiceLink-Setup-x64.exe) | Everyday use, desktop and Start menu shortcuts | `%LOCALAPPDATA%\VoiceLink\User` |
| [Portable ZIP](https://github.com/kot1kaCS/VoiceLink-Releases/releases/latest/download/VoiceLink-Portable-x64.zip) | A writable folder you manage | `Data` beside VoiceLink.exe |

## Quick start

1. Run setup or extract the entire ZIP and double-click **VoiceLink.exe**. Keep the extracted folder together.
2. Choose a language. Connect a personal Discord bot using the [setup guide](#connect-a-discord-bot).
3. Pick a server, a voice channel and an audio source. Check the output before you play audio.
4. Join that channel in Discord and select **Start stream**. Alternatively, use `/sp` in Discord while in a voice channel. Stop with the app or `/spstop`.

**Who can broadcast?** Anyone allowed to use `/sp` on the configured server can request your selected source. Limit command access in Discord before connecting a bot to a shared server. Use only material you can share.

## Install on Windows

Windows 11 x64, .NET Framework 4.8, the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and working audio devices are required. Discord needs an internet connection. Node.js, Python, the audio libraries and the WebView2 loader ship in both packages. No separate FFmpeg installation is needed.

Setup installs in `%LOCALAPPDATA%\Programs\VoiceLink` for your account. Choose the shortcut and launch options, then select **Install VoiceLink**. Use **Settings → Apps → Installed apps** in Windows to remove it. Keeping preferences also keeps saved credentials.

Portable runs directly from an extracted folder. Avoid read-only locations. Turn off Windows startup before moving or deleting a portable copy if you enabled it. A saved token is tied to your Windows account and computer. Never redistribute a used folder.

## Connect a Discord bot

1. Open [Discord Developer Portal](https://discord.com/developers/applications). Choose **New Application**, name it and confirm. Use a personal application dedicated to VoiceLink.
2. Under **Bot**, choose **Reset Token** and copy the token. Paste it into the masked field in VoiceLink and choose **Connect bot**. Resetting an existing token disconnects other clients using it. Never paste a user token, client secret or password.
3. If prompted, open the invitation, authorize the bot on a server you manage and refresh. Grant **View Channel**, **Connect**, **Speak**, **Send Messages**, **Embed Links** and **Attach Files**. No Administrator permission or privileged intents are requested.
4. Choose the destination. If a channel is missing, check its permission overrides. The player uses the voice channel's text chat. Its controls are for the starter and bot owner in that channel.

## Audio sources and privacy

- **Applications** capture the selected Windows process tree. Spotify Free and Premium, desktop players and browsers use the same local playback path. No music service credentials are required. Multiple windows or tabs in that process may be audible together. Playback protection and device policies may prevent capture.
- **Browser tabs** isolate one tab in Chrome or Edge 116+. Open **Audio sources → Browser tabs**, open the extension folder, enable developer mode in the browser's extension manager and load that unpacked folder. Link the tab from its toolbar popup with the code from VoiceLink. Reconnect after a browser restart. Try YouTube Music, VK Music or another regular media tab. The extension requires explicit selection and does not enumerate unrelated tab titles.
- **Output** selects a dedicated virtual or unused digital output. You can choose a safe device manually. If none is available, the optional [VB-CABLE](https://vb-audio.com/Cable/) system driver may need administrator approval and a restart. It is separate from VoiceLink.
- **Signal path** uses process loopback or paired tab PCM, a bounded adaptive buffer, independent gain and Opus. If audio isolation is lost, VoiceLink pauses transmission until the selected source is available. App routing stays active after stopping a stream. Choose **Quit** in the tray to release it. Stopping tab sharing restores local tab audio.
- Windows Media Sessions and the paired tab can supply track details. If identification is ambiguous, the player falls back to the source name. Available controls depend on the player.

Window names appear locally in the picker. Discord receives the selected audio, player information and controls during streaming. Cover images may load from media providers. Version checks contact GitHub. Optional diagnostics record local counters and events. Review an export before sharing it. Tokens are protected with Windows DPAPI if saved. Do not share `Data`, WebView profiles, logs or credentials.

## Updates and migration

Checks run at launch and under **Settings**. The app verifies a signed release manifest and the file size and SHA-256 before use. It selects setup or portable, tests the staged version and retains the previous version for rollback. Automatic installation is off by default. Exit the app fully to apply a pending installer update. Active sessions are not forcibly stopped.

**Coming from 2.1–2.3?** Use the existing updater or quit VoiceLink and run **Update.cmd**. Open **Start.cmd** once if the app does not reopen. Choose **Install VoiceLink** or **Keep using Portable**. Keep the old folder until setup is complete. Enter any settings that your previous version did not save, including the bot token.

To roll back, quit VoiceLink and run **Tools\Rollback.cmd** if a previous build is available.

## Troubleshooting

**Why is there an echo?** Pause playback. Confirm that Discord uses your headphones and that the isolated output is unused. Open the Windows mixer, check the selected app and retry **Output**. Avoid monitoring a virtual cable through another app.

**Why is there no sound?** Check the signal, mute state and output availability. Reopen the selected app, or re-pair the tab. Check channel permissions and the Windows mixer. Protected playback may be unavailable.

**How do I collect diagnostics?** Open **Settings → Diagnostics**, enable **Collect local diagnostics** and reproduce the issue. Review the report before using **Export JSON**. Reports stay on your computer unless you share them.

**No connection or update?** Check internet access and retry manually. A failed signature check cancels the update. Never run a file from an unverified mirror.

**The window disappeared.** Double-click the tray icon or launch VoiceLink again. For startup errors, check write access, extract all files and verify WebView2.

## Languages

English, Russian, Ukrainian, German, Spanish and Brazilian Portuguese. The extension follows the browser language.

No GitHub account is required to download or update VoiceLink. GitHub's automatic source archives do not include the application.

VoiceLink is independent of Discord and the listed music providers.
