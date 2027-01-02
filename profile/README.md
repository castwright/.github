<p align="center">
  <img src="https://raw.githubusercontent.com/castwright/castwright/main/assets/logos/icon.svg" alt="Castwright" width="112">
</p>

<h1 align="center">Castwright</h1>
<p align="center"><b>Streaming software that stays up.</b></p>

Castwright is a live streaming and production app. It started as "OBS crashed mid-set again" and turned into an actual project. A source dies, a browser overlay hangs, a plugin falls over, and the program output keeps rolling with the dead piece marked offline.

**Crash isolation beats features.**

New here? **[Read the docs](https://castwright.github.io/castwright/)** or go straight to [getting started](https://castwright.github.io/castwright/getting-started/).

## The repos

| Repo | What it is |
|---|---|
| [**castwright**](https://github.com/castwright/castwright) | The engine. It's headless, written in Rust on GStreamer and wgpu, and handles capture (USB, SRT and RTSP cameras, with their controls in the engine), compositing, an audio mixer with buses, ducking and mic noise suppression, hardware encode, and multistreaming to Twitch, YouTube (or any RTMP(S) platform) and a local recording. It can also feed an internet radio server. After the stream it can cut clips around your markers, and upload the recording to YouTube, SoundCloud and Mixcloud. It has its own HTTP/WebSocket API and also speaks obs-websocket. |
| [**booth**](https://github.com/castwright/booth) | The booth, where you run the show from. A native Qt (PySide6) control app with scenes, a scene editor with camera controls, mixer, preview, docks, chat, hit list, polls, markers, uploads, radio, stats and a plugin manager. It drives the engine over the same public API everything else uses. |
| [**chatwright**](https://github.com/castwright/chatwright) | Stream chat that goes both ways: one feed in from Twitch and YouTube, on an overlay and a dock you can reply from, plus stream info for both platforms and themes you can edit live. It's Castwright's chat plugin, and it runs on its own with OBS too. Go, one small executable. |
| [**announcewright**](https://github.com/castwright/announcewright) | One go-live message to Discord, Bluesky, Threads, Facebook, Instagram, Twitch and YouTube at once, with a preview per platform and a retry for any post that didn't land. A Castwright plugin, or on its own. Go. |
| [**questwright**](https://github.com/castwright/questwright) | An idle RPG your viewers play while they watch: one hero each, the same one on Twitch, YouTube, Kick, Discord and IRC. They can run it from chat or from the web play page, and one server can host other people's streams too. It works with OBS or whatever else you stream with. The game, the play page and all five chat adapters are built, but nobody's run a full live stream on it yet. Go. |
| [**spritewright**](https://github.com/castwright/spritewright) | Chat avatars that walk around on stream, and Linux-friendly. They react to subs, raids and emotes, and viewers can pick theirs from chat or a web page. Bring your own art, or use the built-in packs. Run it and add it to OBS as a browser source, or drop it into Castwright as a plugin. Go. |

The engine repo also carries the [Stream Deck plugin](https://github.com/castwright/castwright/tree/main/streamdeck) (go live, cut scenes, mute, BRB, markers, the hit list), [castwright-relay](https://github.com/castwright/castwright/blob/main/docs/relay.md) for Ko-fi and Buy Me a Coffee tips and Patreon pledges, and the [plugin API spec](https://github.com/castwright/castwright/blob/main/docs/plugin-api.md).

## Why it's built this way

- **The engine is headless; the UI is a client.** The booth, a script, a tablet browser and a Stream Deck all get the same API and the same power. Nothing is booth-only.
- **Every source is isolated.** Cameras, screen capture, browser overlays and network feeds each run on their own. One dies, the program doesn't, and it comes back on its own when it can.
- **Plugins are programs, not libraries.** A plugin runs as its own process in any language, with its own scoped token, and the engine restarts it if it dies. Nothing loads into the engine, so a bad plugin can't take the stream down.
- **Encode once → fan out.** One encode per canvas feeds every destination. Each destination has its own buffer and its own reconnects, so a flaky platform never takes the others down with it.
- **Stream events and overlays, built in.** Twitch and YouTube follows, subs, gifts, bits, Super Chats and memberships, plus StreamElements, Streamlabs, Ko-fi and Buy Me a Coffee tips and Patreon pledges, drive a hit list, totals, goals, an alert box, a ticker, a gifter leaderboard and end-of-stream credits. The engine serves them, themed with the same tokens as the booth. No third-party overlay service is needed for the basics.
- **One audience, two platforms.** [Polls](https://castwright.github.io/castwright/polls/) run on Twitch and YouTube at once with one combined result, and [viewer points](https://castwright.github.io/castwright/points/) work on both, in one wallet if a viewer links their accounts.
- **It helps run the show.** Scenes can [switch themselves](https://castwright.github.io/castwright/auto-switch/) when a camera drops or a timer's up, [Twitch ad breaks](https://castwright.github.io/castwright/ads/) get a countdown and a snooze button, and [one hold ends the stream](https://castwright.github.io/castwright/end-stream/): outro, credits, raid, off air.
- **The work after the stream is mostly done.** [Markers](https://castwright.github.io/castwright/markers/) become [clips](https://castwright.github.io/castwright/clips/), with a vertical version for Shorts if you set one up, and a [recap](https://castwright.github.io/castwright/recap/) says who showed up and drafts the YouTube chapters.
- **Built for a repair bench.** A [job card](https://castwright.github.io/castwright/bench/) shows what's being fixed, chat can ask for the live meter readings, and viewers bet points on "Will it live?".
- **Your existing setup keeps working.** Scene collections import from OBS, and Stream Deck, Touch Portal and Streamer.bot keep talking obs-websocket.
- **Sized for the machine it actually runs on.** It's built and measured on a 4 GB integrated GPU at a repair bench that streams live. That's a working machine, not a gaming rig. The GPU budget is measured, not guessed.

What it isn't: an OBS clone. The scope comes from one real rig, a repair bench that streams live, and the answer to everything else is no until it isn't.

## Where it's at

Pre-1.0, and in use on a real bench stream. Linux (KDE Plasma on Wayland) is what runs the show. A macOS engine builds and ships, but Mac work is paused, and Windows isn't started. Expect rough edges and frequent releases.

We ran it head to head with OBS on the bench, with the same scenes and the same encode, then fixed what each run found and ran it again. At 720p Castwright ended up level with OBS on what viewers get and on CPU, and left the rest of the machine lighter. At 1080p with more overlays it's close on CPU (1.40 cores against OBS's 1.30) and uses about 350 MiB more memory. It held every camera frame in that run, where OBS fell behind and repeated about a quarter of them. [The numbers and how to rerun it](https://github.com/castwright/castwright/blob/main/docs/benchmarks/obs-vs-castwright.md).

## Getting involved

Issues live in each repo, and [CONTRIBUTING](https://github.com/castwright/castwright/blob/main/CONTRIBUTING.md) has the ground rules. The engine and the booth are AGPL-3.0-or-later. The plugin API is MIT OR Apache-2.0, so plugins can be under any licence — chatwright and announcewright are MIT. Contributions need a DCO sign-off (`git commit -s`), and there's no CLA.
