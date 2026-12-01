# Lieutenant Link for Codex

This full local plugin includes deterministic hooks and `runtime/ltctl`. Install the generated package from its local marketplace, review and trust its command hooks in Codex, then run `ltctl connect`, bind a context, and enroll selected native conversation IDs. Installation alone does not publish local history. `--dangerously-bypass-hook-trust` is for isolated test runs only.

The helper reads stored history through the Codex App Server's explicit read allowlist. It never starts or resumes a Codex turn. `ltctl doctor --host codex --source codex:ID --json` reports actual source coverage.

## Install

```sh
codex plugin marketplace add LieutenantsAI/lieutenant-link
codex plugin add lieutenant-link-lakeshore-demo@lieutenant-link
```
