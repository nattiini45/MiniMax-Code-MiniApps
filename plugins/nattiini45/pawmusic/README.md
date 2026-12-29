# PawMusic Studio

A small DAW for local PawMusic songs inside MiniMax Code: a live mixer, an editable piano roll, version comparison, project exports and a journal the agent can read before it changes anything.

The app is a page and a local Node runtime. It drives a separate PawMusic engine checkout on your machine; it does not install an engine, sample banks or instruments.

## What you need

- A local PawMusic engine checkout with its Python environment and rack, as `STUDIO.md` in that checkout describes.
- Node.js 22 or newer on PATH.
- MiniMax Code 3.1.20 or newer (the package declares `surface.window` and `engines.mcode`).

## Install and open

1. Install **PawMusic Studio** from the MiniMax Code plugin list and enable it.
2. Ask the agent to open PawMusic Studio, or open it from the plugin list.
3. In **Settings**, choose the engine checkout, your song folders and any trusted plug-in folders.

The agent can read the song list, read the journal of what you changed, write MIDI, add tracks, render and export through the bundled MCP server. Edits are announced in the Follow view.

## Tested environment

- Windows 11 x64 (build 10.0.26200), MiniMax Code 3.1.30, Node.js 24.19.0, Python 3.12.13.
- Engine: a private `nattiini45/pawmusic` checkout at `main` (`f614fb2d`) with its rack installed.
- Checked on the running app: the studio loads, an existing song opens, a new song is created, the agent reads the journal and writes MIDI, an offline render finishes, and playback starts.
- Not checked: macOS and Linux, the desktop window opener, the Colab worker, and model setup.

## Data & access

- **Files read and written:** the song folders you configure, the engine checkout (its `Tools`, Python environment and rack), and the app's own data directory (`config.json`, `session.json`, the journal, Follow records, job and worker state). Renders, snapshots and exports are written inside the song folders.
- **Shared Studio folder:** the connector also looks for `~/.pawmusic/studio` so the CLI and other hosts see the same songs; `PAWMUSIC_STUDIO_DATA` overrides it.
- **Network:** the runtime listens on `127.0.0.1` only. It reaches a Google Colab worker only when you start one for remote generation.
- **Spawned processes:** the engine's Python helper with the Python you configured, and whatever that engine runs (FFmpeg, model runtimes, VST hosts).
- **Agent turns:** the bundled MCP server offers `studio_*` tools. They can read the journal, change songs, render and export. Dashboard-only settings stay in the page.
- **Conversations read:** none.
- **Tools and Connectors called:** none.
- **Microphone, camera, notifications:** none.
- **Host navigation read:** none.
- **File extensions handled:** none.
- **State stored:** in the plugin's data directory, in your song folders, and in the engine checkout.

## Licence

MIT, see `LICENSE`. Third-party components keep their own terms; `NOTICE.md` lists them.
