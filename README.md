# VoiceLink for Windows

[**Download the latest portable ZIP**](https://github.com/kot1kaCS/VoiceLink-Releases/releases/latest/download/VoiceLink-Portable-Win64.zip) · [All releases](https://github.com/kot1kaCS/VoiceLink-Releases/releases)

This is the public download page for a private Discord community. The application is limited to the configured server. It requires Windows 11 x64, Spotify for Windows and a personal Discord bot application. Never share your bot token.

## First install or upgrade from 2.0

Extract the entire portable ZIP to a new folder. Open **Start.cmd**. The embedded runtimes are included. Keep all folders together. The automatic GitHub source archives do not contain the application.

**Tools/Check.cmd** runs offline tests. **Tools/Audio-Check.cmd** tests playback locally without a bot token. See README.txt in the portable folder for audio setup.

## Updates from version 2.1 onwards

1. Close VoiceLink and run **Update.cmd**.
2. Wait for verification and local checks to finish.
3. Run **Start.cmd** again. On the first start after updating from 2.1.0, the extra commands move into **Tools**.

**Tools/Rollback.cmd** switches back to the previous installed version. A failed download does not replace the active build. No GitHub login is needed. The updater verifies signed release metadata and the ZIP checksum.

The program can stream Spotify audio from the host PC when a member with access uses /sp. Only share audio you are authorized to stream. This project is independent of Spotify and Discord.
