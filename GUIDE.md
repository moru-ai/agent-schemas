# Claude Code Session Messages — Data Plane & Control Plane

A reading guide for the Claude Code CLI session JSONL format. This is for engineers
building on top of Claude Code sessions — UIs, analytics, automation, replay tools,
session-exports, agent evaluators — who need a model of what's in the file before
diving into the JSON Schema.

The split that runs through every line of a session is **data plane vs control plane**.
Hold it in your head as you read.

| | Data plane | Control plane |
|---|---|---|
| **What flows** | The actual conversation: prompts, responses, tool calls/results | Metadata, signals, orchestration: hooks, progress, mode toggles, snapshots |
| **Sent to the LLM?** | Yes — every user/assistant message becomes an API turn | No — written for observers, replay tools, and the CLI itself |
| **Frequency in a typical session** | 2 lines per turn (user + assistant) | 5–20× the data-plane lines; `progress` alone is ~44% of all lines |
| **What breaks if you miss it** | You lose the conversation | You miss hooks firing, mode flips, task state, plan-mode entry/exit, queued commands, file snapshots |

A session is a chronologically-ordered stream where these interleave. To reconstruct
the conversation you filter to data-plane; to reconstruct the *runtime* you need both.

---

## 1. Storage layout

```
~/.claude/projects/<project-path>/<session-uuid>.jsonl       ← main session
~/.claude/projects/<project-path>/<session-uuid>/subagents/  ← subagent sessions
~/.claude/projects/<project-path>/<session-uuid>/tool-results/ ← externalized large tool outputs
~/.claude/history.jsonl                                       ← cross-session prompt history
```

`<project-path>` is the absolute path with `/` replaced by `-`
(`/Users/alice/myapp` → `-Users-alice-myapp`).

Each `.jsonl` file is one valid JSON object per line. Order is chronological by
`timestamp`. Lines are append-only — never updated in place. A `summary` line
replaces the head of the conversation logically; the original lines stay on disk.

---

## 2. The data plane

The conversation. Two message types carry it.

### 2.1 `user` — input to the LLM

Fields you care about:

- `message.content` — the payload. **String** when `isCompactSummary: true`, otherwise an **array of content blocks** (`TextBlock`, `ImageBlock`, `DocumentBlock`, `ToolResultBlock`, plus a string form for plain text).
- `message.role` — always `"user"`.
- `toolUseResult` — populated when this user turn is a tool result; carries the
  CLI's parsed view of what the tool returned (truncated text, file path, exit
  code, etc.). The *actual* tool output is in the `ToolResultBlock.content`;
  `toolUseResult` is the sidecar metadata.
- `sourceToolAssistantUUID` — the `assistant` line's `uuid` whose `ToolUseBlock` is
  being answered. The conversation's causal chain runs through this.
- `permissionMode` — the permission mode that was active for this turn.
  One of `default | acceptEdits | bypassPermissions | dontAsk | plan | auto`.
  Auto-mode is the "hands-off" tier added in 2.1.97+.
- `isCompactSummary` — true when this user turn is a synthetic compaction of
  prior context; the model will see a `string` content instead of a block array.
- `isVisibleInTranscriptOnly` — true if the message is shown to the user in the
  transcript but not sent to the LLM (e.g. a local-command echo).
- `origin` — `{kind: "task-notification" | "channel", ...}` for messages synthesised
  by Claude Code itself (background-task completion notifications, channel
  bridge messages) rather than typed by a human.
- `mcpMeta`, `sourceToolUseID`, `sidechainParentUuid` — used to thread
  subagent/MCP/bridge messages back into the right parent.

Other fields: `uuid`, `parentUuid`, `sessionId`, `timestamp`, `version`, `cwd`,
`gitBranch`, `isSidechain`, `userType`, `slug`, `teamName`, `imagePasteIds`,
`planContent`, `promptId`, `sessionKind`, `agentId`, `entrypoint`.

### 2.2 `assistant` — output from the LLM

Fields you care about:

