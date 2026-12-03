# Hi, I'm Kosmik

I stream as **Kosmik** and build small tools for streamers: free, local, and running on your own PC. No accounts, no cloud, nothing to host.

**Website: [kosmik-code.github.io](https://kosmik-code.github.io)**: all three apps, with screenshots and one-click downloads.

## Projects

| | What it does | Download |
|---|---|---|
| **[Kosmik Voice](https://github.com/kosmik-code/kosmik-voice)** | Shows who's talking in your Discord call, right on your stream | [Latest release](https://github.com/kosmik-code/kosmik-voice/releases/latest) |
| **[Kosmik Layouts](https://github.com/kosmik-code/kosmik-layouts)** | Rearranges your OBS scene for each game you play | [Latest release](https://github.com/kosmik-code/kosmik-layouts/releases/latest) |
| **[Kosmik Stagehand](https://github.com/kosmik-code/kosmik-stagehand)** | Starts your stream software for you when OBS opens | [Latest release](https://github.com/kosmik-code/kosmik-stagehand/releases/latest) |

- **Kosmik Voice** is a Discord voice overlay for OBS: avatars or your own pictures that react when people talk, mute or deafen, with ready-made templates, five styles (Clean, Pixel café, Neón, Cómic, Glass) and nicknames. It talks to your own Discord app through local RPC, so no bot joins the call.
- **Kosmik Layouts** keeps one live scene in OBS. Open a game and your camera, chat and alerts slide to where you placed them for it, and your game capture points at it; close it and you're back to your "just chatting" layout. It never creates, deletes or renames anything in OBS.
- **Kosmik Stagehand** starts Streamer.bot, Speaker.bot, StreamLinkr and anything else you add when OBS opens, one after another, and can close them when OBS closes. It has a status board, a pre-flight check, profiles and Stream Deck hooks.

## They work together

- **One look.** All three have the same control page style (Studio, Daylight, Pixel) and speak Spanish or English.
- **Side by side.** Each runs its own local page (Voice on port 7429, Layouts on 7430, Stagehand on 7431), so they never get in each other's way.
- **Voice moves with your layouts.** Set the Kosmik Voice overlay to **Free box**, and each Kosmik Layouts layout can put it somewhere else.
- **Stagehand starts the other two.** Both are built-in presets that find the installed app by themselves, and the status board has an *Open page* button for each.

Each is a small Windows tray app (about a 2.5 MB download) that starts with Windows and updates itself with one click. All are MIT licensed.

## For NIKKE players

**[Kosmik Synchro](https://github.com/kosmik-code/kosmik-synchro)** turns your NIKKE account into a report you can paste into an AI to ask who to invest in and which teams to run. It's a web page, so there's nothing to install: [open it](https://kosmik-code.github.io/kosmik-synchro/). Unofficial fan tool.

## Support

Everything here is free. If you enjoy the tools and want to contribute something, there's a [Ko-fi](https://ko-fi.com/kosmikgg).

## Built with

Rust · Tauri · plain JavaScript · OBS WebSocket · Discord RPC · Win32
