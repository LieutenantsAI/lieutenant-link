# Lieutenant Link

Lieutenant Link shares the work context you choose between the Lieutenant app and your Claude Code or Codex sessions. Pick the plugin for your cell. Installing it alone publishes no conversations.

Version: 0.1.5

| Plugin | API host |
| --- | --- |
| `lieutenant-link-paxden` | `https://api.paxden.lieutenants.io` |
| `lieutenant-link-raptor` | `https://api.raptor.lieutenants.io` |
| `lieutenant-link-lakeshore-demo` | `https://api.lakeshore-demo.lieutenants.io` |

## Claude Code

Install once, replacing `lieutenant-link-<cell>` with your cell's plugin name from the table (Claude Code 2.1.275 or later):

```sh
claude plugin install lieutenant-link-<cell> --marketplace LieutenantsAI/lieutenant-link
```

On older Claude Code:

```sh
claude plugin marketplace add LieutenantsAI/lieutenant-link
claude plugin install lieutenant-link-<cell>@lieutenant-link
```

Update:

```sh
claude plugin marketplace update lieutenant-link
claude plugin update lieutenant-link-<cell>@lieutenant-link
```

In `/plugin`, select the Lieutenant Link marketplace and turn on auto-update. Third-party marketplaces do not update automatically. One `ltctl connect` sign-in covers the helper and Claude Code MCP tools.

## Codex

Install once:

```sh
codex plugin marketplace add LieutenantsAI/lieutenant-link
codex plugin add lieutenant-link-<cell>@lieutenant-link
```

Update:

```sh
codex plugin marketplace upgrade lieutenant-link
codex plugin add lieutenant-link-<cell>@lieutenant-link
```

Requires Python 3.11 or newer on PATH. After installing, start a new session and ask the assistant to connect Lieutenant Link; the plugin's skill runs the sign-in, which opens your cell's approval page in the browser. In Codex, review and trust the plugin's command hooks when asked. The hooks run the bundled `ltctl`, which reads only the conversations you enroll; installing alone publishes nothing.

Link access lasts until you revoke it on the Connections page. Files and folders upload through `lt_upload_link`, including from a plain MCP connection.