- `message.content[]` — array of content blocks. The interesting ones:
  - `TextBlock` — visible text. `{type, text, citations?}`.
  - `ThinkingBlock` — extended thinking. `{type, thinking, signature}`. Streamed
    as it's generated; often truncated in older sessions.
  - `ToolUseBlock` — a tool call. `{type, id, name, input, caller?}`.
    `caller` identifies *how* it was invoked: `{type: "direct"}` for normal
    calls; programmatic-tool-calling variants are reserved for future use.
  - `ServerToolUseBlock` — server-side tool calls (advisor). The model asks
    the API to consult a separate "advisor" model; the response comes back as
    an `AdvisorToolResultBlock` paired to the same `id`. The local CLI never
    sees the advisor's input/output — only the block metadata.
  - `ImageBlock`, `DocumentBlock` — file/image references with optional base64
    source. PDFs use `DocumentBlock` with `source.type: "base64"` and a
    `pages` range.
  - `ToolReferenceBlock` — returned by `ToolSearch`; a compact pointer that
    tells the model "a deferred tool exists, here is its name and description".
- `message.model` — the model that produced this turn.
- `message.usage` — token accounting. `UsageInfo` includes `input_tokens`,
  `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`,
  plus v2.1.x additions: `inference_geo`, `iterations[]` (typed entries for
  `message` and `advisor_message`), `speed`.
- `message.stop_reason` — `end_turn` (normal end), `tool_use` (will continue
  after tool result), `max_tokens`, `refusal`, `stop_sequence`, or
  `{"reason": "..."}` structured object in some error paths.
- `isApiErrorMessage` + `error` + `errorDetails` — when set, this is a
  synthetic assistant turn recording an API failure (rate limit, overload,
  context-too-long, etc.). The `error` field is `string | object` depending
  on the failure type.
- `advisorModel` — set when the assistant turn is the *advisor's* response
  inside a `server_tool_use` pair.
- `attribution{Agent,Plugin,Skill}` — set when the turn was generated by a
  subagent, plugin, or skill respectively. Drives "what produced this" in
  the UI.
- `requestId`, `slug`, `agentId`, `teamName`, `origin`, `sessionKind`,
  `sidechainParentUuid`, `entrypoint`, `apiErrorStatus` — same idea as on
  `user`: cross-references and provenance.

The conversation loop is the assistant's `ToolUseBlock` → user's
`ToolResultBlock` round trip. The same `id` ties them together. See §6 for a
worked example.

### 2.3 Tool inventory (data-plane)

The tool definitions themselves never live in the JSONL — they're passed in
the API `tools` parameter at request time. To inspect the canonical
shapes, see [`claude-code/captured/tools_2.1.144.json`](./claude-code/captured/tools_2.1.144.json).

The current 30+ built-in tools, grouped by capability:

| Group | Tools |
|---|---|
| Filesystem | `Read`, `Write`, `Edit`, `Glob`, `Grep`, `NotebookEdit` |
| Shell | `Bash`, `KillShell`, `PowerShell` (Windows / `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`) |
| Web | `WebFetch`, `WebSearch` |
| Plans & worktrees | `EnterPlanMode`, `ExitPlanMode`, `EnterWorktree`, `ExitWorktree` |
| Subagents & teams | `Agent` (formerly `Task`), `SendMessage`, `TaskCreate`, `TaskUpdate`, `TaskList`, `TaskGet`, `TaskOutput`, `TaskStop`, `TeamCreate`, `TeamDelete` |
| Deferred | `ToolSearch` (resolves a `ToolReferenceBlock` into a real tool def) |
| User interaction | `AskUserQuestion`, `Skill`, `TodoWrite` |
| MCP | `ListMcpResourcesTool`, `ReadMcpResourceTool`, `WaitForMcpServers` |
| Background | `Monitor`, `PushNotification`, `ScheduleWakeup`, `ShareOnboardingGuide` |
| Cron | `CronCreate`, `CronDelete`, `CronList` |
| Remote / bridge | `RemoteTrigger`, `SendUserFile` |

