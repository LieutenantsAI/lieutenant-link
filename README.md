# Lieutenant Link

Lieutenant Link shares the work context you choose between the Lieutenant app and Claude Code or Codex. Install the same plugin for every cell. Installing it alone publishes no conversations.

Version: 0.1.7

## Claude Code

Needs Claude Code 2.1.275 or later for this one-line install:

```sh
claude plugin install lieutenant-link --marketplace LieutenantsAI/lieutenant-link
```

On older Claude Code, add the marketplace first:

```sh
claude plugin marketplace add LieutenantsAI/lieutenant-link
claude plugin install lieutenant-link@lieutenant-link
```

Update:

```sh
claude plugin marketplace update lieutenant-link
claude plugin update lieutenant-link@lieutenant-link
```

In `/plugin`, select the Lieutenant Link marketplace and turn on auto-update. Third-party marketplaces do not update automatically.

## Codex

```sh
codex plugin marketplace add LieutenantsAI/lieutenant-link
codex plugin add lieutenant-link@lieutenant-link
```

Update:

```sh
codex plugin marketplace upgrade lieutenant-link
codex plugin add lieutenant-link@lieutenant-link
```

Requires Python 3.11 or newer. Start a new session and paste “Connect Lieutenant Link to <your cell address>”, using the address shown in your browser when signed in to the Lieutenant app. Approve the connection in the browser. In Codex, trust the plugin's hooks and start one more new session after connecting.

The hooks read only the conversations you enroll.

To use several cells, connect each address once. Lieutenant Link uses the cell linked to the current folder. Name a cell only when you want another one or the folder is not linked.

## Moving from an old cell plugin

Your sign-in is kept. The first command lists your plugins. In the second, put the old plugin's name from that list in place of `OLD-NAME`. Keep the one named just `lieutenant-link`:

Claude Code:

```sh
claude plugin list
claude plugin uninstall OLD-NAME@lieutenant-link
claude plugin install lieutenant-link --marketplace LieutenantsAI/lieutenant-link
```

Codex:

```sh
codex plugin list
codex plugin remove OLD-NAME@lieutenant-link
codex plugin add lieutenant-link@lieutenant-link
```

In Codex, trust the hooks again. Do not leave the old and new plugins enabled together.

Link access lasts until you revoke it on the Connections page. Files and folders upload through `lt_upload_link`, including from a plain MCP connection.
