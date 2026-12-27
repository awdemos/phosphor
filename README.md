# phosphor

<!-- product-intro-video -->
<a href="https://github.com/awdemos/phosphor/releases/download/intro-video/awdemos-phosphor-intro.mp4?v=3"><img src="https://github.com/awdemos/phosphor/releases/download/intro-video/awdemos-phosphor-preview.gif?v=3" alt="phosphor intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/phosphor/releases/download/intro-video/awdemos-phosphor-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/phosphor/releases/download/intro-video/awdemos-phosphor-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


A terminal screensaver written in Rust on top of ratatui, a Rust terminal UI library. It draws animated 24-bit truecolor scenes, rotates between them based on what you like and skip, and can optionally ask a local large language model (LLM) for generative scene themes.

The crate is `phosphor-screensaver`, version 0.2.0, MIT licensed.

## Requirements

- Rust 1.85 or newer (`Cargo.toml` sets `rust-version = "1.85"` and edition 2024)
- A terminal with 24-bit truecolor support
- `asciinema`, a terminal session recorder, only if you want to record a session

## Quick start

    git clone https://github.com/awdemos/phosphor.git
    cd phosphor
    cargo build --release
    ./target/release/phosphor --seed 42 --scripted --offline --no-learn --duration 10

Press any key to exit. Your terminal's fullscreen key (often F11) gives the scene the whole window.

Note on headless and tmux sessions: the binary needs a TTY, so wrap it in `script`:

    script -qec "./target/release/phosphor --seed 42 --scripted --offline --no-learn --duration 10" /dev/null

## Install

From git with Cargo:

    cargo install --git https://github.com/awdemos/phosphor
    phosphor --seed 42 --scripted --offline --no-learn --duration 10

Or build from source as shown above; the binary lands at `./target/release/phosphor`.

## Modes

| mode | what it does |
|---|---|
| `orbital` | parallax starfield, orbital rings, nebula, block clock, telemetry ticker |
| `rain` | katakana and braille glyph rain with glitch bursts |
| `plasma` | plasma effect through shifting palettes |
| `pipes` | pipe walkers over a plasma floor |
| `generative` | themes itself from an LLM prompt, or from offline hash synthesis |

Running `phosphor` with no arguments uses `wander`: it rotates through modes on a schedule weighted by recorded dwell time, skips, likes and dislikes. Preferences are stored in `~/.local/share/phosphor/prefs.json`. `phosphor stats` prints what has been recorded, `phosphor forget` deletes it.

## Controls

A menu bar is drawn at the bottom of the screen:

    [←→n] mode  [p] palette  [l] like  [d] dislike  [-] slower  [+] faster  [space] pause  [q] quit

| key | action |
|---|---|
| ← / → / n | switch mode (recorded as a skip) |
| p | next palette |
| l | like the current mode and palette |
| d | dislike the current mode (rotates away and records a dislike) |
| - / + | slow down / speed up playback |
| space | pause and unpause the current mode |
| q / Esc | exit |

While the lock overlay is up, only Backspace and Enter are handled.

## Options

    --mode MODE        wander|orbital|rain|plasma|pipes|generative (default: wander)
    --prompt "TEXT"    theme for generative mode
    --seed N           reproducible run
    --fps N            frame cap (default 30)
    --duration SECS    exit automatically after N seconds
    --no-learn         do not write preference updates
    --offline          never call an LLM
    --scripted         deterministic fast-rotation showcase

`phosphor --help` reflects the flags in the build you have installed and is the authoritative list.

## Subcommands

    phosphor stats     show recorded preferences
    phosphor forget    delete recorded preferences
    phosphor lock      run the screensaver behind a password overlay

## Lock mode

    PHOSPHOR_PASSWORD=s3cret phosphor lock
    # or, less secure because it shows up in ps:
    phosphor lock --password s3cret

This is a terminal novelty lock, not encryption. While locked, the screensaver runs behind an overlay: exit keys and mouse input are ignored, Backspace edits the password, Enter submits, and the correct password removes the overlay. Without a configured password, `phosphor lock` exits with an error.

## LLM hookup (optional)

Generative mode can ask a local LLM for scene specs. It speaks OpenAI-compatible chat completions and auto-detects Ollama on port 11434 and llama.cpp server on port 8080. Point it anywhere else with:

    export PHOSPHOR_LLM_URL=http://localhost:11434/v1
    export PHOSPHOR_LLM_MODEL=llama3.2
    phosphor --mode generative --prompt "deep ocean phosphorescence" --duration 30

If no endpoint is reachable, it falls back to a deterministic synthesizer seeded from the prompt, so the same prompt gives the same scene. `--offline` skips the network call entirely.

To record a session yourself:

    asciinema rec --overwrite -c "phosphor --mode generative --prompt 'neon cyberpunk rain' --duration 20" llm-demo.cast

## How the learning works

Each mode rotation records dwell seconds, plus palette dwell, skips, likes and dislikes, to a JSON file. Selection weights combine smoothed dwell with vote factors, so modes you like come around more often and modes you skip come around less often, though every mode stays reachable. Preference data stays in `~/.local/share/phosphor/prefs.json`. The only network traffic is the optional generative mode talking to the LLM endpoint you configure, and `--offline` turns that off.

## Development

    cargo test

Design notes and the implementation plan live in `docs/superpowers/`:

- [design spec](docs/superpowers/specs/2026-09-20-phosphor-screensaver-design.md)
- [implementation plan](docs/superpowers/plans/2026-09-20-phosphor-screensaver.md)

## License

MIT, see [LICENSE](LICENSE).