The last three (`PowerShell`, `RemoteTrigger`, `SendUserFile`) are
**conditionally enabled** — they never appear in a default macOS capture.
[`claude-code/mine_tools.py`](./claude-code/mine_tools.py) extracts them from
the bundled CLI binary.

MCP tools use the name pattern `mcp__<server>__<tool>`. The CLI occasionally
hallucinates the bare `mcp__<server>` form, so the schema's `MCPToolName`
pattern makes the `__<tool>` segment optional.

---

## 3. The control plane

Everything that isn't a `user` or `assistant` turn. These are written by the
CLI for its own bookkeeping, for the UI, and for replay tools. They do not
flow to the LLM (with the partial exception of `summary` / `isCompactSummary`
which the model *does* see, and `attachment` records that get re-injected
into the prompt as synthetic context).

### 3.1 Lifecycle metadata (top-level)

Each is `{type, sessionId, ...}` — a one-shot record tied to the session.
They appear as a single line at the relevant moment; reading order across
them is the event order.

| Type | When | Fields | Schema $def |
|---|---|---|---|
| `mode` | CLI 2.1.97+ — **observed in corpus, not yet in schema** (drift) | `mode: "normal" \| ...` | (missing) |
| `permission-mode` | User toggles a permission mode | `permissionMode: "default" \| "acceptEdits" \| "bypassPermissions" \| "dontAsk" \| "plan" \| "auto"` | `PermissionModeMessage` |
| `agent-setting` | Active agent changes (e.g. switching to a custom agent) | `agentSetting: "claude" \| <custom-agent-name>` | `AgentSettingMessage` |
| `agent-name` | 2.1.64+ — display name set on the session/agent | `agentName` | `AgentNameMessage` |
| `custom-title` | 2.1.64+ — user-set session title | `customTitle` | `CustomTitleMessage` |
| `ai-title` | 2.1.97+ — AI-generated session title | `aiTitle` | `AITitleMessage` |
| `bridge-session` | 2.1.97+ — link to a remote-control/bridge session | `bridgeSessionId` | `BridgeSessionMessage` |
| `worktree-state` | 2.1.97+ — `--worktree`/EnterWorktree session metadata | `worktreeSession` | `WorktreeStateMessage` |
| `last-prompt` | 2.1.64+ — last user prompt, for `/resume` and similar | `lastPrompt`, `leafUuid` | `LastPromptMessage` |
| `pr-link` | 2.1.x — emitted when Claude creates a PR | `prNumber`, `prUrl`, `prRepository`, `timestamp` | `PRLinkMessage` |
| `queue-operation` | Message queue add/remove | `operation: "enqueue" \| "dequeue"`, `content`, `timestamp` | `QueueOperation` |
| `summary` | Conversation compacted | `summary` (text), `leafUuid` (last message included) | `SummaryMessage` |
| `file-history-snapshot` | 2.0.x+ — backup tracking for `/restore` | `messageId`, `snapshot` (file backups), `isSnapshotUpdate` | `FileHistorySnapshot` |

If you're writing a session viewer, the lifecycle metadata is your "session
header". Walk the file once, collect these lines into a header object, and
display them above the conversation.

### 3.2 `system` messages

The CLI's event log. `subtype` is the discriminator. All subtypes share the
`SystemMessage` schema and the same `parentUuid` / `sessionId` / `timestamp`
framing. The `level` field (`info` | `warning` | `error`) applies to all.

| Subtype | Producer | Purpose | Carries |
|---|---|---|---|
| `stop_hook_summary` | end of every turn | "Did any hook stop the turn?" | `hookCount`, `hookInfos[]`, `hookErrors[]`, `preventedContinuation` |
| `turn_duration` | end of every turn | latency/cost telemetry | `durationMs`, `messageCount` |
| `local_command` | user runs `! <bash>` (passthrough) | echo of the raw command | `content` (string), `level` |
| `api_error` | API failure | structured error + retry state | `error` (string\|object), `retryInMs`, `retryAttempt`, `maxRetries`, `cause` |
| `compact_boundary` | 2.1.72+ | mark the seam after a `/compact` | `content`, `compactMetadata: {trigger, preTokens}`, `logicalParentUuid` |
| `microcompact_boundary` | 2.1.63+ | microcompact (auto-triggered, partial) seam | `content`, `compactMetadata: {trigger, preTokens}` |
| `away_summary` | 2.1.97+ | user came back; summarise what happened | `content` |
| `scheduled_task_fire` | 2.1.97+ | a cron task just fired | `content`, `sessionKind` |
| `informational` | 2.1.97+ | generic info-level notice | `content` |
| `bridge_status` | 2.1.x | remote-control bridge state | `content`, `url` |

