# Lieutenant Link for Claude Code

This full local plugin includes deterministic command hooks and `runtime/ltctl`. Validate a generated package with `claude plugin validate --strict PATH`, then install through Claude Code's supported plugin mechanism. Connect the helper, bind a context, and enroll selected native session IDs. Installation alone does not publish local history.

The helper reads only selected session JSONL history and excludes private reasoning, tool output, sidechains, metadata, and compact summaries. `ltctl doctor --host claude-code --source claude-code:ID --json` reports actual source coverage. Claude Code reasoning remains in the active native session.

## Install

```sh
claude plugin install lieutenant-link-lakeshore-demo --marketplace LieutenantsAI/lieutenant-link
```
