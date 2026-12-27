# Pospo for Antigravity

Check channel capabilities in [Pospo](https://pospo.ai) and read analytics summaries and brand guidelines. Collaborate on text and media drafts and scheduling. Preview the content and proposed time before confirming any changes. This plugin connects to the hosted Pospo MCP server. It contains no local executable or access token.

## Check before installing

In Plugins → Installed, look for Pospo and check MCP Servers for `https://pospo.ai/api/mcp`. In the CLI, run `agy plugin list` and `agy mcp list`. If you already use this address, including through a manual connection, keep your existing connection and skip installation. A second entry can make the active account ambiguous. Do not remove a shared grant to resolve a duplicate.

## Install from GitHub

```sh
agy plugin install https://github.com/shifuhuang/pospo-antigravity
agy plugin list
```

Start a new conversation. If prompted, sign in to Pospo in your browser. Confirm the account and workspaces. For a read-only check, clear optional permissions, including draft creation. Never paste sign-in codes into chat.

Try “Show which channels support text drafts in my selected workspace. Make no changes.” To work on copy, try “Prepare a short update about our new opening hours. Show it here without saving.”

The MCP tools you see depend on your grant and workspace. The included skill guides draft preparation and scheduling. It does not restrict the server to drafts. Check permissions before allowing a tool.

## Remove

Run `agy plugin uninstall pospo` and verify with `agy plugin list`. Removing a plugin and revoking access are separate steps. Review connected apps in Pospo before revoking any grant used on other devices.

[Connection help](https://pospo.ai/docs/mcp/antigravity)