`turn_duration` and `stop_hook_summary` appear once per turn — together
they bracket every assistant message. They're how a UI shows "this turn
took 3.2s, with 2 hooks ran and 0 errors".

`api_error` and `local_command` can carry user-visible text in `content` —
display these in the transcript like a system note.

### 3.3 `progress` messages

The streaming-event backbone. Emitted at high frequency (~44% of all lines
in a typical corpus) while a tool is running or a subagent is working.
Discriminated by `data.type`:

| `data.type` | When | Fields |
|---|---|---|
| `bash_progress` | `Bash` is still running | `output`, `elapsedTimeMs`, `totalLines` |
| `mcp_progress` | MCP tool still running | `output`, `elapsedTimeMs` |
| `hook_progress` | hook still running | `output`, `elapsedTimeMs` |
| `agent_progress` | subagent still running | `output`, `elapsedTimeMs`, `agentId` |
| `waiting_for_task` | waiting on a background task | `taskId`, `elapsedTimeMs` |
| `query_update` | `WebSearch` submitted a query | `query`, `elapsedTimeMs` |
| `search_results_received` | `WebSearch` got results | `resultCount`, `query`, `elapsedTimeMs` |

`ProgressMessage` is its own top-level type (`uuid`, `sessionId`, `parentUuid`,
`timestamp` + `data`). To reconstruct "what was happening while we waited",
correlate `progress` lines between the assistant's `ToolUseBlock` and the
user's `ToolResultBlock` (same tool_use_id → progress events fall in that
window).

If you don't care about progress, drop everything where `type == "progress"`
before building your view — it's a 2-5× speedup on big sessions and the
content is fully recoverable from the tool_use/tool_result pair.

### 3.4 `attachment` messages

The biggest single control-plane category. 38 subtypes, 25 observation-derived
+ 13 binary-mined. Written as a `parentUuid` to a `user` line that was about
to be sent to the LLM, so the replay tool can re-inject the same context.

Every `AttachmentMessage` is `{type: "attachment", uuid, parentUuid, sessionId,
timestamp, version, attachment: {...}}`. The `attachment.type` discriminator
selects the schema:

