# bashyt

A lightweight YouTube search and player for the terminal.

`bashyt` combines **yt-dlp**, **fzf**, and **mpv** to let you search YouTube, pick a video interactively, and play it — without downloading it.

## Features

- 🔎 Search YouTube from the terminal
- 🎯 Pick results with `fzf`
- ▶️ Play directly in `mpv`
- 🚫 No video downloads
- 🎥 Best quality, capped by screen resolution and connection speed
- 🐚 Written entirely in Bash

## Requirements

- Bash
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [fzf](https://github.com/junegunn/fzf)
- [mpv](https://mpv.io/)

## Installation

```bash
git clone https://github.com/Soumyadeep-Dey123/bashyt.git
cd bashyt
chmod +x bashyt
mkdir -p ~/.local/bin
ln -s "$(pwd)/bashyt" ~/.local/bin/bashyt
```

Make sure `~/.local/bin` is in your `PATH`.

## Usage

Search directly:

```bash
bashyt "<your search terms>"
```

Interactive search:

```bash
bashyt
```

You'll be prompted:

```text
Search YouTube: <your search terms>
```

Select a result and press **Enter** to play.

## Playback

`bashyt` plays the best available quality, capped by:

- **Screen height** — detected via `xrandr`/`xdpyinfo`.
- **Connection speed** — a short `curl` probe picks a sustainable cap (4K down to 480p).

If a cap can't be detected, the strongest known cap is used. Pin a format with `BASHYT_FORMAT`:

```bash
BASHYT_FORMAT='bestvideo[height<=720]+bestaudio/best' bashyt "<your search terms>"
```

The mpv window autofits to 90% of the screen; override with `BASHYT_AUTOFIT`:

```bash
BASHYT_AUTOFIT=75%x75% bashyt "<your search terms>"
```

Streams use yt-dlp player clients that don't require a PO token: `web_embedded`, `tv`, `tv_simply`, `web_safari`, `android_vr`. Override with `BASHYT_CLIENTS`:

```bash
BASHYT_CLIENTS=web_embedded bashyt "<your search terms>"
```

## Why bashyt?

- No API keys
- No database
- No web interface
- No third-party search service
- Just Bash, yt-dlp, fzf and mpv

## Contributing

Issues, improvements and pull requests are welcome.

## Version history

- **1.2.2** — Fixed `cap: unbound variable` crash when the connection speed probe fails or `curl` is unavailable.
- **1.2.1** — `web_embedded` added as the leading yt-dlp player client: a reliable PO-token-free HLS fallback (up to 1080p) when YouTube rejects the tv/web clients or 403s android_vr; `BASHYT_CLIENTS` env var to override the client list.
- **1.2.0** — Best available quality by default, capped by your screen resolution and connection speed; `BASHYT_FORMAT` env var to pin an exact format.
- **1.1.0** — The mpv window now autofits to 90% of the screen; `BASHYT_AUTOFIT` env var to override.
- **1.0.1** — Initial release: YouTube search via yt-dlp, selection with fzf, playback with mpv.

## License

This project is licensed under the MIT License.
