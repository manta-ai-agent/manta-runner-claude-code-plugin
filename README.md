# Manta for Claude Code

Test web apps with [Manta](https://mantaai.co) from Claude Code: run saved test plans, explore pages, and read the results. The browser can run on your own machine, so apps on `http://localhost` work too.

## Install

You need a paid Manta plan, Node 18 or newer, and macOS, Windows x64 or Linux x64.

1. In Manta, an Owner or Admin opens **Settings → AI agents** and chooses **Create a key for an agent**. Add **Start runs** to run tests, and **Manage personal environments** to test apps on localhost.
2. In Claude Code, run:

   ```
   /plugin marketplace add manta-ai-agent/manta-runner-claude-code-plugin
   /plugin install manta@manta-ai
   ```

3. Paste the key when asked. Claude Code keeps it in its credential store, not in your settings file.
4. If Claude Code asks you to, run `/reload-plugins`. Then check the connection with `/mcp`.

If you added Manta before with `claude mcp add manta`, remove that one with `claude mcp remove manta`, so you don't have it twice.

The first start downloads the Manta runner (about 75 MB) and checks it. Ask "Show the Manta runner status" to see how far it is.

## Try it

> List my Manta projects and their environments.

> Create a personal environment for http://localhost:3000, then explore /login there. Check that a wrong password shows a clear error.

Runs click, type and submit forms in the app under test, and use Manta credits. Use test data.

## Change the key

```
/plugin configure manta@manta-ai
```

## What is in this plugin

Only configuration: it starts the [`@mantaai/mcp`](https://www.npmjs.com/package/@mantaai/mcp) launcher with your key. The launcher and the runner update separately, so most Manta releases need no plugin update.

More: [How to connect an AI agent to Manta](https://mantaai.co/docs/connect-an-ai-agent)

## License

[MIT](LICENSE), © 2026 Manta AI Limited. It covers this plugin only, not the Manta service or the Manta runner.