| Subtype | Producer | What it records |
|---|---|---|
| `file`, `directory` | user `@`-mentions or auto-injected | full file or directory listing, with `path`, `content`, `displayPath` |
| `compact_file_reference` | a file was loaded *before* the current session (carried in via `/compact`) | `filename`, `displayPath` |
| `nested_memory` | a `CLAUDE.md` from a subdirectory is being loaded | `path`, `content`, `displayPath` |
| `edited_text_file` | user edited a file externally; re-inject the snippet | `filename`, `snippet` |
| `skill_listing` | turn-start context | `content`, `skillCount`, `isInitial` |
| `invoked_skills` | a skill was used this turn | `skills` (full content) |
| `mcp_instructions_delta` | MCP server's instructions block was added/changed | `addedNames`, `addedBlocks`, `removedNames` |
| `deferred_tools_delta` | a tool moved into/out of the deferred list | `addedNames`, `addedLines`, `removedNames` |
| `task_reminder` | re-injected `TaskCreate`/`TaskUpdate` state | `content`, `itemCount` |
| `todo_reminder` | re-injected `TodoWrite` state | `content`, `itemCount` |
| `output_style` | output style changed this session | `style` |
| `plan_mode` / `plan_mode_reentry` / `plan_mode_exit` | plan mode transitions | varies; `plan_mode_exit` carries `planFilePath`, `planExists` |
| `plan_file_reference` | reference to an externalised plan file | (binary-canonical) |
| `auto_mode` / `auto_mode_exit` | auto-mode reminders and exits | `reminderType` (on entry) |
| `queued_command` | user typed a prompt while Claude was responding | `prompt`, `commandMode` |
| `command_permissions` | a slash command was invoked with a tool allowlist | `allowedTools` |
| `goal_status` | `/goal` sentinel check | `met`, `sentinel`, `condition` |
| `budget_usd` | current USD budget snapshot | `maxBudgetUsd` (and related) |
| `max_turns_reached` | subagent hit its turn cap | (no payload) |
| `date_change` | calendar date rolled over | `newDate` |
| `relevant_memories` | retrieved memory entries (binary-canonical) | (key-only from binary) |
| `structured_output` | structured-output payload from a tool/skill (binary-canonical) | varies |
| `task_status` | background-task lifecycle update (binary-canonical) | varies |
| `agent_mention` | user `@`-mentioned an agent in input (binary-canonical) | varies |
| `hook_success` | hook returned successfully | `hookName`, `toolUseID`, `hookEvent`, `content`, `stdout`, `stderr`, `exitCode`, `command`, `durationMs` |
| `hook_non_blocking_error` | hook failed, turn continued | (same shape as success) |
| `hook_blocking_error` | hook failed, turn halted with feedback | (same shape) |
| `hook_cancelled` | hook was cancelled (timeout / interrupt) | (same shape) |
| `hook_error_during_execution` | hook itself crashed | (same shape) |
| `hook_additional_context` | hook appended extra context | `content` (binary-canonical) |
| `hook_deferred_tool` | `PreToolUse` hook deferred the tool call | (binary-canonical) |
| `hook_permission_decision` | permission-prompt hook decided allow/deny | (binary-canonical) |
| `hook_stopped_continuation` | `PostToolUse` hook signalled stop | (binary-canonical) |
| `hook_system_message` | hook emitted a synthetic system message | (binary-canonical) |

When replaying, walk a `user` line, collect every `attachment` whose
`parentUuid == user.uuid`, and prepend their `content` to the message
before sending. That's the only way the model sees them.

The "binary-canonical" tag means the subtype is constructed in the CLI
binary but not observed in the corpus — the schema includes it because
`A9({type:"X", ...})` is the writer site for X in the bundled TypeScript
source. They may never appear in real sessions on your machine, but if
they do they'll be valid.

### 3.5 The conversation lifecycle, in one timeline

A normal turn looks like this (top to bottom, `→` = same UUID chain):

```
[n]  progress.*                                 (zero or more, while tool runs)
[n+1] attachment.hook_success                   (if a hook ran)
[n+2] user  → tool_result for [n-1].tool_use
[n+3] turn_duration                             (latency/telemetry)
[n+4] stop_hook_summary                         (hook count, errors, preventedContinuation)
[n+5] assistant  → text/thinking                (next model turn)
```

Around that, sprinkled in the file's lifetime:

```
file-history-snapshot                           (when /restore or undo)
agent-name / custom-title / ai-title            (session header)
agent-setting                                   (when user switches agent)
permission-mode / mode                          (when mode flips)
worktree-state / bridge-session                 (when isolation/bridge activates)
queue-operation                                 (when user queues commands)
last-prompt                                     (for /resume)
summary                                         (after /compact)
pr-link                                         (after a PR is opened)
```

---

## 4. Versioning

The schema is versioned by the **first CLI version that breaks the previous
schema**, not by the latest release. Boundaries in this repo:

