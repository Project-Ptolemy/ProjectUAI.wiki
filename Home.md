# Project UAI
[![Reviewed on ScriptBlox](https://scriptblox.com/badge/Universal-Script-Project-UAI-2.0-230405)](https://scriptblox.com/script/Universal-Script-Project-UAI-2.0-230405)

**4.2.5 — protocol, relay and workspace fixes** · [Release notes](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/RELEASE_4_2_5.md)

An open-source AI workspace inside Roblox: chat with your chosen model, inspect
the game, build scripts, and run tools. Use it on its own or embed it in a host script.

[Get started](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/GETTING_STARTED.md) · [Documentation](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/README.md) ·
[Provider guides](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/providers/README.md) · [Discord](https://discord.gg/9xYyyYuKap)

## Start

Run the published client in your executor:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Project-Ptolemy/ProjectUAI/main/dist/uai.lua"))()
```

1. Set a master password, or explicitly choose **Continue without encryption**.
2. Open **Providers**, add a service from the library, and select a model.
3. Choose a tool permission mode under the composer and send your first message.

**No provider is added automatically.** Choose a hosted service, an available free
route, or a local server from Providers. The highlighted HCNSEC preset leads the
Free tier and uses your personal API key.
[HCNSEC setup](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/providers/hcnsec.md) · [Provider migration](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/providers/migration.md)

Set **Requests per minute** under **Settings → Behaviour → Model requests** to match your service's
quota, such as 1, 2 or 10. Each provider can also have its own limit. `0` leaves
that limit off; queued requests remain cancellable.
After startup, **What's New** opens once for each new client release; later
executions of that version keep it closed.

New installations use **Allow everything**; choose **Ask first** to review tool
calls before they run. Stop cancels further work, but does not undo applied changes.

## What you can do

- **Keep technical knowledge:** [Master Vault](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/MASTER_VAULT.md) stores
  searchable Markdown recipes, bug fixes, remote contracts and project notes,
  with bundled starters, sources and game/project scopes. It works locally.
- **Work toward an objective:** [Micro-goals](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/MICRO_GOALS.md) keep dependent
  tasks, completion criteria, results and blockers with each conversation.
- **Customize UAI:** [UI mods](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/UI_MODS.md) support appearance presets,
  workspace panels and unrestricted native scripts, with source review,
  version history, portable exports and safe-mode recovery.
- **Delegate work:** choose **Read only** or **Full access** for subagents.
  Each worker retains the parent conversation's tool scope and explicit denials.
- **Chat and organize:** activity disclosures for progress, reasoning and
  tool calls, plus conversation folders, retained-history search, Markdown
  exports, command search and background agent progress.
- **Build scripts:** a shared Code workspace with files, syntax checks, source
  history, saved step-by-step goals, project starters and managed execution.
- **Connect your tools:** the optional local bridge provides Cowork in a browser,
  MCP access, installed CLI routes, and [Obsidian vault support](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/OBSIDIAN.md).
  Roblox discovers the Windows desktop app automatically; manual native bridging
  has been removed.
- **Embed the client:** connect host scripts through the [embedding SDK](Embedding-SDK).

Open **Find a command** in the app menu, or press **Ctrl+K** when no text field is
focused. Search settings, actions and conversation titles without leaving a draft.

## Choose a guide

| Task | Guide |
| --- | --- |
| First message and provider setup | [Getting started](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/GETTING_STARTED.md) |
| Search, organize and export chats | [Conversations](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/CONVERSATIONS.md) |
| Keyboard navigation | [Shortcuts](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/SHORTCUTS.md) |
| Build a reusable technical knowledge base | [Master Vault](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/MASTER_VAULT.md) |
| Plan, pause and resume focused tasks | [Micro-goals](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/MICRO_GOALS.md) |
| Customize and share the native application | [UI mods](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/UI_MODS.md) |
| Connect a local Obsidian vault | [Obsidian](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/OBSIDIAN.md) |
| Browser workspace and bridge | [Bridge setup](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/bridge/README.md) |
| Windows launcher | [Desktop app](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/desktop/README.md) |
| Write a script | [Script development](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/SCRIPT_DEVELOPMENT.md) |
| Maintain an existing UI LIB script | [UI LIB archive](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/archive/ui-library/README.md) |
| Keys, passwords and transferring settings | [Configuration](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/CONFIGURATION.md) |
| Diagnose a problem | [Troubleshooting](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/TROUBLESHOOTING.md) |
| Contribute or build from source | [Development](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/docs/DEVELOPMENT.md) |

See [release notes](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/CHANGELOG.md) for changes and [SPEC.md](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/SPEC.md) for the
engineering contract. Executor capabilities and provider limits vary; offline
checks do not establish native Roblox rendering or input behavior.

## Unload and support

Choose **Unload UAI** in the app/profile menu, or run:

```lua
getgenv().UAI.destroy()
```

[Join Discord](https://discord.gg/9xYyyYuKap) for help and project news.
[MIT licensed](https://github.com/Project-Ptolemy/ProjectUAI/blob/main/LICENSE).
