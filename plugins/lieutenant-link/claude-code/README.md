# Lieutenant Link for Claude Code

Install the plugin, then ask the assistant to connect Lieutenant Link to the address shown in your browser. Approve in the browser. The folder's linked cell is the default; name another cell only when needed. Installation alone does not publish local history.

One `runtime/ltctl connect --cell ADDRESS` sign-in covers the helper and Claude Code MCP connection; no separate `/mcp` sign-in is needed. The helper reads only selected session JSONL history and excludes private reasoning, tool output, sidechains, metadata, and compact summaries. Claude Code reasoning remains in the active native session. `ltctl doctor --host claude-code --source claude-code:ID --json` reports actual source coverage.