| Schema | Covers | Boundary finding |
|---|---|---|
| `v2.0.76` | CLI ≤ 2.0.x | original |
| `v2.1.1` | CLI 2.1.0–2.1.1 | adds `toolUseResult` |
| `v2.1.59` | CLI 2.1.2–2.1.62 | `progress` messages land (44% of every line) |
| `v2.1.63` | CLI 2.1.63 | `Agent` tool rename, `microcompact_boundary` |
| `v2.1.72` | CLI 2.1.64–2.1.96 | `agent-name`/`custom-title`/`last-prompt`; `compactMetadata`; `CronCreate`/`CronDelete`/`CronList`; `ExitWorktree`; `planContent` |
| `v2.1.144` | CLI 2.1.97+ | `attachment` (38 subtypes), `permission-mode`/`ai-title`/`agent-setting`/`bridge-session`/`worktree-state`, advisor `server_tool_use`, 9 new tools, `auto` mode |

Auto-detection in [`validate.py`](./claude-code/validate.py) reads the
`version` field on each line and routes to the right schema. If `version` is
absent, fall back to "if any `progress` line exists, it's ≥ 2.1.59".

Most CLI releases don't need a new schema — `additionalProperties: true`
on every message-wrapper $def keeps the validator green when only new
fields land. Bump only when:
1. Validation actually fails,
2. A new top-level `type` literal appears,
3. A new tool name appears in the API request body, or
4. A new attachment subtype appears.

Use [`drift_scan.py`](./claude-code/drift_scan.py) between releases to see
what's accumulated in your corpus but isn't yet in the schema.

---

## 5. Drift — what's not in the schema (yet)

A scan of the corpus at write time surfaces the following observations
**not** currently modelled. They validate fine because of
`additionalProperties: true`, but codegen consumers (Pydantic, TypeScript)
will silently drop them.

| Where | Observed key | Status |
|---|---|---|
| `mode` top-level message | the whole `mode` type | not in any schema; needs a new `ModeMessage` $def |
| `mode.mode` | value `"normal"` (other values may exist) | — |
| `system[turn_duration]` | `messageCount` | added in #8 |
| `assistant.message` | `stop_details`, `diagnostics`, `context_management`, `container` | added in #8 |
| `AttachmentFile`, `AttachmentNestedMemory` | `displayPath` | added in #8 |
| `LastPromptMessage` | `leafUuid` | added in #8 |
| `UserMessage`, `AssistantMessage`, `SystemMessage` | `entrypoint` | added in #8 |
| `AttachmentMessage`, `SystemMessage` | `sessionKind` | added in #8 |

Run `python claude-code/drift_scan.py ~/.claude/projects/` against your own
corpus. Exit code is nonzero on any drift — useful as a CI tripwire before
each schema bump.

---

## 6. Worked example: a Bash tool call, sanitized

A condensed, anonymized slice of a real tool-use cycle. UUIDs are fixed
placeholder values; paths and command output are redacted. **All six lines
below validate against `v2.1.144/session.schema.json`** — confirmed by
running them through `Draft202012Validator`.

