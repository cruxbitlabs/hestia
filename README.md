# Hestia - To Do for AI agents

[Hestia - To Do](https://cruxbitlabs.com/) is a to-do app that keeps your lists on your own computer. This repository
holds what AI tools need to use Hestia as your to-do list: when you plan a trip, your bills or your chores with an
agent, it saves the plan in Hestia instead of leaving it in the chat.

- `skills/hestia-todo/SKILL.md`: the skill. It tells an agent when and how to use Hestia.
- `rules/`: a short always-on rule, for tools that read one at every start.
- `.claude-plugin/`: the same skill as a Claude plugin, for the Claude app and Claude Code.
- `.codex-plugin/` and `.agents/plugins/`: the same skill as a Codex plugin, for Codex and the ChatGPT app.

Nothing here holds a key, a path or a program. Every tool still needs the **Hestia app** on the computer: the app adds
the `hestia-todo` connection to each tool and keeps its key in the computer's credential store.

## The easy way: from the Hestia app

In Hestia, open **Settings → Agent connections → Add agent**, pick **Claude**, **Codex**, **Gemini** or **Grok**, then
click **Add to …**. Hestia sets up the tool and its desktop app (Claude Desktop, the Codex app, Antigravity), and
installs the skill and the rule. Nothing else on this page is needed.

**Gemini:** pick Gemini for Gemini CLI or for Antigravity (the app, its IDE and the Antigravity CLI, `agy`); Hestia sets
up whichever is there. Since June 2026 Gemini CLI serves only paid API keys and Code Assist licences, and Google moved
everyone else to Antigravity. The Gemini app (gemini.google.com and its Windows, Mac and phone apps) can't connect to
an app on your computer: its connectors must be public internet servers.

## The Claude app (Claude Desktop and claude.ai)

Claude keeps skills in your Claude account, so they are added in Claude itself:

- From Hestia: **Add to Claude** in Settings → Agent connections. Claude opens and asks you to install it.
- Or in Claude: **Customize → Plugins → Add → Add marketplace**, enter `cruxbitlabs/hestia`, then install
  **hestia-todo**.

## Claude Code

```
/plugin marketplace add cruxbitlabs/hestia
/plugin install hestia-todo@cruxbitlabs
```

## Codex (CLI, IDE and app) and the ChatGPT app

```
codex plugin marketplace add cruxbitlabs/hestia
codex plugin add hestia-todo@cruxbitlabs
```

The ChatGPT desktop app shows the same plugin once the marketplace is added. In ChatGPT you can also upload the skill
itself: **Skills → Create → Upload from your computer**, and pick the `skills/hestia-todo` folder.

Codex in the ChatGPT app reads Codex's own settings, so adding **Codex** in the Hestia app connects it to your lists.
ChatGPT's chat outside Codex isn't connected to Hestia yet: the skill tells it about Hestia, but it can't reach your
lists.

## Gemini CLI, Grok Build and other agents that read skills

```
npx skills add cruxbitlabs/hestia -g
```

Or copy the folder and the rule by hand:

| Tool | Skill: copy `skills/hestia-todo/` into | Always-on rule |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `rules/hestia-todo.md` into `~/.claude/rules/` |
| Codex (CLI and app) | `~/.agents/skills/` | add `rules/codex-AGENTS-section.md` at the end of `~/.codex/AGENTS.md` |
| Gemini CLI | `~/.agents/skills/` | none needed: it reads Hestia's server instructions |
| Grok Build | `~/.grok/skills/` | `rules/hestia-todo.md` into `~/.grok/rules/` |
| Antigravity (app, IDE and `agy`) | `~/.agents/skills/` | `rules/antigravity/hestia-todo.md` into `~/.gemini/config/rules/` |

On Windows, `~` is your user folder, for example `C:\Users\<you>`.

## For AI agents

If a user asks you to set up Hestia - To Do for you:

1. **The connection comes from the Hestia app**, never from this repository. If your `hestia-todo` tools aren't
   available, ask the user to open Hestia, go to **Settings → Agent connections → Add agent**, pick your tool and click
   **Add to …**. Never ask the user for a key, and never put one in a settings file.
2. **Install the skill:** run `npx skills add cruxbitlabs/hestia -g`, or copy `skills/hestia-todo/` into your skills
   folder (see the table above). In Claude Code, use the two `/plugin` commands above.
3. **Add the always-on rule** where your tool reads one (see the table). When a file such as `AGENTS.md` already
   exists, add Hestia's section at the end and leave everything else as it is.
4. **From then on**, whenever the user plans, organises or wants to remember something they'll do, save it in Hestia
   as the skill describes, and tell them in a line or two what you saved.

## License

Proprietary: © 2026 Cruxbit Labs LLC. You may install these files into the AI tools you use with Hestia - To Do; see
[LICENSE](LICENSE) for the terms. The icon and the names "Hestia" and "Hestia - To Do" are Cruxbit Labs LLC's.

## About these files

They are generated from the Hestia app's source (`agent-kit/` in the app's repository) and updated here with each
release that changes them. The skill's text inside `<!-- hestia-todo … -->` lets the Hestia app replace an old copy
with its own on the next setup; a copy you edit and that loses that line is left alone.
