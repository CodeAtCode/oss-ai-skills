<!-- Loaded on demand from ../SKILL.md -->

# Client, SDK & MCP (v2)

## The `ctx.client` — Optional Server Client

`ctx` already exposes most server operations as domains (`ctx.session`, `ctx.model`, `ctx.plugin`). `ctx.client` is the raw server client for everything else, and it is **optional** — feature-detect it.

**Do wrap client responses as `{ data }` envelopes because v2 client calls resolve to `{ data: ... }` — reading the result directly (without `.data`) yields `undefined` fields.**

```typescript
async function listSessions(ctx: PluginInput): Promise<SessionInfo[]> {
  if (ctx.client && typeof ctx.client.session.list === "function") {
    const { data } = await ctx.client.session.list()
    return data
  }
  // domain fallback
  return ctx.session.list ? ctx.session.list() : []
}
```

### Domain-then-client fallback

`ctx.session` on some hosts omits `list`, `active`, or `compact`. **Do try the domain method first, catch, then fall back to the client, catching each separately because a missing method throws and a single try/catch would mask which path failed.**

```typescript
async function callSessionApi(ctx: PluginInput, op: string, arg: unknown) {
  const domain = (ctx.session as any)?.[op]
  if (typeof domain === "function") {
    try { return await domain.call(ctx.session, arg) } catch { /* fall through */ }
  }
  const clientOp = (ctx.client?.session as any)?.[op]
  if (typeof clientOp === "function") {
    return await clientOp.call(ctx.client!.session, arg)
  }
  throw new Error(`session.${op} unavailable on this host`)
}
```

## Session Domain — Verified Methods

| Method | Purpose |
|--------|---------|
| `ctx.session.prompt({ sessionID, text })` | send a visible user prompt; preserves nothing implicitly — pass agent/model explicitly when you must preserve them |
| `ctx.session.synthetic({ sessionID, text })` | inject a message without the TUI banner; some providers reject it — fall back to `prompt` |
| `ctx.session.context({ sessionID })` | fetch message history (parts: `text`, `tool`, `reasoning`; tool parts carry `name`, `id`, `state.content[]`, `state.status`) |
| `ctx.session.interrupt({ sessionID, resume })` | abort the running turn; the `session.execution.interrupted` event carries a `reason` |
| `ctx.session.active(...)` | active-session state; availability varies — feature-detect |
| `create/get/list/remove/update/move/switchAgent/switchModel/generate/command/compact/wait` | full session operations (official docs) |
| `ctx.session.hook("context"\|"fork"\|"prompt")` | session-scoped hooks: rewrite context, intercept forks, gate prompt admission |

**Do read the model's context limit via `ctx.model.get(providerID, modelID).limit` because walking raw provider lists is a 1.x workaround — v2 exposes the limit directly.**

**Do detect other plugins via `ctx.plugin.list()` because v2 removed the `config` domain — cache the result if you check repeatedly.**

## MCP Integration

MCP servers are configured in `opencode.json` and appear to the model as tools:

```jsonc
{
  "mcpServers": {
    "github": {
      "command": "mcp-github",
      "args": [],
      "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
    }
  }
}
```

- `${VAR}` in `env` expands from the environment.
- MCP tool calls surface in the event stream as `session.tool.*` events like any other tool — a plugin that watches tool activity sees MCP tools under their registered names.
- To publish your own MCP server, follow the Model Context Protocol SDK for your language; OpenCode consumes standard stdio servers, no plugin code required.

Docs: <https://opencode.ai/docs/mcp-servers/>

## What v2 Removed (Do Not Port)

**Do not port these 1.x APIs because they do not exist in v2 and calls fail or silently no-op:**

| 1.x API | v2 replacement |
|---------|----------------|
| `ctx.client.app.log(...)` | own log file or `console` output |
| `ctx.config.get()` (config domain) | `ctx.plugin.list()` + read config file directly |
| `todo.updated` event + built-in todo tools | rebuild the list from `todowrite` tool parts via `ctx.session.context()` / `session.tool.*` events |
| `message.updated` part streaming | granular `session.text.*` / `session.tool.*` / `session.reasoning.*` events |
| `session.status()` status map | `session.execution.*` events + `ctx.session.active()` |
| `session.summarize()` | `ctx.session.compact()` / `session.compaction.*` events |