```jsonc
// L1 — user prompt
{
  "uuid": "00000000-0000-4000-8000-000000000001",
  "parentUuid": null,
  "sessionId": "00000000-0000-4000-8000-000000000000",
  "timestamp": "2026-05-26T12:00:00.000Z",
  "version": "2.1.144",
  "cwd": "/Users/dev/proj",
  "gitBranch": "main",
  "isSidechain": false,
  "userType": "external",
  "type": "user",
  "message": {
    "role": "user",
    "content": [
      { "type": "text", "text": "What did we change in the Dockerfiles recently?" }
    ]
  }
}

// L2 — assistant tool_use (note: caller + thinking + usage are all required)
{
  "uuid": "00000000-0000-4000-8000-000000000002",
  "parentUuid": "00000000-0000-4000-8000-000000000001",
  "sessionId": "00000000-0000-4000-8000-000000000000",
  "timestamp": "2026-05-26T12:00:01.000Z",
  "version": "2.1.144",
  "cwd": "/Users/dev/proj", "gitBranch": "main",
  "isSidechain": false, "userType": "external",
  "type": "assistant",
  "requestId": "req_abc",
  "message": {
    "model": "claude-opus-4-5-20251101",
    "role": "assistant", "id": "msg_001", "type": "message",
    "stop_reason": "tool_use", "stop_sequence": null,
    "content": [
      { "type": "thinking",
        "thinking": "The user wants recent Dockerfile history.",
        "signature": "sig_xyz" },
      { "type": "tool_use",
        "id": "toolu_016KVWpp",
        "name": "Bash",
        "caller": { "type": "direct" },
        "input": {
          "command": "git log --all --since='2026-05-05' --pretty=format:'%h|%an|%ad|%s' --date=short -- Dockerfile",
          "description": "Git log for Dockerfiles since 3 weeks ago",
          "timeout": 30000 } }
    ],
    "usage": {
      "input_tokens": 1234, "output_tokens": 234,
      "cache_creation_input_tokens": 0, "cache_read_input_tokens": 5678,
      "iterations": [
        { "type": "message", "model": "claude-opus-4-5-20251101" }
      ]
    }
  }
}

// CLI runs the command — may emit progress.bash_progress lines in this window

// L3 — user turn returns the tool result (tool_result block + sidecar toolUseResult)
{
  "uuid": "00000000-0000-4000-8000-000000000003",
  "parentUuid": "00000000-0000-4000-8000-000000000002",
  "sessionId": "00000000-0000-4000-8000-000000000000",
  "timestamp": "2026-05-26T12:00:02.000Z",
  "version": "2.1.144",
  "cwd": "/Users/dev/proj", "gitBranch": "main",
  "isSidechain": false, "userType": "external",
  "type": "user",
  "sourceToolAssistantUUID": "00000000-0000-4000-8000-000000000002",
  "toolUseResult": {
    "stdout": "cf30a0dc2|...|2026-05-26|...",
    "stderr": "",
    "interrupted": false, "isImage": false, "noOutputExpected": false,
    "approvalStatus": "approved"
  },
  "message": {
    "role": "user",
    "content": [
      { "type": "tool_result",
        "tool_use_id": "toolu_016KVWpp",
        "is_error": false,
        "content": "cf30a0dc2|...|2026-05-26|...\n1c3e50f4c|...|2026-05-26|..." }
    ]
  }
}

// L4 — system turn_duration (latency/cost telemetry)
{
  "uuid": "00000000-0000-4000-8000-000000000004",
  "parentUuid": "00000000-0000-4000-8000-000000000003",
  "sessionId": "00000000-0000-4000-8000-000000000000",
  "timestamp": "2026-05-26T12:00:03.000Z",
  "version": "2.1.144",
  "cwd": "/Users/dev/proj", "gitBranch": "main",
  "isSidechain": false, "userType": "external", "isMeta": true,
  "type": "system",
  "subtype": "turn_duration",
  "durationMs": 4321, "messageCount": 3
}

// L5 — system stop_hook_summary (was the turn halted by a hook?)
{
  "uuid": "00000000-0000-4000-8000-000000000005",
  "parentUuid": "00000000-0000-4000-8000-000000000004",
  "sessionId": "00000000-0000-4000-8000-000000000000",
  "timestamp": "2026-05-26T12:00:04.000Z",
  "version": "2.1.144",
  "cwd": "/Users/dev/proj", "gitBranch": "main",
  "isSidechain": false, "userType": "external", "isMeta": true,
  "type": "system",
  "subtype": "stop_hook_summary",
  "hookCount": 0, "hookInfos": [], "hookErrors": [],
  "preventedContinuation": false
}

// L6 — assistant final response (closes the turn)
{
  "uuid": "00000000-0000-4000-8000-000000000006",
  "parentUuid": "00000000-0000-4000-8000-000000000003",
  "sessionId": "00000000-0000-4000-8000-000000000000",
  "timestamp": "2026-05-26T12:00:05.000Z",
  "version": "2.1.144",
  "cwd": "/Users/dev/proj", "gitBranch": "main",
  "isSidechain": false, "userType": "external",
  "type": "assistant",
  "requestId": "req_def",
  "message": {
    "model": "claude-opus-4-5-20251101",
    "role": "assistant", "id": "msg_002", "type": "message",
    "stop_reason": "end_turn", "stop_sequence": null,
    "content": [
      { "type": "text",
        "text": "Recent Dockerfile changes (3 weeks):\n\n- 2026-05-26 ...\n- 2026-05-21 ..." }
    ],
    "usage": {
      "input_tokens": 1234, "output_tokens": 234,
      "cache_creation_input_tokens": 0, "cache_read_input_tokens": 5678,
      "iterations": [
        { "type": "message", "model": "claude-opus-4-5-20251101" }
      ]
    }
  }
}
```

