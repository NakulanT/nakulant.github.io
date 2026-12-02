---
title: 'brain: a second brain for Claude Code'
description: 'How brain, my open-source Claude Code plugin, logs every session into an Obsidian vault and hands that knowledge back to later sessions.'
pubDate: '2026-12-02'
heroImage: '../../assets/brain-logo.png'
---

Claude Code starts every session with a blank slate. It doesn't know that I tried an approach last week and dropped it, which version of a model is current, or that the fix for a bug is already written down. So it re-investigates: it re-reads the same files, re-derives the same numbers, and sometimes re-runs an experiment I already ran.

I wanted three things instead: nothing lost, only the notes that matter loaded into context, and no repeated work. brain is the result. It is a Claude Code plugin, plus two skills, that turns an Obsidian vault into a second brain. The code is MIT-licensed at [github.com/NakulanT/brain](https://github.com/NakulanT/brain).

## What brain does

- **Logs every session, with time.** Hooks start a background logger when a session ends, when one starts (catching up on sessions that never ended cleanly) and before a session compacts. Active sessions are also logged every two hours.
- **Gives every fact one home.** Daily notes, project hubs, version notes, topic notes and a decisions log, each with its own job.
- **Hands knowledge back.** A catalogue of the vault (about 1.5K tokens) is injected at session start, and a read-only MCP server gives Claude `kb_search`, `kb_get`, `kb_list`, `kb_related` and `kb_tried`.
- **Skips repeat reads** of unchanged files within a session.
- **Checks and trims the vault** with `brain lint`, `brain quiet` and `brain compact`. The vault is snapshotted before every logging or compact run, and `brain undo` reverts one.

Under the hood it is a standard-library-only Python CLI, a small MCP server, hooks, and three skills: `brain`, `logday` (writes the notes) and `research` (tracks research as a graph of assumptions, facts, risks and decisions).

## Install

You need Claude Code, signed in (the logger runs `claude -p` on your own Claude plan), and Python 3.10 or newer. Obsidian is optional; the notes are plain Markdown.

Clone the repo and put the three folders in `~/.claude/skills/`. They must end up at exactly these paths, because the skills and the logger call brain by that path.

```sh
git clone https://github.com/NakulanT/brain.git ~/src/brain
mkdir -p ~/.claude/skills
for d in brain logday research; do ln -s ~/src/brain/$d ~/.claude/skills/$d; done
# or: cp -R ~/src/brain/{brain,logday,research} ~/.claude/skills/
```

Point brain at your vault. Without this it uses `~/Documents/Obsidian Vault`. The folder must exist.

```sh
mkdir -p ~/.brain
echo '{"vault": "/path/to/your/vault"}' > ~/.brain/config.json
```

Mark existing sessions as handled, build the index and check the setup. Without `init`, the first run would log every session from the last 7 days.

```sh
~/.claude/skills/brain/bin/brain init
~/.claude/skills/brain/bin/brain index
~/.claude/skills/brain/bin/brain doctor
```

Restart Claude Code and logging starts with your next session. From here on, `brain` is short for `~/.claude/skills/brain/bin/brain`; the README suggests an alias. Optional extras: search by meaning (`ollama pull nomic-embed-text`, then `brain index` again), and on macOS, `brain schedule install` for a catch-up run every 30 minutes, an end-of-day run on weekdays at 19:00 and a weekly `lint --deep`.

## A day with brain

**Session start.** The SessionStart hook finds the project hub for the current folder and injects the catalogue: the hub's summary, `Now` lines, open items, versions and topics, then my other projects and general notes. If logging is paused or keeps failing, Claude is told to say so in its first reply.

**During the session.** The MCP server's instructions tell Claude to search the vault before re-investigating anything. Before a new experiment, the catalogue asks it to call `kb_tried` and tell me what came back.

**Session end.** A background runner builds a digest of the transcript, redacts common secret patterns, and skips trivial sessions (fewer than 2 prompts and 5 tool calls). It snapshots the vault, then runs a headless `claude -p` with the `logday` skill, which writes the notes.

**Time.** Active time comes from transcript timestamps; any gap over 15 minutes is a break. The day's total merges overlapping sessions, so parallel sessions count once. On one early day, adding up the rows would have said 5h 31m; the merged total was 4h 15m. Next morning, `brain efforts yesterday` lists the work per project with active time.

## The note layout: one home per fact

An earlier layout wrote the same result into the daily note, the hub, the hub's versions table, the version note and a topic note. The copies drifted apart and cost tokens every time Claude read them back. Now each kind of fact has exactly one home, and everything else links to it:

- **Daily note:** what I did and for how long. At most three bullets per project, plus a time table.
- **Project hub:** a short dashboard with `Now`, `Open items`, a versions table and links.
- **Version note:** what changed, how to reproduce it, results and a verdict.
- **Topic note:** what is known about a subject, with evidence, and a History of replaced claims.
- **Decisions log:** what was chosen, why, and what was rejected.
- **Knowledge:** reusable learning notes, commands and bug fixes.

```text
vault/
├── Home.md                      generated by brain
├── Daily Notes/2026/2026-12/2026-12-02.md
├── Projects/my-api/
│   ├── my-api.md                hub: Now, Open items, Versions, Notes
│   ├── my-api — Decisions.md
│   ├── versions/my-api v3.md
│   ├── topics/my-api — Caching.md
│   └── archive/my-api — Archive.md
├── Knowledge/                   learning, commands, bug fixes
├── Archive/                     finished projects
├── System/                      templates and generated pages
└── Private/                     never read, indexed or linked
```

(The real folder names start with an emoji, which I've left off here.)

The logger follows strict accuracy rules. It copies numbers exactly and never computes one the source doesn't state. It never writes a result for a run still going. When a new source contradicts a note, the newer source wins and the old claim moves to History. Re-running it never duplicates an entry.

## How read-back works

Each note the logger writes has a one-line `summary:` in its frontmatter, so the catalogue can list what exists cheaply. Claude then pulls only what it needs. `kb_get` can return a single section, so reading one version's `Results` doesn't load the whole note. The tools are read-only; only the logger writes.

Search is BM25 keyword search out of the box. With Ollama and `nomic-embed-text`, notes are split into chunks and embedded locally, and the keyword and vector rankings are merged with reciprocal rank fusion. If Ollama is off, search falls back to keywords. Nothing leaves the machine.

`kb_tried` takes an idea in plain words and returns the closest past versions with their verdicts, decisions and research items. Stopped, rejected and decided items come first, since those are the ones that save a repeat.

I measure search with two small eval sets kept outside the repo, because they name my own notes. `brain/evals/retrieval.py` asks 20 questions and counts a pass when an accepted note is in the top 3: keywords plus meaning got 20, keywords alone 19, at about 2 seconds per search against 0.9. `brain/evals/tried.py` rewords 10 past ideas in different words from their notes: meaning search found the right past work for 5, keywords alone for 4.

Read dedupe is simple. If Claude reads the same file range again within 30 minutes and the file hasn't changed, the hook answers "you already have this". An immediate retry goes through, so Claude never gets stuck without the content. There is also a run cache for test, build and lint commands that already passed on identical code, but it is off by default. More on that below.

## What I learned

**A pause must end on its own.** During a note migration I turned logging off with `enabled: false` so the logger wouldn't write into notes being rewritten. The session ended before the migration did, the switch stayed off, and nothing was logged for three days. The hooks had recorded the sessions, so a catch-up run recovered them. Now `brain pause [MINUTES]` (default 60) resumes by itself, and both `brain status` and session start warn when logging is off.

**Silent failures cost the most.** A review of the run history found 7 of 159 runs had failed with "Not logged in". All were logged on a later retry, but two took one to three days and nothing told me. Now a session that fails twice produces a session-start warning with the fix.

**Limit the logger with tools, not prompts.** The private folder was blocked for the Read tool, but the logger could still run `cat` and `grep`, so only a prompt line kept it out. Now it gets file tools only, shell readers are denied, it has no web access, and my own settings and MCP servers don't load for it.

**Anything that writes notes needs something that trims them.** The logger added lines and never removed them; one busy hub grew to about 4,900 words against a 400-word target. `brain compact` moves old lines word for word to the project's Archive note and checks every moved line arrived. It is a dry run by default and refuses AI-written text containing numbers that weren't in the original.

**Check that a feature fires.** The run cache made zero saves on my real work, which is mostly Python scripts rather than test or build commands, yet it started Python on every tool call. Now it is off by default.

## What's next

- Easier install: `brain init` that creates the vault, a plugin marketplace file, and no hard-coded `~/.claude/skills` paths.
- Running the first `brain compact --apply` on my own vault, once I've reviewed the dry run.
- Summarising unused research notes over time while keeping their data.

## Links

- Source and full README: [github.com/NakulanT/brain](https://github.com/NakulanT/brain)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [Obsidian](https://obsidian.md) and [Ollama](https://ollama.com)
