<!-- Loaded on demand from ../SKILL.md -->

# Event Catalog, Subagents & Tools (v2)

## Full Event Catalog

Subscribe with `ctx.event.subscribe({ types?, signal? })`; each event is `{ type, created, data? }`. Names verified from a production v2 plugin's event switch:

| Type | `data` carries (typical) | Use for |
|------|--------------------------|---------|
| `session.execution.started` | session/turn id | a model turn began |
| `session.execution.succeeded` | — | turn finished cleanly |
| `session.execution.failed` | error info | turn failed → recovery candidate |
| `session.execution.interrupted` | **`reason`** | abort — check `reason` before treating as user-ESC |
| `session.step.started` / `session.step.streamed` / `session.step.ended` / `session.step.failed` | step info | step-level progress; `streamed` = activity heartbeat |
| `session.text.started` / `session.text.delta` / `session.text.ended` | delta text | assistant text streaming |
| `session.reasoning.started` / `session.reasoning.delta` / `session.reasoning.ended` | delta text | reasoning stream (a turn with only reasoning and no text is a silent dead stream) |
| `session.tool.called` / `session.tool.input.started` / `session.tool.input.delta` / `session.tool.progress` / `session.tool.success` / `session.tool.failed` | tool name, id, state | tool lifecycle; `state.input` for fingerprinting |
| `session.compaction.started` / `session.compaction.ended` / `session.compaction.failed` | summary info | history was rewritten → re-arm state |
| `session.revert.staged` / `session.revert.committed` / `session.revert.cleared` | — | checkpoint/revert edges |
| `session.shell.started` / `session.shell.ended` | shell info | shell tool activity (tool name is `shell`, not `bash`) |
| `shell.created` / `shell.exited` | process info | shell process lifecycle |
| `session.usage.updated` | token/cost counters | context-saturation math |
| `session.idle` | session id | session went idle — the main recovery trigger |
| `session.deleted` | session id | drop your watch state |
| `session.synthetic` | — | a synthetic message was injected (often yours) |
| `session.retry.scheduled` | retry info | provider retry incoming — don't double-recover |
| `permission.asked` / `permission.replied` | permission info | permission gate edges |

**Do treat `session.step.streamed`/`session.text.delta`/`session.tool.progress` as liveness and `session.idle`/`session.execution.*` as state transitions because mixing the two produces watchdogs that fire during healthy streaming.**

## Message & Part Shapes (history via `ctx.session.context()`)

Message `type` values in history: `assistant`, `user`, `synthetic`, `idle`, `system`, `model-switched`, `compaction`.

Tool parts: `name` (tool name), `id` (call id), `state.content[]` (array of `{ type, text }`), `state.status` (`completed`/`error`), `state.input` (tool input — the fingerprint source). Text/reasoning parts carry `text`.

**Do not look for 1.x part fields (`tool`, `callID`, `state.output`) because v2 renamed all three — guards written against the old shape match nothing.**

## Subagent Handling

### Spawning and tracking

Child sessions carry `parentID`; there is **no parent-link event**, so fetch per-session info explicitly (`ctx.client.session.get`, cached) or track children yourself.

### Loop fingerprinting

**Do fingerprint each child's tool activity — hash the tool `name` plus `state.input` — and break the loop after N identical fingerprints because subagents repeat the same failing command indefinitely and the parent just sees "busy".** On detection: interrupt the child, send a different instruction, and reset its todo list.

```typescript
const fingerprint = `${eventToolName}:${stableStringify(stateInput)}`

function isLooping(w: ChildWatch, fingerprint: string): boolean {
  w.fingerprints.push({ fp: fingerprint, at: Date.now() })
  const cutoff = Date.now() - 10 * 60_000
  w.fingerprints = w.fingerprints.filter((f) => f.at >= cutoff)
  const repeats = w.fingerprints.filter((f) => f.fp === fingerprint).length
  return repeats >= 3
}
```

### Empty-result validation

After a child completes, check its history: an assistant turn with no text parts (reasoning only, or nothing) is a dead response — retry or escalate instead of treating it as done.

### Orphan parent

A parent can stay "busy" after its child finishes. Track busy counts per watch; after `childWaitMs + graceMs` with no child activity, probe the child — if it is done and the parent is still busy, interrupt and re-prompt the parent.

### Interrupts and reasons

`session.execution.interrupted` carries a `reason`. **Do branch on the reason (user-ESC vs plugin-initiated vs system) before setting user-cancelled state because the 1.x timing race (status event before error event) is replaced by a single event whose reason is authoritative.**

## Compaction Survival

Compaction rewrites history (often owned by a context-management plugin). Monitored state computed from history — counters, latches, "last assistant text" caches — silently goes stale:

1. **Persist counters in `ctx.storage`** so they survive restarts and reloads.
2. **On `session.compaction.ended`, re-arm and reconcile**: re-read the (new) history, recompute derived state, keep persisted counters only if they still describe the same session phase.
3. **On reload, reconcile persisted counters against current history** — a counter that says "3 retries" against a history that no longer contains those retries is a lie that blocks recovery forever.

## Todo Rebuild (no todo event)

v2 has no `todo.updated` and no built-in todo state. To know open tasks: subscribe to `session.tool.*`, collect `todowrite` tool calls, parse `state.input` (the todo list payload), and maintain the list yourself from `ctx.session.context()` history on startup. **Do rebuild from history on every start because todos live only in the message log — there is no queryable store.**

## Tool System

```typescript
// register / update / remove
ctx.tool.transform((editor) => editor.add({
  name: "my_search",
  description: "Search the codebase for a pattern",
  input: { type: "object", properties: { query: { type: "string" } }, required: ["query"], additionalProperties: false },
  options: { codemode: false },        // omit only for Code-Mode-only tools
  execute: async (input, toolCtx) => `results for ${input.query}`,
}))
ctx.tool.list()                        // see registered tools
ctx.tool.hook("execute.after", cb)     // observe any tool's execution
```

**Do set `codemode: false` on every tool the model itself must call because the default makes it reachable only through the Code Mode `execute` runtime — the tool exists, the model just cannot see it.**

## Commands

```typescript
ctx.command.transform((cmd) => cmd.add({
  name: "my-command",
  description: "Do a thing",
  execute: async ({ sessionID, prompt, delivery }) => {
    // run logic; use sessionID to act on the invoking session
  },
}))
```
