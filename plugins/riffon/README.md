# Riffon plugin

This plugin connects local agent clients on macOS to Riffon's MCP bridge,
installed with the app at:

`/Applications/Riffon.app/Contents/Resources/riffon-mcp`

One directory serves two plugin formats and shares the same skills:

| Client                | Manifest                     | MCP config  |
| --------------------- | ---------------------------- | ----------- |
| Claude Code           | `.claude-plugin/plugin.json` | `.mcp.json` |
| ChatGPT desktop/Codex | `.codex-plugin/plugin.json`  | `.mcp.json` |

A portable root `plugin.json` and `mcp.json` are included for compatible
clients and tooling.

Before using it:

1. Install [Riffon](https://riffonapp.com) in `/Applications` and open it.
   The skills use agent activity, live-section capture, views and agent canvas
   pages, which arrive in the release after Riffon 0.8.0. Notes placed with
   Riffs, the `duplicate` edit, `realSize` captures, `use_project` and
   content-fit frames arrive in the release after Riffon 0.9.0. Keeping your
   project across tab switches and the Home page, and app pages added in the
   background instead of a waiting tab, arrive in the release after Riffon
   0.11.0. With an older Riffon the core design tools work, and the skills
   skip the steps whose tools are missing or fall back to the older way.
2. In **Settings**, turn on **Allow agents**.

## Claude Code

```sh
claude plugin marketplace add nikhildesigns/agent-plugins
claude plugin install riffon@nikhildesigns-agent-plugins
```

For local development without installing, run
`claude --plugin-dir /path/to/agent-plugins/plugins/riffon`.

The plugin registers the bridge as its own MCP server, so its tools appear as
`mcp__plugin_riffon_riffon__*`. If you previously added Riffon with the
`claude mcp add` command from Riffon's Settings, remove that entry
(`claude mcp remove riffon -s user`) to avoid two copies of every tool.

## Codex

```sh
codex plugin marketplace add nikhildesigns/agent-plugins
codex plugin add riffon@nikhildesigns-agent-plugins
```

Remove an earlier `codex mcp add riffon` registration with
`codex mcp remove riffon`.

## Skills

| Skill | Use for |
| --- | --- |
| `riff-in-riffon` | Static Riffs of a frame, capture or live section: layout, type, colour, copy, states. |
| `explore-live-concepts` | Clickable or animated concepts as routes in a git worktree, shown side by side. |
| `update-app-from-riffon` | Changing the app's code to match a chosen design or previewed edits. |
| `design-in-riffon` | New frames, images, groups and Sections, and editing a frame in place. |

Shared guidance lives in `references/`:

| Reference | Covers |
| --- | --- |
| `working-in-riffon.md` | Riffon's words, where work goes, showing agent activity, opening app pages, older versions. |
| `static-or-live.md` | Choosing between static Riffs and live concepts. |
| `presenting-options.md` | When to make Sections, naming and ordering options, and when and how to add notes. |
| `building-layouts.md` | Layer structure, flex auto layout, sizing, spacing, typography, colour, images and states. |

The skills describe workflows. Exact tool shapes and limits come from Riffon's
own `get_authoring_rules`, which ships with each app version, so the plugin does
not need a release for every Riffon update.

## Privacy

The bridge talks only to the Riffon app on the same Mac. Riffon never edits app
source or runs git; the agent does that in its own workspace.
