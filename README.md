# CLAUDE.md — a working contract for coding agents

The core of this repo is [`CLAUDE.md`](./CLAUDE.md), with longer guidance in [`docs/`](./docs) that the agent reads only when it needs it. `CLAUDE.md` is the instruction set I give Claude Code (and any other coding agent) at the start of every session. It tells the agent how to think, when to write code instead of guessing, what "done" means, and how to talk to me.

It is opinionated on purpose. Most of the ideas come from [Andrej Karpathy](https://x.com/karpathy) and [Garry Tan](https://x.com/garrytan). The fan-out + harsh critic loop is adapted from [Matt Shumer](https://x.com/mattshumer_), who runs it to replicate games (independent builder sub-agents per unit, a separate harsh critic judging blind side by side, loop until perfect); here it is generalized to any work. The self-rating rule (score your own work, loop until proud) comes from a [Nick Stinemates](https://x.com/nickstinemates) tweet. Some are mine.

You are meant to copy this, put your own name in it, delete what does not fit your stack, and make it better. Instructions for all three are below.

---

## What this actually does

A coding agent with no instructions defaults to the average of everything it has ever seen. That average is mediocre: it stops early, skips tests, invents libraries, and asks permission for things it should just do. `CLAUDE.md` is loaded into the model's context at the start of every session, so it acts as a standing contract that overrides that default. The agent reads it before it reads your request.

Think of it as the difference between hiring a contractor with no brief and hiring one with a one-page spec taped to the wall. Same contractor. Very different output.

---

## Install it (3 minutes)

### Claude Code

Claude Code automatically reads a file named `CLAUDE.md` from your project root (and from `~/.claude/CLAUDE.md` for a global version).

```bash
# from inside your project
curl -O https://raw.githubusercontent.com/<your-username>/Claude-Code-CLAUDE.md/main/CLAUDE.md
# or just copy the file in by hand
```

Then install the detailed guidance. `CLAUDE.md` points to these files at `~/.claude/docs/`, so they need to be there whether you install `CLAUDE.md` globally or per project. From a clone of this repo:

```bash
# macOS, Linux, Git Bash
mkdir -p ~/.claude/docs
cp docs/*.md ~/.claude/docs/
```

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$HOME\.claude\docs" | Out-Null
Copy-Item docs\*.md "$HOME\.claude\docs\"
```

This overwrites files with the same names. The installed files are copies: if you edit them in `~/.claude/docs/`, copy the changes back to `docs/` and commit them.

That is it. Start `claude` in your project and the rules are live.

### OpenAI Codex CLI, Cursor, Gemini CLI, and the rest

Most other agents read a file named **`AGENTS.md`** instead of `CLAUDE.md`. `AGENTS.md` is an emerging cross-tool standard (Codex CLI, Cursor, Gemini CLI, Jules, and others support it). The content is identical. Only the filename changes.

You do not want two copies drifting apart. Keep one source of truth and symlink the rest:

```bash
# CLAUDE.md is the real file; everything else points at it
ln -s CLAUDE.md AGENTS.md      # Codex CLI, Cursor, and the AGENTS.md standard
ln -s CLAUDE.md GEMINI.md      # Gemini CLI
```

Now Claude reads `CLAUDE.md`, Codex reads `AGENTS.md`, Gemini reads `GEMINI.md`, and all three are the same bytes. Edit once, every agent updates.

| Tool | File it reads | How to wire it up |
|---|---|---|
| Claude Code | `CLAUDE.md` | use as-is |
| OpenAI Codex CLI | `AGENTS.md` | `ln -s CLAUDE.md AGENTS.md` |
| Cursor | `AGENTS.md` (or `.cursor/rules/`) | `ln -s CLAUDE.md AGENTS.md` |
| Gemini CLI | `GEMINI.md` | `ln -s CLAUDE.md GEMINI.md` |
| GitHub Copilot | `.github/copilot-instructions.md` | copy the content in |
| Anything else | usually `AGENTS.md` | `ln -s CLAUDE.md AGENTS.md` |

If your tool does not follow symlinks, just copy the file and rename it. The rules do not care what the file is called.

---

## Make it yours (replace my name)

`CLAUDE.md` and some of the `docs/` files refer to me by name ("ask Olusegun", "How Olusegun wants to be talked to"). The agent uses that name as the human it answers to. Swap it for yours, from the root of your clone:

```bash
# macOS
sed -i '' 's/Olusegun/YOUR_NAME/g' CLAUDE.md docs/*.md

# Linux, Git Bash
sed -i 's/Olusegun/YOUR_NAME/g' CLAUDE.md docs/*.md
```

```powershell
# Windows PowerShell
Get-Item CLAUDE.md, docs\*.md | ForEach-Object {
  $text = [IO.File]::ReadAllText($_.FullName)
  [IO.File]::WriteAllText($_.FullName, $text.Replace('Olusegun', 'YOUR_NAME'))
}
```

If you already installed the files, copy them to `~/.claude/` again so the agent sees your name.

While you are in there, decide what else to change:

- **The LLM-access rule** tells the agent to follow whatever provider each project already uses. If you always want one provider or model, say so there.
- **The commit and push rule** lets the agent commit finished work but not push unless you ask. Loosen or tighten it to match how you work.
- **The third-party tooling rule** (under Safety) makes the agent get your approval before it installs skills, plugins, or MCP servers. I recommend keeping it.
- **The "read on demand" list** at the end of `CLAUDE.md` says when to read each `docs/` file. If you delete or rename one, update its entry.
