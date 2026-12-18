# Loop (simmodlr) for Claude

Loop is a system dynamics app for building stock-and-flow models with feedback loops. This plugin connects Claude to Loop's own model checker, simulation engine and analyses, running on your computer, and teaches Claude Loop's modelling method.

## What you get

- **Loop tools** (a local MCP server): read Loop's model format; check a model with Loop's validator; run it; explain which feedback loop drives the behaviour and when; try other values, compare scenarios and test sensitivity; compare a model with its data and calibrate uncertain constants; assess model quality; edit and save models; open a model in Loop in your browser.
- **The Loop modelling skill**: how to turn a question into a feedback model that explains behaviour, by description or by interview, with an evidence mode.

The tools run in Claude Code and in Cowork on your computer. In Claude chat, only the skill loads. For Claude Desktop chat, install the `loop.mcpb` extension from Loop's Model Library (**Connect AI app**) instead.

## Use it

In Claude Code:

```
/plugin install simmodlr-loop --marketplace sparky100/simmodlr-loop-plugin
```

You need [Node.js](https://nodejs.org) 20 or later. Install the plugin, then ask Claude, for example: "Build a Loop model of a subscription business with churn and word of mouth, run it, and tell me which loop dominates." Models are saved as JSON files in `Documents/Loop models`. Import one in Loop with **Model Library → + New Model → Import JSON**, or ask Claude to open it in Loop.

## What it runs, sends and stores

- It runs one local program, `server/loop-mcp.mjs`, with Node.js. This is Loop's MCP server and its engine, bundled into one file. The file is plain, readable JavaScript (not minified).
- It reads and writes model files in `Documents/Loop models` on your computer only. When it edits a file in place, it keeps the previous version as `<file>.bak`.
- It sends nothing over the network. The update check is switched off in this plugin, and plugin updates come through the directory.
- When you ask it to open a model in Loop, it starts your web browser with a `https://loop.simmodlr.app/#import?...` link. The model is in the `#` part of that link, which your browser does not send to any server. You choose whether to save it in Loop.
- It collects no personal data, analytics or usage data.

## Privacy Policy

See https://simmodlr.app/loop/privacy/ . In short: the plugin collects no data, sends nothing to simmodlr or anyone else, and keeps your models only on your computer. Contact: Simon@simmodlr.app.

## License

MIT. See [LICENSE](LICENSE). Bundled third-party components keep their own licences, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
