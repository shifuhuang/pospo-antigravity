# Pospo for Antigravity

Version 1.1.0 connects to [Pospo](https://pospo.ai) through the hosted MCP server at `https://pospo.ai/api/mcp`. The Marketplace icon (`logo.png`) is now a 512 × 512 RGBA PNG. The plugin contains no local executable or access token.

## Skills

| Skill | Use | Write access |
| --- | --- | --- |
| `pospo-drafts` | Check channel support and prepare text, image or video posts. One media draft can cover up to five distinct platforms. | Save, submit for independent review or schedule separately. |
| `pospo-weekly-insights` | Compare seven complete UTC days with the previous seven, highlight available top posts and suggest three ideas. | Read only. |
| `pospo-brand-rewrite` | Compare supplied copy with a rewrite that follows brand wording and channel limits. | Save or submit for independent review separately. |
| `pospo-campaign` | Adapt a campaign brief for each channel and suggest posting times. | Save drafts, schedule a plan or change queue targets with confirmation per item. |
| `pospo-review-queue` | Inspect up to 31 days of calendar entries, pending reviews and delivery outcomes. | Read only. Independent reviewers act in Pospo. |

Tools depend on your grant and workspace. Confirm one workspace and check channel and format support first. Each write requires a full preview and explicit confirmation for that item and action. Saving does not authorize review submission, scheduling or publication. No skill approves reviews or publishes directly. Check uncertain results before retrying.

## Check before installing

In Plugins → Installed, look for Pospo and check MCP Servers for `https://pospo.ai/api/mcp`. In the CLI, run `agy plugin list` and `agy mcp list`. If you already use this address, including through a manual connection, keep your existing connection and skip installation. A second entry can make the active account ambiguous. Do not remove a shared grant to resolve a duplicate.

## Install or update

**Antigravity Desktop** — Open Plugins → Marketplace. If Pospo is listed, inspect the publisher and MCP address, then choose Add. Check Plugins → Installed for updates. If a manual refresh is needed, uninstall the plugin from its menu and add it again from the same source. If Pospo is unavailable in Marketplace, use the GitHub installation below.

**CLI** — For a fresh GitHub installation, run

```sh
agy plugin install https://github.com/shifuhuang/pospo-antigravity
agy plugin list
```

To refresh an existing GitHub installation, reinstall it from the same repository. Skip this step for manual MCP connections.

```sh
agy plugin uninstall pospo
agy plugin install https://github.com/shifuhuang/pospo-antigravity
agy plugin list
agy mcp list
```

Verify version 1.1.0 and a single Pospo connection. Start a new conversation. If prompted, sign in to Pospo in your browser. Confirm the account and workspaces. For a read-only check, clear optional permissions, including draft creation. Never paste sign-in codes into chat.

Try “Show which channels support text drafts in my selected workspace. Make no changes.” To work on copy, try “Prepare a short update about our new opening hours. Show it here without saving.”

## Remove

Run `agy plugin uninstall pospo` and verify with `agy plugin list`. Removing a plugin and revoking access are separate steps. Review connected apps in Pospo before revoking any grant used on other devices.

[Connection help](https://pospo.ai/docs/mcp/antigravity)
