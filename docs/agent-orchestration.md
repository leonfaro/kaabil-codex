# Agent orchestration

This fork adds an experimental orchestration mode for multi-agent workflows.
When enabled, the main agent adopts an orchestrator persona and can spawn
subagents with distinct personas. Subagents can report back to the
orchestrator using `send_input`.

Enable the feature in `~/.kaabil-codex/config.toml`:

```toml
[features]
collab = true
collaboration_modes = true
```

Notes:
- Legacy compatibility: `agent_orchestration = true` is still accepted and maps
  to collab enablement.
- Collab tools (`spawn_agent`, `send_input`, `wait`, `close_agent`) require
  collab features to be enabled.
- `spawn_agent` accepts an optional `persona` string to specialize the agent.
