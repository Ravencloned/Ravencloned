# Yash Nautiyal

I build full-stack web apps, from the screen people use to the backend and AI that make it work.

## Products

**[BackpackerAI](https://backpackerai.app)** · Live beta

A trip planner that builds a day-by-day route around your budget, pace, and must-haves, with estimated costs at each stop.

## Open source

### [Claude Mem](https://github.com/thedotmack/claude-mem)

Six merged PRs across setup, connectivity, and Windows reliability.

- **Setup.** Made diagnostics, uninstall, and OpenClaw use the configured worker port. Updated the installer help to explain server setup and when sign-in is needed. [Worker port #4568](https://github.com/thedotmack/claude-mem/pull/4568) · [Install help #4567](https://github.com/thedotmack/claude-mem/pull/4567)
- **Connectivity.** Fixed IPv6 worker URLs and taught the CLI and OpenCode plugin to recognize when the worker is already offline on Bun and Node. [IPv6 #4566](https://github.com/thedotmack/claude-mem/pull/4566) · [Offline detection #3447](https://github.com/thedotmack/claude-mem/pull/3447)
- **Windows.** Made Chroma use the configured `uvx` path and fixed test cleanup for background processes that stayed running after the worker port was free. [Chroma config #4565](https://github.com/thedotmack/claude-mem/pull/4565) · [Test cleanup #4564](https://github.com/thedotmack/claude-mem/pull/4564)

I also investigated a Windows localhost binding issue and proposed a fix. [Closed PR #3436](https://github.com/thedotmack/claude-mem/pull/3436)

### [Talx](https://github.com/paarangat/talx)

I worked on the Windows recording experience for this open-source dictation app. [Merged PR #1](https://github.com/paarangat/talx/pull/1)

- Added support for native Windows microphone formats and fixed recording controls on the dashboard and in Settings.
- Opened the dashboard on launch, synced saved hotkey, speech recognition, and AI settings, and made Auto Paste respect the saved preference.
- Made transcript polishing treat spoken instructions as dictated text and surfaced recording and settings errors in the app.
