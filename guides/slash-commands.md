# Slash commands overview

Available on: Antigravity App, Antigravity CLI, Web, IDE extensions (VS Code, Visual Studio, Eclipse, JetBrains, Android Studio, Zed, Xcode), Antigravity IDE

Slash commands are shortcuts for agent workflows and tools. Type `/` in the prompt box of the **Antigravity App** or the **Antigravity CLI** to open the command menu, and keep typing to filter it.

The commands below are grouped by what you want to do, and each one links to its guide. **Available on** lists where you can use it: the Antigravity App (App), the Antigravity CLI (CLI), Antigravity Web (Web), or IDE extensions. IDE extensions means VS Code, Visual Studio, and Eclipse unless noted. The standalone Antigravity IDE has the same commands as the VS Code extension.

For keyboard shortcuts, CLI launch flags, and a single-page quick reference, see the [command cheat sheet](https://antigravity.google/docs/cheatsheet). For every CLI command, including utilities such as `/clear`, `/help`, and `/model`, see [CLI commands](../reference.md).

## Plan before you build

Agree on the approach before the agent changes any code.

| Command | What it does | Available on |
| :-- | :-- | :-- |
| [`/plan`](../commands/plan.md) | Explores the codebase, clarifies requirements, and drafts a reviewable implementation plan before any edits. | App, CLI, IDE extensions (all editors) |
| [`/grill-me`](../commands/grill-me.md) | Interviews you one question at a time, with a recommended answer for each, before the agent starts work. | App, CLI, IDE extensions |

For example:

```prompt
/plan Refactor our authentication middleware to support OIDC token verification with JWKS caching
```

To turn the interview into a plan, use both: `/plan /grill-me <task>`.

## Delegate work

Give the agent more autonomy, deeper reasoning, more agents, a browser, or a schedule.

| Command | What it does | Available on |
| :-- | :-- | :-- |
| [`/goal`](../commands/goal.md) | Keeps working, without pausing for confirmation, until the goal is verified complete. | App, CLI, IDE extensions |
| [`/boost`](../commands/boost.md) | Runs multi-agent deep reasoning on hard bugs, race conditions, and algorithms. Paid plans only. | App, CLI, IDE extensions |
| [`/swarm`](../commands/swarm.md) | Splits a task between named agents and a verifier that coordinate on a shared message board. All plans. | App, CLI, Web |
| [`/teamwork`](../commands/teamwork.md) | Starts a team of agents for multi-day projects, migrations, and research. Paid plans only. | App, CLI, IDE extensions |
| [`/run-workflow`](../commands/run-workflow.md) | Writes and runs a script that orchestrates many agents in parallel and sequential phases. All plans. | App, CLI |
| [`/browser`](../commands/browser.md) | Hands UI testing, screenshots, and web checks to a browser subagent, in the App’s built-in browser or in Chrome. | App, CLI, IDE extensions |
| [`/automation`](../commands/automation.md) | Sets up a recurring background task that you manage in the Automations tab. | App, Web |
| [`/schedule`](../commands/schedule.md) | Wakes the agent later in the same conversation, once or on a recurring schedule. | App, CLI, IDE extensions |

To choose between `/boost`, `/swarm`, and `/teamwork`, see [Choose between Swarm, Teamwork, Boost, and subagents](../commands/swarm.md#choose-between-swarm-teamwork-boost-and-subagents).

For example:

```prompt
/schedule "0 9 * * 1-5" Run git fetch, prune stale local branches, and summarize pending PR reviews.
```

```prompt
/browser Open http://localhost:3000/dashboard, verify that the analytics charts render, and capture a screenshot.
```

## Get help

Ask a side question, search your code, talk to the agent or dictate, get a visual explanation, or ask how to use Antigravity.

| Command | What it does | Available on |
| :-- | :-- | :-- |
| [`/btw`](../commands/btw.md) | Answers a side question in a read-only fork of the conversation, without interrupting the agent or adding to its history. | App, CLI, IDE extensions |
| [`/codesearch`](../commands/codesearch.md) | Searches the code in your workspace without leaving the session. | CLI |
| [`/voice`](../commands/voice.md) | Talks with the agent out loud in voice mode, or dictates a prompt with a live transcript. | CLI |
| [`/generative_ui`](../commands/generative-ui.md) | Builds an interactive widget, such as a diagram, chart, or explainer, in the side panel or inline in the conversation. | App |
| [`/antigravity-guide`](../commands/antigravity-guide.md) | Answers questions about using and configuring Antigravity from the official documentation. | App, CLI |

For example:

```text
/btw Which file did you say defines the UserSession interface?
```

## Review and manage sessions

Check changes, compact or inspect context use, reopen past conversations, and monitor running agents.

| Command | What it does | Available on |
| :-- | :-- | :-- |
| [`/diff`](../commands/diff.md) | Shows workspace changes, commit history, and the agent’s turns in an interactive diff viewer. | CLI |
| [`/compact`](../commands/compact.md) | Summarizes the conversation so far into a checkpoint to free up space in the model’s context window. | App, CLI |
| [`/context`](../commands/context.md) | Shows how much of the model’s context window the conversation uses. | CLI |
| [`/resume`](../commands/resume.md) | Finds and reopens a past conversation. | CLI |
| [`/agents`](../commands/agents.md) | Switches between custom agents and monitors background subagents. | CLI |

For example:

```prompt
/compact Keep the API schema findings, and now add integration tests for the handler.
```

## Customize the agent

Teach the agent how you work and add new capabilities.

| Command | What it does | Available on |
| :-- | :-- | :-- |
| [`/learn`](../commands/learn.md) | Turns corrections from the session into rules or skills, through a proposal you approve. | App, CLI, IDE extensions |
| [`/agy-customizations`](../commands/agy-customizations.md) | Loads the customization reference so the agent can create, fix, or explain rules, skills, plugins, hooks, and MCP servers. | App, CLI, IDE extensions |
| [`/mcp-app-development`](../commands/mcp-app-development.md) | Loads the MCP Apps development guide so the agent can build, theme, package, or debug interactive MCP App plugins. | App |
| [`/plugin`](https://antigravity.google/docs/plugins) | Manages your plugins and browses the Marketplace. | App, CLI, IDE extensions |

## Configure the CLI

Adjust how the Antigravity CLI reasons, asks for permission, and looks.

| Command | What it does | Available on |
| :-- | :-- | :-- |
| [`/permissions`](../commands/permissions.md) | Manages the agent’s permission rules in an interactive panel. | CLI |
| [`/effort`](../commands/effort.md) | Sets how much reasoning effort the model spends, trading speed for depth. | CLI |
| [`/statusline`](../commands/statusline.md) | Turns the status line on or off, or sets a command that renders it. | CLI |
| [`/title`](../commands/title.md) | Turns live terminal window titles on or off. | CLI |

## Account and updates

Check your quota and credits, and see what’s new in the CLI.

| Command | What it does | Available on |
| :-- | :-- | :-- |
| [`/usage`](../commands/usage.md) | Shows how much of your model quota you’ve used. | CLI, IDE extensions (JetBrains, Android Studio, Zed, Xcode) |
| [`/credits`](../commands/credits.md) | Shows your AI credit balance, with links to buy more. | CLI |
| [`/changelog`](../commands/changelog.md) | Opens the Antigravity CLI release notes in your terminal. | CLI |

## Next steps

*   [Command cheat sheet](https://antigravity.google/docs/cheatsheet): One-page quick reference for keyboard shortcuts, CLI launch flags, slash commands, and customization file paths.
*   [CLI commands](../reference.md): Every CLI slash command, keyboard shortcut, and command-line flag.
*   [Implementation plans](https://antigravity.google/docs/implementation-plan): Review and approve the plans that `/plan` creates.
*   [Rules](https://antigravity.google/docs/rules) and [Skills](https://antigravity.google/docs/skills): Where `/learn` saves what the agent learns.
*   [Plugins](https://antigravity.google/docs/plugins) and [Marketplace](https://antigravity.google/docs/marketplace): Find and install extensions with `/plugin`.
