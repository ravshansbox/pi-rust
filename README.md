# pi-rust

A minimal coding agent for the terminal, written in Rust. It is a proof of concept.

## Requirements

- macOS or Linux (the `bash` tool needs `sh` and `kill`)
- Rust (edition 2024)
- A Claude account

## Install

```sh
cargo install --git https://github.com/ravshansbox/pi-rust
```

To uninstall:

```sh
cargo uninstall pi-rust
```

## Run

```sh
pi-rust
```

On first run, pi-rust shows a URL. Open it in your browser, sign in to Claude and paste the code it shows back into the terminal. The credentials are saved in `~/.config/pi-rust/credentials.json`, readable only by you, and refreshed when they expire. Delete the file to sign in again.

Type a prompt after `>` and press Enter. Press Ctrl+D to quit.

The model is `claude-opus-5-5` by default. To use another model, pass `--model`:

```sh
pi-rust --model claude-sonnet-5-5
```

To run from a clone without installing, use `cargo run`. Pass flags after `--`, for example `cargo run -- --model claude-sonnet-5-5`.

## Output

Replies are markdown. In a terminal, pi-rust shows them styled, one block at a time: headings and bold in bold, italics, code in cyan, lists with bullets and links followed by their URL. Tables stay as raw text. When the output is not a terminal, for example `pi-rust | tee log`, replies stay as raw markdown.

## Instructions

pi-rust follows the [AGENTS.md](https://agents.md) spec. At startup, it reads every `AGENTS.md` from the current directory up to the filesystem root and adds them to the system prompt, outermost first, so the nearest file takes precedence. Missing or empty files are skipped. Restart pi-rust to pick up changes.

## Tools

The model can use these tools:

- `read`: read a file
- `write`: write a file
- `edit`: edit a file
- `bash`: run a shell command
- `web_fetch`: fetch a web page
- `web_search`: search the web

Tools run without asking for confirmation. The model can do anything you can.

## Test

```sh
cargo test
```

## Decisions

See [docs/adr](docs/adr).

## Licence

[MIT](LICENSE)

## Releases

A push to `main` that passes the release checks creates a release, even for docs or CI changes. Features and breaking changes keep their usual version bumps; other changes get a patch release. Rapid pushes can be combined into one release.
