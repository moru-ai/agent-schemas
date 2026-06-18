# SESSION_STORY

> A reading of the Claude Code session JSONL format, in six parts.
> Each part goes one level deeper than the last.
> Each part is a story a human can walk through with a real file open beside them.

```
  Status of this memo         Field guide
  ────────────────            ──────────
  RFC 0001                    Category: Informational
  Inspired by IETF RFCs       Audience: humans reading session JSONL
  Tone borrowed from Feynman  Date: 2026-06
  Authored by humans + a CLI
```

---

## Part 1 — The elevator pitch

Imagine a long conversation with a very capable assistant. The assistant
reads your files, runs your shell, edits your code, asks you questions, and
sometimes spawns a friend to do a subtask in parallel. You want a transcript
of all of it — what was asked, what was answered, what was *not* said, what
the assistant decided on its own.

That transcript is one file: a `.jsonl` in `~/.claude/projects/<project>/`.
Each line is one event. The lines are append-only. Time flows down.

If you've never opened one, here is the whole thing in two sentences:

> A session is a sequence of JSON objects, one per line, that records the
> conversation between you, the Claude Code CLI, and the Anthropic API.
> The conversation has two layers: the **data plane** (the actual turns —
> your prompt, the assistant's answer, the tool calls in between) and the
> **control plane** (everything the CLI writes to keep itself honest — modes,
> hooks, progress, queue events, file backups, lifecycle metadata).

That's the whole idea. The rest of this document is a longer version of that
paragraph.

```
                ╔══════════════════════════════════════════════════╗
                ║              ~/.claude/projects/.../             ║
                ║                                                  ║
   YOU          ║    line 1   line 2   line 3   line 4   ...       ║
   ────────►    ║   ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐             ║
   prompt       ║   │ ▓▓▓ │  │ ░░░ │  │ ▓▓▓ │  │ ░░░ │   ...       ║
                ║   └─────┘  └─────┘  └─────┘  └─────┘             ║
   ◄────────    ║                                                  ║
   reply        ║   ▓ = data plane  (turns the model sees)         ║
                ║   ░ = control plane (CLI bookkeeping)            ║
                ╚══════════════════════════════════════════════════╝
```

The split between the two layers is the only idea you really need. Every
later section is an elaboration of which line goes into which layer and why.

---

## Part 2 — The cast of characters

Seventeen top-level message types, plus a small handful of nested content
blocks. You don't need to memorise them. You need to recognise them when
you skim a file.

```
   THE CAST (by role in the conversation)

   data plane (2)            control plane (15)
   ─────────────             ──────────────────

   ┌──────────────┐          ┌──────────────────────────────────┐
   │  user        │          │  system     ← the CLI's event log│
   └──────────────┘          └──────────────────────────────────┘
   ┌──────────────┐          ┌──────────────────────────────────┐
   │  assistant   │          │  progress   ← streaming events   │
   └──────────────┘          │              (~44% of all lines) │
                             └──────────────────────────────────┘
                             ┌──────────────────────────────────┐
                             │  attachment ← 38 subtypes, all   │
                             │              "out-of-band" state │
                             └──────────────────────────────────┘
                             ┌──────────────────────────────────┐
                             │  session header types:           │
                             │   summary, agent-name,           │
                             │   custom-title, ai-title,        │
                             │   permission-mode, mode,         │
                             │   agent-setting, bridge-session, │
                             │   worktree-state, last-prompt,   │
                             │   pr-link, queue-operation       │
                             └──────────────────────────────────┘
                             ┌──────────────────────────────────┐
                             │  housekeeping:                   │
                             │   file-history-snapshot          │
                             └──────────────────────────────────┘
```

A way to read this: a session is *mostly* control plane. In a typical
3,000-line file you might see ~3,000 control-plane lines and ~1,500
data-plane lines. If you're building a UI, you render the data plane and
use the control plane as decorations and metadata.

### 2.1 The data-plane pair

`user` and `assistant` are the only two types the LLM ever sees. They form
a conversation:

```
   ┌──────────────────┐                       ┌──────────────────┐
   │  user            │ ─── prompt ────────►  │  assistant       │
   │                  │                       │                  │
   │  "What changed   │                       │  think, plan,    │
   │   in the         │ ◄── reply ─────────── │  tool_use, then  │
   │   Dockerfiles?"  │                       │  text            │
   └──────────────────┘                       └──────────────────┘
                                                       │
                                                       │  if tool_use:
                                                       ▼
                                              ┌──────────────────┐
                                              │  user (again)    │
                                              │  with tool_result│
                                              └──────────────────┘
```

The same `tool_use.id` ties the assistant's request to the user's reply.
That ID is the most important string in the file. If you can join on it,
you can reconstruct every tool call and its outcome in order.

### 2.2 The control-plane chorus

The other 15 types don't talk *to* the model. They are notes the CLI
writes for itself, for the UI, and for replay tools. They come in three
flavours:

- **Lifecycle** (one-shot records near the top of the file): `mode`,
  `permission-mode`, `agent-setting`, `agent-name`, `custom-title`,
  `ai-title`, `bridge-session`, `worktree-state`, `last-prompt`,
  `pr-link`, `queue-operation`, `summary`. Read these to learn *what
  kind* of session this is.
- **Per-turn telemetry** (one or two per turn): `system[turn_duration]`,
  `system[stop_hook_summary]`. Use these to chart latency and hook
  behaviour.
- **Streaming** (zero or many between turns): `progress.*`,
  `attachment.*`, `system[local_command]`, `system[api_error]`.
  The CLI's running monologue.

```
   "What's in this file?"
   ──────────────────────
   skim for:  user, assistant
   then for:  summary, mode, agent-*, permission-mode, worktree-state
   then for:  system[turn_duration] (telemetry), system[stop_hook_summary] (hooks)
   ignore:    progress.* unless debugging latency
   merge:     attachment.* into the next user line if replaying
```

---

## Part 3 — A conversation, end to end

Before we look at the file, look at the system that writes it.

### 3.1 The four actors in the room

```
                          ┌─────────────────────────┐
                          │       Anthropic API     │
                          │   (the model itself)    │
                          └────────────▲────────────┘
                                       │   HTTPS, JSON
                                       │   "what's next?"
                                       │
                          ┌────────────┴────────────┐
                          │      Claude Code CLI    │
                          │   (writes the JSONL,    │
                          │    runs the tools,      │
                          │    manages the loop)    │
                          └──▲───────────────────▲──┘
                             │ stdin/stdout       │
                             │ TUI / piped text   │
                             │                    │
              ┌──────────────┴───┐         ┌──────┴────────────┐
              │   You, the user  │         │  The local disk  │
              │  (prompt, mode   │         │  ~/.claude/.../  │
              │   toggles, slash │         │   *.jsonl + sub- │
              │   commands)      │         │   agent files    │
              └──────────────────┘         └──────────────────┘
```

There are exactly four actors and three conversations: you↔CLI, CLI↔API,
CLI↔disk. The JSONL is the CLI talking to itself, on disk, so that
*future* you (or a tool) can read it back.

### 3.2 A full turn, in sequence

One turn = one round trip with the API. The CLI sends your prompt plus all
prior context, the API returns one or more content blocks, and the CLI
turns the result into lines on disk.

```
  You         CLI                  API                 Disk
  ───         ───                  ───                 ────
   │            │                    │                    │
   │ "What      │                    │                    │
   │  changed   │                    │                    │
   │  in the    │                    │                    │
   │  Docker    │                    │                    │
   │  files?"   │                    │                    │
   ├───────────►│                    │                    │
   │            │ open new turn,     │                    │
   │            │ append user line   │ ──────────────────►│
   │            │                    │                    │
   │            │ POST /v1/messages  │                    │
   │            ├───────────────────►│                    │
   │            │                    │                    │
   │            │ ◄──────────────────┤                    │
   │            │   content:         │                    │
   │            │     - thinking     │                    │
   │            │     - tool_use     │                    │
   │            │                    │                    │
   │            │ append assistant   │                    │
   │            │ line (with         │                    │
   │            │ tool_use.id)       │ ──────────────────►│
   │            │                    │                    │
   │            │ run the tool       │                    │
   │            │ (e.g. "git log")   │                    │
   │            │                    │                    │
   │            │   progress.bash_   │                    │
   │            │   progress lines   │ ──────────────────►│
   │            │   appear here      │                    │
   │            │                    │                    │
   │            │ append user line   │                    │
   │            │ with tool_result   │ ──────────────────►│
   │            │ (same id!)         │                    │
   │            │                    │                    │
   │            │ POST /v1/messages  │                    │
   │            ├───────────────────►│                    │
   │            │                    │                    │
   │            │ ◄──────────────────┤                    │
   │            │   content:         │                    │
   │            │     - text         │                    │
   │            │                    │                    │
   │            │ append assistant   │                    │
   │            │ final line         │ ──────────────────►│
   │            │                    │                    │
   │            │ system[turn_       │                    │
   │            │   duration]        │ ──────────────────►│
   │            │ system[stop_hook_  │                    │
   │            │   summary]         │ ──────────────────►│
   │            │                    │                    │
   │ "Recent    │                    │                    │
   │  changes:  │                    │                    │
   │  - …"      │                    │                    │
   │◄───────────┤                    │                    │
   │            │                    │                    │
```

The disk is always last. It records what the CLI is *about to send* and
what the CLI *just got back*. Reading the file is reading the conversation
backwards in causal time, but forwards in clock time — the clock is
authoritative, causality is what you reconstruct from `parentUuid`.

### 3.3 The parent graph

Every line has a `parentUuid` (or `null` for the head of a chain). It points
to the line the API call was a reply to. This is the *causal* graph, and
it's a forest — every session can have many parallel chains, one per
subagent, one per background task, one per resumable fork.

```
              (null)                              (null)
                │                                    │
                ▼                                    ▼
              ┌────┐                              ┌────┐
              │ u1 │ user prompt                  │ t1 │ turn meta
              └─┬──┘                              └────┘
                ▼
              ┌────┐
              │ a1 │ assistant: think + tool_use
              └─┬──┘
                ▼
              ┌────┐
              │ u2 │ user: tool_result
              └─┬──┘
                ├────────────────────┐
                ▼                    ▼
              ┌────┐             ┌────┐
              │ a2 │ assistant   │ s1 │ system: turn_duration
              │    │ final text  └─┬──┘
              └────┘               ▼
                                 ┌────┐
                                 │ s2 │ system: stop_hook_summary
                                 └────┘

  two valid ways to read the file:
    chronological (by timestamp) — what the CLI did in order
    causal      (by parentUuid)  — what the model was thinking in order
```

The chronological order is the disk order. The causal order is what the
model was actually responding to. A replay tool uses the causal order
to reconstruct the conversation; a UI uses chronological order to show
timeline. Both views are correct; neither is a lie.

---

## Part 4 — The conversation loop, mechanically

Strip the system and progress lines away. The conversation is just
two shapes repeating.

### 4.1 The two shapes

```
   ┌─ assistant content block ─┐         ┌─ user content block ─────┐
   │                           │         │                          │
   │  {type: "text",           │         │  {type: "tool_result",   │
   │   text: "…"}              │         │   tool_use_id: "toolu_…",│
   │                           │         │   is_error: false,       │
   │  {type: "thinking",       │         │   content: "…"}          │
   │   thinking: "…",          │         │                          │
   │   signature: "…"}         │         └──────────────────────────┘
   │                           │
   │  {type: "tool_use",       │         ↕  joined by tool_use_id
   │   id: "toolu_…",          │ ◄──────►
   │   name: "Bash",           │
   │   caller: {type:direct},  │
   │   input: {…}}             │
   │                           │
   │  {type: "tool_reference", │
   │   tool_name: "CronCreate"}│
   │  …                        │
   └───────────────────────────┘
```

`text` and `thinking` are the model *talking*. `tool_use` is the model
*asking* for something. `tool_result` (always in a `user` line) is the
CLI *answering* the model.

### 4.2 The turn timeline, with control plane

For a single turn that involves one tool call, here is what a real file
looks like. Each row is one line on disk. The brackets mark which plane
each line belongs to.

```
   plane   line#   type           payload
   ─────   ─────   ────           ───────
     D       1     user           prompt
     C       2     progress.*     (zero or more, while model thinks)
     D       3     assistant      thinking, tool_use
     C       4     attachment     hook_success (if a PreToolUse hook ran)
     C       5     progress.*     (zero or more, while tool runs)
     D       6     user           tool_result (same id as line 3)
     C       7     system         turn_duration
     C       8     system         stop_hook_summary
     D       9     assistant      text (final reply)

   D = data plane     C = control plane
```

If you build a viewer, the simplest correct thing is to render lines
1, 3, 6, 9 inline (with line 6 as a fold under line 3) and use 7 and 8
as the "took 4.3s · 0 hooks" footer. Everything else can be hidden by
default.

### 4.3 Hooks: a pipeline inside a turn

A `PreToolUse` hook is a small script you can configure (in
`~/.claude/settings.json` or `.claude/settings.json`) that runs *before*
the CLI executes a tool. It can rewrite the tool input, deny the call,
or just observe. A `PostToolUse` hook runs after. Both write their
results as `attachment.hook_success` (or `hook_blocking_error`,
`hook_non_blocking_error`, etc.) lines on disk.

```
            ┌──────────┐    ┌──────────┐    ┌───────────┐    ┌──────────┐
   event:   │PreToolUse│ →  │  Tool    │ →  │PostToolUse│ →  │stop_hook │
            │  hook    │    │  runs    │    │  hook     │    │_summary  │
            └────┬─────┘    └────┬─────┘    └────┬──────┘    └────┬─────┘
                 │               │               │                │
   decision:     │               │               │                │
                 ▼               ▼               ▼                ▼
              allow?         (work)         continue?         prevented?
              deny?                         stop?
              rewrite?                      inject context?

   on disk:   attachment.   (real work,    attachment.      system[stop_
              hook_success  often with     hook_success /   hook_summary]
              /block/...    progress.*     ... /stopped…
              (line N)      (lines N+…)    (line M)
```

Here is a real `hook_success` from a working session — a `PreToolUse:Bash`
hook that decided to rewrite a `git log` command to `rtk git log`:

```json
{
  "type": "attachment",
  "uuid": "0bef47bd-d015-4499-9df3-d1f4fd2d749c",
  "parentUuid": "d2cc1743-8f8c-483c-a559-f67d9a6e4c64",
  "attachment": {
    "type": "hook_success",
    "hookName": "PreToolUse:Bash",
    "toolUseID": "toolu_01SXzNo6NzRAh2RUiLrDJWna",
    "hookEvent": "PreToolUse",
    "content": "",
    "stdout": "{\"hookSpecificOutput\": {\"hookEventName\": \"PreToolUse\", \"permissionDecision\": \"allow\", \"permissionDecisionReason\": \"RTK auto-rewrite\", \"updatedInput\": {\"command\": \"rtk git log --oneline main..feature/...\"}}}",
    "stderr": "",
    "exitCode": 0,
    "command": "/Users/mehm/.claude/hooks/rtk-rewrite.sh",
    "durationMs": 185
  }
}
```

The `toolUseID` ties the hook to the tool_use the model emitted. The
`updatedInput` field tells the CLI "use this command instead" — the
model never knew the rewrite happened; from its point of view, it just
got back a result for the input it asked for.

The `stop_hook_summary` line at the end of every turn is the meta-hook
view: "did any hook *stop* the turn? did any error?" Even a clean turn
emits one.

---

## Part 5 — Control signals: the wiring behind the wall

These are the lines that change the *rules* of the conversation, not its
content. The user toggles a switch, the CLI writes a one-line record, and
from then on the conversation runs differently.

### 5.1 Mode flips and toggles

```
   ┌──────────────────┐         ┌──────────────────┐
   │ permission-mode  │         │      mode        │  (drift:
   │  default         │         │   normal         │   not in
   │  acceptEdits     │         │                  │   schema
   │  bypassPerms     │         └──────────────────┘   yet)
   │  dontAsk         │
   │  plan            │         ┌──────────────────┐
   │  auto            │         │  agent-setting   │
   └──────────────────┘         │   "claude"       │
                                │   "code-review"  │
   one-line records.            │   …              │
   no payload except the        └──────────────────┘
   new value. The CLI
   consumes the next
   user line under
   the new rule.
```

`mode` and `permission-mode` are two different axes that often look
similar: `permission-mode` is *the CLI's* idea of "do I need to ask?",
`mode` is a *meta* signal about the overall session posture. They are
written independently and changed independently. (Note: the `mode`
top-level message is observed in the corpus but not yet in the schema —
a real piece of drift. See Part 6.)

### 5.2 Plan mode and the plan file

When the user types `/plan` (or the model calls `EnterPlanMode`), the
session enters plan mode. The model can read files and reason but its
tool list is restricted to read-only tools. When the model is done, it
emits an `ExitPlanMode` tool call with the plan in markdown. The CLI
writes it to `<session>/plan.md` and emits an
`attachment.plan_mode_exit` record pointing at the path.

```
   before plan:                          in plan mode:
   ─────────────                          ─────────────

   any tools allowed                      read-only tools only:
   ┌──────────────┐                        ┌──────────────┐
   │ Read         │                        │ Read         │
   │ Write        │                        │ Glob         │
   │ Edit         │                        │ Grep         │
   │ Bash         │                        │ Bash (read)  │
   │ …            │                        │ AskUserQ     │
   └──────────────┘                        │ EnterPlan…   │
                                           │ ExitPlanMode │
   model runs anything                     └──────────────┘
   it wants.                               model can only
                                           *read* and *plan*.


   on disk at transition:
     attachment.plan_mode        ← entered (binary-canonical marker)
     attachment.plan_mode_exit   ← exited, points at plan.md
```

Plan mode is the cleanest example of a control-plane signal that *changes
the rules of the data plane*: the model still talks, but the same `user`
line that would have been "ok run the rewrite" is silently re-typed by
the CLI into "the model can only see files, not touch them".

### 5.3 Subagents and the second JSONL

When the model decides to delegate, it emits an `Agent` tool call. The
CLI launches a *new* session in a child process, and that child writes
its *own* JSONL in `<parent>/subagents/agent-<id>.jsonl`. The parent's
JSONL just records the tool_use (data plane) and the eventual
tool_result (data plane). The actual subagent conversation lives
somewhere else.

```
   ~/.claude/projects/-Users-dev-proj/
   │
   ├── main-session.jsonl               <- parent's view
   │     u_main → a_main (think,tool_use:Agent)
   │     u_main → a_main (tool_result: agentId=abe60a84)
   │     u_main → a_main (text: "I asked the reader to check.")
   │
   └── main-session/
        ├── subagents/
        │    └── agent-abe60a84.jsonl   <- subagent's own conversation
        │         u_sub → a_sub → u_sub → a_sub → …
        │         (isSidechain: true, agentId: "abe60a84")
        │
        └── tool-results/
             └── <large-output>.txt      <- externalised result, if huge
```

Two important fields on subagent lines:

- `agentId` is set on every line in the subagent file. The parent's
  lines do not have `agentId` (they aren't *in* an agent).
- `isSidechain: true` on every subagent line. A subagent's history
  is structurally a side branch from the parent's main chain. The
  model never sees it on the main turn — only the eventual
  `tool_result` summary the parent gets back.

```
   causal graph across the two files:

                  (parent main chain)         (subagent chain)
                       ┌────┐                       ┌────┐
                       │u_m │                       │u_s │
                       └─┬──┘                       └─┬──┘
                         ▼                            ▼
                       ┌────┐   Agent tool_use     ┌────┐
                       │a_m │ ──────────────────►  │u_s │ (the
                       └─┬──┘   toolResult         └─┬──┘  delegated
                         ▼                           ▼   prompt)
                       ┌────┐   agentId            ┌────┐
                       │u_m │ ──────────────────►  │a_s │ (first
                       │    │   tool_result        └────┘  reply)
                       └─┬──┘                          …
                         ▼
                       ┌────┐
                       │a_m │ "I asked the reader to check…"
                       └────┘
```

### 5.4 Compaction — keeping the model from forgetting

A long session can blow past the context window. The CLI offers a
`/compact` slash command (and triggers automatic microcompacts) that
asks the model to summarise everything up to a point and continues from
the summary. On disk:

- A `system[compact_boundary]` line is written at the seam.
- A `summary` line records the summary text and the `leafUuid` of the
  last message included.
- The original `user`/`assistant` lines stay on disk. They are no
  longer in the model context, but the file is honest about what
  happened.

```
   before /compact:                  after /compact:
   ────────────────                  ──────────────

   u1 → a1 → u2 → a2 → u3 → a3       (preserved on disk, not in context)
                  … (long) …

   u99 → a99 (last included)         u99 → a99  (still on disk)
                                     summary     (leafUuid = u99.uuid)
                                     u100 (the new prompt)

   model now sees:                   model now sees:
     [u100 prompt,                    [summary content,
      a100 reply,                     u100 prompt,
      u101, …]                        a100 reply, …]


   on disk:
     ───────────────────             ──────────────────────
     u1, a1, u2, a2, … u99, a99,     u1, a1, u2, a2, … u99, a99,
     system[turn_duration],          system[turn_duration],
     system[stop_hook_summary],      system[stop_hook_summary],
     …                                summary,
                                     system[compact_boundary],
                                     u100, a100, …
```

If you build a viewer: the lines that the *model* sees are the ones
after the latest `summary` (or `system[compact_boundary]`). The lines
before it are history you can show on a "earlier in this session"
accordion.

---

## Part 6 — How to read a session (practically)

You are about to open a file. Here's how.

### 6.1 First pass: the shape of the file

Open the file. Run your eyes down it for 30 seconds.

```
   ~5 lines in:    you should see summary/mode/last-prompt/permission-mode
   ~10 lines in:   first system turn_duration (means the first turn finished)
   ~hundreds:      progress lines start to appear
   ~thousands:     this was a long session
```

If the first 20 lines are all `user` and `assistant`, the session is
short and the user is in a hurry. If the first 5 lines include
`worktree-state`, `bridge-session`, and `permission-mode: auto`, you're
in a non-default mode — read the lifecycle metadata carefully.

### 6.2 The four questions

As you read, you should be able to answer:

```
   ┌─────────────────────────────────────────────────────────────────┐
   │  1. WHAT MODE?     look at the most recent permission-mode      │
   │                    and mode lines.                              │
   │                                                                 │
   │  2. WHAT AGENT?    look at agent-setting and the attribution*   │
   │                    fields on assistant lines.                   │
   │                                                                 │
   │  3. WHAT TOOLS?    walk assistant lines and tally tool_use.name │
   │                    frequencies. The top 3 are what Claude       │
   │                    actually spent its time on.                  │
   │                                                                 │
   │  4. WHAT WENT      look at system[api_error] for failures,      │
   │     WRONG?         system[stop_hook_summary].preventedContinuation,│
   │                    and any hook_blocking_error attachments.     │
   └─────────────────────────────────────────────────────────────────┘
```

### 6.3 The "spot the bug" drill

Pick a tool_use. Find the matching tool_result. Then walk the control
plane lines between them.

```
   assistant.tool_use.id = "toolu_016KVWpp"
   ─────────────────────────────────────────
   what was it asking for?    read input.command, input.description
   did the model know         look at thinking blocks before it
   what it was doing?
   did a hook rewrite it?     grep for attachment with
                              attachment.toolUseID = "toolu_016KVWpp"
   did the tool succeed?      read tool_result.is_error
                              and tool_result.content
   how long did it take?      walk from this assistant line
                              forward until system[turn_duration]
                              and read its durationMs
   what did the model do      read the next assistant.content
   with the result?           (think → text, or think → tool_use)
```

If you can do that drill in under a minute on a fresh file, you
understand the format.

### 6.4 Drift: how the file changes between CLI versions

The schema is "additionalProperties: true" everywhere. That means new
fields are added without breaking the validator, but it also means a
codegen consumer will silently drop fields it has never seen. The way
to stay current is to walk the gap between your code and the corpus.

```
   CLI 2.1.59 (covers 2.1.2+)     progress messages arrive.
                                  12 new tools.
                                  plan-mode toggles.
                                  ────────────────────
   CLI 2.1.63                     Agent tool renamed from Task.
                                  microcompact_boundary added.
                                  ────────────────────
   CLI 2.1.72 (covers 2.1.64+)    agent-name / custom-title / last-prompt.
                                  CronCreate/Delete/List.
                                  ExitWorktree. compactMetadata.
                                  ────────────────────
   CLI 2.1.144 (covers 2.1.97+)   attachment system (38 subtypes).
                                  permission-mode / mode / agent-setting /
                                  bridge-session / worktree-state.
                                  advisor (server_tool_use).
                                  9 new tools (Monitor, PowerShell, …).
                                  auto permission mode.
                                  ────────────────────
   unknown (you are here)         drift_scan.py will tell you what's new.
```

The schema version in this repo is the *first* CLI version that
introduces a change the previous schema couldn't validate. The CLI
versions between a schema bump stay on the previous schema — until they
don't. Run `drift_scan.py` against your own corpus to see what your
users' CLIs are writing that the schema doesn't know about.

### 6.5 A short checklist for the next schema bump

If you are the person doing the bump, in this order:

```
   ☐ 1.  find the boundary     gate_check.py against ~/.claude/projects/
   ☐ 2.  capture tools         capture_tools.py  (auto-sanitises)
   ☐ 3.  scan breaks           scan_breaks.py  (what types/fields fail)
   ☐ 4.  build schema          script that loads previous + applies diffs
   ☐ 5.  wire validate.py      new branch in detect_version + get_schema_for_version
   ☐ 6.  iterate to 100%       validate.py against corpus, fix, repeat
   ☐ 7.  audit tool inputs     compare captured/tool_X.json vs $defs/ToolInput
   ☐ 8.  mine the binary       mine_binary.py + mine_tools.py for canonical
   ☐ 9.  drift scan            drift_scan.py — every undeclared key becomes a field
   ☐ 10. codegen smoke         make python typescript — symbol count grows
   ☐ 11. docs + PR             README, claude-code/README.md, this STORY
```

The detail for each step is in `claude-code/ADDING_A_VERSION.md`. The
short version: do not hand-edit a 70 KB JSON Schema. Write a Python
script that loads the previous version and applies additive mutations.

---

## Appendix A — One-line summary of every type

```
   data plane
   ──────────
   user              input to the LLM (prompts, tool_results, images)
   assistant         output from the LLM (text, thinking, tool_use)

   control plane — lifecycle
   ────────────────────────
   mode              session posture (normal/…)             [drift: not in schema]
   permission-mode   CLI's per-tool ask policy
   agent-setting     which agent is active
   agent-name        display name for the session/agent
   custom-title      user-set session title
   ai-title          AI-generated session title
   bridge-session    linked to a remote-control bridge
   worktree-state    --worktree / EnterWorktree metadata
   last-prompt       last user prompt (for /resume)
   pr-link           a PR was opened
   queue-operation   message added/removed from queue
   summary           /compact result; replaces the head in context
   file-history-snapshot
                     per-Edit file backup (drives /restore)

   control plane — per turn
   ───────────────────────
   system[turn_duration]
                     latency + message count for the turn
   system[stop_hook_summary]
                     did any hook stop the turn?

   control plane — streaming
   ────────────────────────
   progress.*        bash / mcp / hook / agent / waiting / search
                     ~44% of all lines
   attachment.*      38 subtypes — out-of-band context
                     (files, hooks, plans, skills, todos, queue, …)
   system[local_command]
                     echo of a `! <bash>` passthrough
   system[api_error] structured API failure + retry state
   system[compact_boundary]
                     seam after /compact
   system[microcompact_boundary]
                     auto microcompact seam
   system[away_summary]
                     user returned; summarise what happened
   system[scheduled_task_fire]
                     a cron task just fired
   system[informational]
                     generic info notice
   system[bridge_status]
                     remote-control bridge state
```

## Appendix B — A minimal parser, in 30 lines

If you want to read a session file with a minimum of dependencies, this
is the whole shape:

```
   open file
   for each line:
     data = json.loads(line)
     t = data["type"]
     if t in ("user", "assistant"):
       # data plane: render this turn
       pass
     elif t == "progress":
       # skip unless debugging
       continue
     elif t == "attachment":
       # buffer against data["parentUuid"]; replay before that user line
       pass
     elif t == "system":
       if data["subtype"] in ("turn_duration", "stop_hook_summary"):
         # footer for the previous turn
         pass
       else:
         # local_command / api_error / informational — render as system note
         pass
     else:
       # lifecycle metadata — collect into a session header
       pass
```

That's it. The schema is more elaborate, the validators are stricter,
the codegen produces typed models for 4 languages. But for *reading*
a session, the above is the whole algorithm.
