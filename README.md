# Yash Nautiyal

I take ideas from a first sketch to a live app, building the interface, backend, and AI along the way.

## Product

**[BackpackerAI](https://backpackerai.app) · Live beta**

A trip planner that turns your budget, pace, and must-haves into a day-by-day itinerary with a route and estimated costs at each stop.

## Open-source work

### [Claude Mem](https://github.com/thedotmack/claude-mem)

I worked on CLI setup, worker connectivity, and Windows reliability.

<details>
<summary>6 merged PRs and 1 closed proposal</summary>

- Made diagnostics, uninstall, and OpenClaw use the configured worker port. [#4568](https://github.com/thedotmack/claude-mem/pull/4568)
- Updated install help to explain server setup and when sign-in is needed. [#4567](https://github.com/thedotmack/claude-mem/pull/4567)
- Fixed IPv6 worker URLs across the CLI and supporting scripts. [#4566](https://github.com/thedotmack/claude-mem/pull/4566)
- Made Chroma honor the configured `uvx` path. [#4565](https://github.com/thedotmack/claude-mem/pull/4565)
- Fixed Windows test cleanup so background processes shut down even after the port is free. [#4564](https://github.com/thedotmack/claude-mem/pull/4564)
- Fixed offline-worker detection in Bun and Node to cut false warnings during shutdown and in the OpenCode plugin. [#3447](https://github.com/thedotmack/claude-mem/pull/3447)
- Investigated a Windows localhost binding issue and proposed a fix. [Closed PR #3436](https://github.com/thedotmack/claude-mem/pull/3436)

</details>

### [Talx](https://github.com/paarangat/talx)

I added Windows microphone support and fixed how recording and settings work in the app. [Merged PR #1](https://github.com/paarangat/talx/pull/1)

<details>
<summary>What changed</summary>

- Supported native Windows microphone formats and fixed the recording controls on the dashboard and in Settings.
- Made the dashboard open on launch, restored saved hotkey, speech recognition, and AI settings on startup, and respected the Auto Paste preference.
- Made transcript polishing treat spoken instructions as dictated text and displayed recording and settings errors in the app.

</details>
