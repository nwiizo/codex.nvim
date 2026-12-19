# Diagnose the active editor integration

After an upgrade, someone reopening an agent session needs to know which
component changed before sharing a bug report.

## v0.1.0

`:checkhealth codex` identifies the loaded plugin alongside the configured
backend. The plugin version must still be visible when the CLI is missing.
Use a clean Neovim host to verify the module version and backend diagnostics.

## Next

Separate a missing executable, a startup timeout and an incompatible
app-server handshake. Exercise each failure with a controlled process.
Keep prompts, paths to conversations and credentials out of the report.
Retry only the failing connection and preserve the editor buffer.
