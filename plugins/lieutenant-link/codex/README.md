# Lieutenant Link for Codex

Install the plugin and trust its command hooks. Ask the assistant to connect Lieutenant Link to the address shown in your browser, then approve in the browser. Start one more new session after connecting. The folder's linked cell is the default; name another cell only when needed. Installation alone does not publish local history.

The helper reads stored history through the Codex App Server's explicit read allowlist. It never starts or resumes a Codex turn. `ltctl doctor --host codex --source codex:ID --json` reports actual source coverage. `--dangerously-bypass-hook-trust` is for isolated test runs only.
