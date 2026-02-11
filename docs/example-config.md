# Sample configuration

Save as `~/.kaabil-codex/config.toml` (or in `$CODEX_HOME/config.toml`):

```toml
model = "gpt-5.3-codex"
model_reasoning_effort = "medium"
approval_policy = "never"
sandbox_mode = "danger-full-access"

[features]
collab = true
collaboration_modes = true
unified_exec = true
shell_snapshot = true
apps = true

# Legacy Kaabil compatibility key (optional):
# agent_orchestration = true

[mcp_servers.openaiDeveloperDocs]
url = "https://developers.openai.com/mcp"
```

For a strict read-only orchestrator profile:

```toml
sandbox_mode = "read-only"
approval_policy = "never"

[tool_policy]
tool_denylist = ["apply_patch", "shell", "exec_command", "write_stdin", "local_shell", "shell_command"]
```
