# Kaabil-Codex Rebase auf Upstream 0.98

Status: completed

## Ziel
- Fork auf `rust-v0.98.0` rebasen/cherry-picken.
- Kaabil-Kompatibilität behalten (`~/.kaabil-codex`, Legacy-Feature-Aliase).
- App-Server-Parität für `collaborationMode/list` und modernes `model/list` sichern.
- Modell-Default auf `gpt-5.3-codex` aktualisieren.

## Umgesetzte Punkte
- Branch `codex/kaabil-rebase-0.98` von `rust-v0.98.0` erstellt.
- Kaabil-Commits selektiv portiert (inkl. `agent_personas`, Orchestrator/Subagent Prompts, Kaabil-Bump-Script).
- Kaabil-Home als Default auf `~/.kaabil-codex` gesetzt.
- Legacy-Feature-Aliase ergänzt (`agent_orchestration`, `hierarchical_agents`).
- Doku auf 0.98-Features + Kaabil-Kompatibilität aktualisiert.
- Workspace-Version auf `0.98.0-kaabil.0` gesetzt.
- `model/list`/Preset-Migration auf `gpt-5.3-codex` aktualisiert.
- `spawn_agent` um optionales `persona`-Feld ergänzt und Kaabil-Persona-Instruktionen aktiv verdrahtet.
- `codex-core`-Regressions gefixt:
  - `list_models`-Fixtures auf aktuellen Upgrade-Link synchronisiert.
  - `stdio_server_bin()` in Tests baut `test_stdio_server` bei Bedarf automatisch.
  - `unified_exec`-Seatbelt-Test robust gegen macOS `xcrun`/DVT-Noise gemacht.
- `codex-tui`-Status-Snapshots für neue Version (`0.98.0-kaabil.0`) aktualisiert.

## Validierung (abgeschlossen)
- Build:
  - `cargo build -p codex-cli`
- Testmatrix:
  - `cargo test -p codex-core -p codex-app-server -p codex-app-server-protocol -p codex-tui -p codex-cli`
  - Ergebnis: grün
- App-Server-Probes (installiertes `kaabil-codex`):
  - `initialize` erfolgreich
  - `collaborationMode/list` liefert `Plan` + `Default`
  - `model/list` enthält `gpt-5.3-codex` als Default
- Legacy-Kompatibilität:
  - `agent_orchestration` und `hierarchical_agents` werden korrekt auf `collab`/`child_agents_md` gemappt

## Rollout/Rollback
- Neue Binary deployed nach `~/.local/kaabil-codex-cli/bin/codex`.
- Backup der vorherigen Binary:
  - `~/.local/kaabil-codex-cli/bin/codex.backup-20260211-112605`
- Rollback:
  - `cp ~/.local/kaabil-codex-cli/bin/codex.backup-20260211-112605 ~/.local/kaabil-codex-cli/bin/codex`
