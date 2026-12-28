# Working on this plugin

This repo is both the plugin (`.claude-plugin/plugin.json`) and the marketplace that lists it (`.claude-plugin/marketplace.json`).

The MCP server is declared in `plugin.json`, not in a `.mcp.json`: Claude Code would also read that file as project configuration when someone opens this folder, where the API key is not filled in.

Check it: `claude plugin validate --strict .`

Try it from this folder, before publishing. In Claude Code:

```
/plugin marketplace add <path to this folder>
/plugin install manta@manta-ai
```

Remove it again with `/plugin uninstall manta@manta-ai` and `/plugin marketplace remove manta-ai`.

Release: raise `version` in `plugin.json` and push to `main`. Users only get a change when the version is raised. New runner or launcher versions need no release here.
