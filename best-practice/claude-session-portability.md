# Session Portability Best Practice

![Last Updated](https://img.shields.io/badge/Last_Updated-Jun%2024%2C%202026-white?style=flat&labelColor=555)

How Claude Code sessions move (or don't move) between the local terminal, the web (`claude.ai/code`), the Desktop app, and other devices — plus the manual bridges for context that can't be teleported.

<table width="100%">
<tr>
<td><a href="../">← Back to Claude Code Best Practice</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## TL;DR

- **Each runner keeps its own session store.** There is **no automatic sync** between CLI, web, and Desktop.
- **CLI handoff is one-way:** you can pull a web session *down* into the terminal (`--teleport`), but you **cannot push** a running terminal session *up* to the web from the CLI.
- Only the **Desktop app** can send a local session to the web (its "Continue in" menu).
- Cloud sessions read only **repo-committed** `.claude/` — your user-level `~/.claude/` does not travel.

---

## Portability Matrix

| From → To | Supported? | How |
|-----------|------------|-----|
| Local CLI → Local CLI (same dir) | ✅ | `--continue` / `-c`, `--resume` / `-r`, `/resume` |
| Web (`claude.ai/code`) → Local CLI | ✅ | `--teleport` or `/teleport` (`/tp`) — fetches the branch **and** conversation |
| Local CLI → Web | ❌ from CLI | Not possible from the terminal; use the Desktop "Continue in" menu, or a [manual bridge](#manual-bridges) |
| Local CLI → Desktop app | ✅ | `/desktop` (`/app`) — macOS & Windows only |
| Desktop app → Web | ✅ | Desktop "Continue in" menu |
| Local CLI ↔ phone / tablet / browser | ✅ (control, not copy) | `/remote-control` (`/rc`) — drive the running local session from another device |
| New cloud session (no history) | ✅ | `claude --remote "<prompt>"` — starts fresh, does **not** carry CLI history |
| Auto-sync across all devices | ❌ | No shared store; bridge manually |

---

## Commands & Flags

### Resume a local session (same machine)

| Command | What it does |
|---------|--------------|
| `claude --continue` / `-c` | Resume the most recent session in the current directory |
| `claude --resume` / `-r` | Interactive picker; or `claude --resume <id\|name>` to target one |
| `claude --resume <session-id>` | Resume a headless (`-p`) / SDK session that won't show in the picker |
| `claude --from-pr <number\|url>` | Resume the session linked to a PR |
| `--fork-session` | Branch a new session ID when resuming (with `--resume`/`--continue`) |
| `/resume` (alias `/continue`) | Switch conversations from inside an active session |

Full flag reference: [`claude-cli-startup-flags.md`](claude-cli-startup-flags.md#session-management).

### Move across surfaces

| Command | What it does |
|---------|--------------|
| `--teleport` / `/teleport` / `/tp` | Pull a web session into the local terminal (branch + conversation). Requires a claude.ai subscription |
| `--remote` | Create a **new** web session on claude.ai for the current repo |
| `/remote-control` / `/rc` | Make the running local session drivable from any device |
| `/desktop` / `/app` | Continue the current CLI session in the Desktop app (macOS/Windows) |

Built-in command reference: [`claude-commands.md`](claude-commands.md).

---

## Where sessions live

- **Local transcripts:** `~/.claude/projects/<project>/<session-id>.jsonl` (JSONL — one object per message / tool use / metadata entry). `<project>` is derived from the working-directory path.
- **Override location:** set `CLAUDE_CONFIG_DIR`.
- **Retention:** local files are removed after **30 days** of inactivity by default; tune with `cleanupPeriodDays` in `settings.json`.
- **Suppress writes:** `--no-session-persistence` (print mode) or `CLAUDE_CODE_SKIP_PROMPT_HISTORY=1`. Suppressed sessions do **not** appear in `--resume` / `--continue` / up-arrow history.
- **Web/cloud sessions** run in isolated, ephemeral containers — the repo is cloned fresh and the container is reclaimed after inactivity. They have **no access** to local `~/.claude/` history.

---

## Manual bridges

When no built-in handoff exists (most importantly **CLI → web**), carry context yourself:

1. **`/export`** the conversation in one session → paste into the other.
2. **Commit context to the repo** (a `HANDOFF.md`, notes under `.claude/`), push, then start the web session — it clones that state from GitHub. This is the most reliable bridge since cloud sessions only read repo-committed files anyway.
3. **Commit your shared config to the repo's `.claude/`** — user-level `~/.claude/CLAUDE.md`, skills, agents, and commands do **not** reach cloud sessions; only repo-committed `.claude/` does.

---

## Gotchas

- "I'll just continue my terminal session in the web app" — **you can't** directly from the CLI. Teleport goes web → terminal, not terminal → web.
- `--remote` does **not** resume your current work; it opens a brand-new cloud session.
- `/remote-control` shares control of a *live* local session — it does not copy history to the other device.
- Web sessions ignore your personal `~/.claude/` config; commit anything you need into the repo's `.claude/`.

---

## Sources

- [Claude Code Sessions](https://code.claude.com/docs/en/sessions)
- [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)
- [Remote Control](https://code.claude.com/docs/en/remote-control)
- [CLI reference](https://code.claude.com/docs/en/cli-reference)
