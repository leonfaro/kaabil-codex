# Configuration

Kaabil Codex reads user configuration from `~/.kaabil-codex/config.toml` (or from `CODEX_HOME` if set).

For upstream Codex config concepts and full key reference, see:

- https://developers.openai.com/codex/config-basic
- https://developers.openai.com/codex/config-advanced
- https://developers.openai.com/codex/config-reference

## Kaabil compatibility keys

Kaabil keeps backward compatibility with older fork configs:

- `agent_orchestration` is accepted as a legacy alias and maps to collab enablement.
- `hierarchical_agents` is accepted as a legacy alias for `child_agents_md`.

Recommended 0.98-style feature keys:

```toml
[features]
collab = true
collaboration_modes = true
```

If you still use old configs, this also works:

```toml
[features]
agent_orchestration = true
```

## Agent orchestration

For Kaabil's multi-agent orchestration details and usage, see `docs/agent-orchestration.md`.

## MCP servers

Configure MCP servers in `~/.kaabil-codex/config.toml` using `[mcp_servers.<name>]` blocks.

## Apps (Connectors)

Use `$` in the composer to insert a ChatGPT connector. The `/apps` command lists available and installed apps.

## Notify

Codex can run a notification hook when the agent finishes a turn.

## JSON Schema

The generated schema for `config.toml` is at `codex-rs/core/config.schema.json`.

## Notices

Prompt-dismissal flags are stored under `[notice]`.
