---
name: continue-claude-code
description: Resume a Claude Code session inside Cursor (or another Claude Code instance) by locating its JSONL transcript, reconstructing context (goal, decisions, completed work, exact stopping point), classifying tasks as DONE / PARTIAL / NOT DONE, and continuing execution from where the previous session left off without redoing finished work. Use when the user asks to continue a Claude Code session, resume Claude Code, pick up where Claude Code left off, finish a paused session, continue a session by name, or mentions a `.claude/` session, transcript, session id, or named Claude Code session (e.g. "continue the AlfredStarter session"). Also triggers on `/continue-claude-code` and on requests like "read the last claude code transcript and keep going".
---

# Continue Claude Code

Resume a paused or completed Claude Code session by reading its transcript, reconstructing context, and continuing from the exact stopping point — without redoing finished work.

## Workflow

1. **Locate** the session transcript (by name, by recency, or by explicit path).
2. **Read** the full transcript with `Read` (never `cat`).
3. **Reconstruct** goal, decisions, completed work, and stopping point.
4. **Classify** tasks (DONE / PARTIAL / NOT DONE) using `TodoWrite`.
5. **Verify** the workspace matches what the transcript implies.
6. **Continue** execution from the next unfinished step.

## 1. Locate the Session

Claude Code stores transcripts as JSONL files in two common places:


| Location                                        | Use case                                                                                                                               |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `~/.claude/projects/<encoded-cwd>/<uuid>.jsonl` | Live global sessions. `<encoded-cwd>` is the absolute cwd with `/` and `.` replaced by `-` (e.g. `/Users/me/proj` → `-Users-me-proj`). |
| `<repo>/.claude/sessions/*.jsonl`               | Local snapshots saved into a repo (often via `session-stripper` or a manual copy).                                                     |


Live runtime metadata lives at `~/.claude/sessions/<pid>.json` and contains `sessionId`, `cwd`, `name`, `status`, `startedAt`, `updatedAt`.

### Selection rules

1. **Named session** (e.g. "continue the AlfredStarter session"): match against the session's user-set name.
2. **Most recent**: pick the JSONL with the latest mtime under the project directory for the current cwd.
3. **Explicit path**: use it directly.
4. **Ambiguous**: ask the user, showing name, mtime, size, sessionId for the top candidates.

```bash
# All sessions for the current workspace, newest first
ls -lat ~/.claude/projects/$(pwd | sed 's|/|-|g; s|\.|-|g')/*.jsonl 2>/dev/null

# Find a session by user-set name (set via /rename in Claude Code)
rg -l '"customTitle":"<NAME>"|"agentName":"<NAME>"|"name":"<NAME>"' \
   ~/.claude/projects ~/.claude/sessions

# Live runtime metadata files (one per running pid)
ls -lat ~/.claude/sessions/*.json
```

## 2. Read the Transcript

Use `Read` to load the full file. For very large transcripts, read in offset/limit chunks but cover the entire chain — skipping the middle hides decisions you'll repeat.

Each line is one JSON object. The `type` values you care about:


| `type`                                              | What it carries                                                                                                                                          |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `user`                                              | User message. `message.content` is a string or an array of content blocks. May include `<system-reminder>` meta entries — those are not real user turns. |
| `assistant`                                         | Assistant turn. Content blocks include `text`, `tool_use` (with `name` + `input`), and `thinking`.                                                       |
| `system` (`subtype: local_command`)                 | Slash-command events (`/rename`, `/compact`, `/clear`) and their stdout.                                                                                 |
| `summary`, compact-boundary                         | Marks earlier compaction. Pre-cut content is replaced by a summary; trust it as background, not as evidence of file state.                               |
| `custom-title`, `agent-name`                        | Session naming events (from `/rename`).                                                                                                                  |
| `attachment`, `file-history-snapshot`               | Attached files and file snapshots.                                                                                                                       |
| `permission-mode`, `last-prompt`, `queue-operation` | Runtime state — usually skippable for context.                                                                                                           |


Useful chain fields on most entries: `parentUuid`, `uuid`, `timestamp`, `sessionId`, `cwd`, `gitBranch`.

If tool inputs/results are empty, the transcript was likely processed by `session-stripper`. The conversation flow still tells you intent and decisions — fall back on the user/assistant text and re-Read files when you need actual content.

## 3. Reconstruct Context

Produce an internal summary covering:

1. **Goal** — derived from the first 1–3 user messages and any referenced PRD, plan file, or `/plan`.
2. **Approach & decisions** — patterns, libraries, file layout, naming conventions, branching strategy that the previous session committed to.
3. **Work completed** — files created/edited (`Write`/`Edit`/`MultiEdit` tool_use entries), commands run (`Bash`), tests/builds that passed.
4. **Stopping point** — the last assistant turn, the last tool call, and the last user message. Note whether the assistant was mid-task, awaiting input, or had finished cleanly.
5. **Repo state** — `gitBranch` from the transcript vs current `git status` / `git log`.

## 4. Classify Tasks

Extract every task — explicit (TODO list, plan checklist, `TodoWrite` entries) or implicit (asks the user made that weren't yet addressed). Materialize them with `TodoWrite`, tagging:

- **DONE** — strong evidence in the transcript and confirmed in the workspace.
- **PARTIAL** — started but incomplete; spell out exactly what's missing.
- **NOT DONE** — mentioned but not started.

Cross-check `DONE` items against the actual workspace before trusting them. A transcript may show an `Edit` that was later reverted, a file that no longer exists, or work that happened on a different branch.

## 5. Verify Before Editing

Drift between transcript and disk is common. Before editing any file the previous session touched:

- `Read` the file to confirm its current contents.
- Check `git status` and `git log` on the relevant branch.
- If the transcript references a file that no longer exists, decide whether to recreate or skip — don't assume.

## 6. Continue Execution

Rules:

1. **Continue, don't restart.** Edit existing files; don't recreate them. Honor established naming, patterns, libraries, and architectural decisions.
2. **Do not redo completed work.** If a file already exists in the state the transcript expects, move on.
3. **Stay on the same branch** (from transcript `gitBranch`) unless the user says otherwise.
4. **Match style.** Keep the previous session's commit message tone, code style, and comment density.
5. **Ask only when blocked.** Missing credentials, ambiguous specs, or destructive choices warrant a question. Style nits and reasonable defaults do not.

## Output Template

Reply in this shape *before* taking the next action, then immediately start executing:

```markdown
**Resumed**: <session name or sessionId> · branch `<gitBranch>` · last activity <timestamp>

**Goal**: <one sentence>

**Status**:
- DONE: <bullets with evidence — file paths, commits>
- PARTIAL: <bullet — what's missing>
- NOT DONE: <bullets>

**Next action**: <specific, concrete step>
```

Then start that next action in the same turn. Do not wait for confirmation unless step 6 rule 5 applies.

## Quick Reference

```bash
# Sessions for the current workspace, newest first
ls -lat ~/.claude/projects/$(pwd | sed 's|/|-|g; s|\.|-|g')/*.jsonl 2>/dev/null

# Sessions saved into the repo
ls -lat ./.claude/sessions/*.jsonl 2>/dev/null

# Find a named session anywhere
rg -l '"customTitle":"AlfredStarter"' ~/.claude/projects ~/.claude/sessions

# Peek at a session's first user prompt and its name
rg -m1 '"type":"user"|"customTitle"|"agentName"' <session>.jsonl
```

## Related Skills

- `session-stripper` — if the transcript is too large to load, strip tool I/O and thinking first, then continue.

