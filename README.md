<p align="center"><code>npm i -g @openai/codex</code><br />or <code>brew install --cask codex</code></p>
<p align="center"><strong>Codex CLI</strong> is a coding agent from OpenAI that runs locally on your computer.
<p align="center">
  <img src="https://github.com/openai/codex/blob/main/.github/codex-cli-splash.png" alt="Codex CLI splash" width="80%" />
</p>
</br>
If you want Codex in your code editor (VS Code, Cursor, Windsurf), <a href="https://developers.openai.com/codex/ide">install in your IDE.</a>
</br>If you are looking for the <em>cloud-based agent</em> from OpenAI, <strong>Codex Web</strong>, go to <a href="https://chatgpt.com/codex">chatgpt.com/codex</a>.</p>

---

## Kaabil fork notice

This is an experimental fork of Codex CLI built and maintained by Kaabil for its own development purposes.
It is not the official Codex distribution provided by OpenAI. Use at your own risk.

Versioning follows upstream with a `-kaabil.N` suffix (example: `0.98.0-kaabil.0`).
To bump to a newer upstream release, run `./scripts/bump-kaabil-version.sh --upstream <version>`
or `./scripts/bump-kaabil-version.sh --auto` to fetch the latest upstream `rust-v*` tag.

## Quickstart

### Kaabil local setup (from source)

```shell
# Clone
git clone https://github.com/shrey16/kaabil-codex.git
cd kaabil-codex
```

Build and install the Rust CLI:

```shell
cargo install --path codex-rs/cli --locked
```

Optional alias for explicit command name:

```shell
ln -s ~/.cargo/bin/codex ~/.local/bin/kaabil-codex
```

Create config at `~/.kaabil-codex/config.toml` (or set `CODEX_HOME`), for example:

```toml
model = "gpt-5.3-codex"

[features]
collab = true
collaboration_modes = true
# Legacy compatibility:
# agent_orchestration = true
```

Run `codex` (or `kaabil-codex`) to start.

### Using your ChatGPT plan

Run `codex` and select **Sign in with ChatGPT** to use your Plus/Pro/Team/Edu/Enterprise plan.

## Docs

- [**Codex Documentation**](https://developers.openai.com/codex)
- [**Contributing**](./docs/contributing.md)
- [**Installing & building**](./docs/install.md)
- [**Open source fund**](./docs/open-source-fund.md)

This repository is licensed under the [Apache-2.0 License](LICENSE).