Reading this end-to-end you can see the data plane (L1 → L2 → L3 → L6) and
the control plane brackets (L4 `turn_duration` + L5 `stop_hook_summary`). A
viewer drops the system lines, a replay tool keeps them, an analytics tool
sums `durationMs` and `output_tokens` across all turns.

---

## 7. Reading order for the schema

If you want to read the schema itself:

1. **Top-level `oneOf`** in `session.schema.json` — 17 message types.
2. **`UserMessage` / `AssistantMessage` / `SystemMessage`** — same envelope
   shape (`uuid`/`parentUuid`/`sessionId`/`timestamp`/`version` + per-type
   fields).
3. **`ContentBlock`** in `$defs` — 9 content-block shapes, discriminated
   by `type`. `ToolUseBlock` and `ToolResultBlock` are the back-and-forth
   pair that drives the conversation loop.
4. **`ToolInput`** — 42 input shapes, one per tool. For API-canonical tool
   shapes, prefer `claude-code/captured/tools_2.1.144.json` — it's the
   source of truth; the schema's $defs are derived from it.
5. **`AttachmentMessage`** — its `attachment` property is its own `oneOf`
   over 38 subtypes. Each `Attachment*` $def lists the typed fields.
6. **`SystemMessage.subtype`** — the system-event log; the subtypes are
   enum'd (10 values: `local_command`, `turn_duration`, `api_error`,
   `stop_hook_summary`, `compact_boundary`, `microcompact_boundary`,
   `bridge_status`, `away_summary`, `scheduled_task_fire`, `informational`).
7. **`ProgressMessage.data.type`** — same pattern, 7 subtypes.

If you're authoring a parser, start with the data plane and ignore
attachments/progress until you need them. If you're building a session
viewer, start with the lifecycle metadata (header) and the data plane
(body), then layer in progress and attachments as you figure out what to
do with them.

---

## 8. Quick reference

| Type | Plane | Schema $def | Frequency (typical) | Replay? |
|---|---|---|---|---|
| `user` | data | `UserMessage` | ~50% of turns | yes |
| `assistant` | data | `AssistantMessage` | ~50% of turns | yes |
| `system` | control | `SystemMessage` | 2-4 per turn | mostly (skip `turn_duration` for size) |
| `progress` | control | `ProgressMessage` | ~44% of all lines | drop by default |
| `attachment` | control | `AttachmentMessage` | varies; 0-20 per turn | **yes — re-inject as context** |
| `summary` | control | `SummaryMessage` | once per `/compact` | yes — replaces the head |
| `permission-mode` | control | `PermissionModeMessage` | per mode toggle | header only |
| `mode` | control | **(missing — drift)** | per mode toggle | header only |
| `agent-setting` | control | `AgentSettingMessage` | per agent switch | header only |
| `agent-name` | control | `AgentNameMessage` | once per session | header only |
| `custom-title` | control | `CustomTitleMessage` | 0-1 per session | header only |
| `ai-title` | control | `AITitleMessage` | 0-1 per session | header only |
| `bridge-session` | control | `BridgeSessionMessage` | 0-1 per session | header only |
| `worktree-state` | control | `WorktreeStateMessage` | 0-1 per session | header only |
| `last-prompt` | control | `LastPromptMessage` | 0-1 per session | header only |
| `pr-link` | control | `PRLinkMessage` | 0-few per session | header only |
| `queue-operation` | control | `QueueOperation` | per queue event | header only |
| `file-history-snapshot` | control | `FileHistorySnapshot` | per Edit/Write | drives `/restore` |
