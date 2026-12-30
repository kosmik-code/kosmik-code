# Hi, I'm Kosmik

I stream as **Kosmik** and build free, open-source tools for streamers. They run on your own PC: no cloud, nothing to host, no extra account to make.

## Kosmik Suite

**One window for your whole stream.** [Download for Windows](https://github.com/kosmik-code/kosmik-suite/releases/latest) · [Website](https://kosmik-code.github.io/) · [Code and setup guide](https://github.com/kosmik-code/kosmik-suite)

[![Kosmik Suite while live: Twitch, Kick and YouTube chat in one list, next to the stream title, recent activity and live tools.](https://raw.githubusercontent.com/kosmik-code/kosmik-suite/main/docs/live.png)](https://github.com/kosmik-code/kosmik-suite)

- **Stream** puts Twitch, Kick and YouTube chat in one list. Reply, moderate and change your titles from there, and add overlays to OBS: chat, alerts, goals, now playing and more, each with its own style.
- **Layouts** moves your camera, chat and alerts to where you want them for each game, as soon as you open it.
- **Voice** shows who's talking in your Discord call, with their avatars or your own pictures. No bot joins the call.
- **Programs** starts your stream software in order when OBS opens, and checks that everything is ready before you go live.

It's in English and Spanish, and you can turn off the sections you don't use. Stream works through [Streamer.bot](https://streamer.bot/).

### How it started

The suite began as separate little apps, each with one job:

1. **[Kosmik Voice](https://github.com/kosmik-code/kosmik-voice)** showed my Discord call on stream.
2. **[Kosmik Layouts](https://github.com/kosmik-code/kosmik-layouts)** rearranged OBS for each game.
3. **[Kosmik Stagehand](https://github.com/kosmik-code/kosmik-stagehand)** opened everything else when OBS opened.

Then I wanted one place for chat and titles on every platform, and that would have been a fourth app to keep running. So I put them all together: one app, one OBS connection, one set of hotkeys and one update.

The original repos are still up, but new work happens in the suite. If you use the separate apps, the suite can [bring your settings over](https://github.com/kosmik-code/kosmik-suite#moving-from-the-separate-programs), and your OBS sources keep working.

## For NIKKE players

**[Kosmik Synchro](https://github.com/kosmik-code/kosmik-synchro)** turns your NIKKE account into a report you can paste into an AI to ask who to invest in and which teams to run. It's a web page, so there's nothing to install: [open it](https://kosmik-code.github.io/kosmik-synchro/). Unofficial fan tool.

## Support

Everything here is free. If you enjoy the tools and want to contribute something, there's a [Ko-fi](https://ko-fi.com/kosmikgg).

## Built with

Rust · Tauri · plain JavaScript · OBS WebSocket · Discord RPC · Win32
