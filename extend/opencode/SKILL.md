---
name: opencode
description: Use when developing plugins, tools, and extensions for OpenCode v2 (2.x) - plugin contract (Plugin.define, setup/dispose), ctx domains (event.subscribe, session, tool, command, storage), granular event stream, compaction and subagent handling, loader and options pitfalls, MCP integration, testing patterns, or publishing to npm
metadata:
  author: mte90
  version: 4.0.0
  tags:
    - opencode
    - plugin
    - ai-agent
    - mcp
    - tool-development
---

> **Objective:** Use this skill to build OpenCode 2.x plugins that load predictably, survive event-stream disconnects and compaction, and never crash the host — by asserting the plugin is active, guarding optional `ctx` domains, and validating event payloads before use.

# OpenCode Plugin Development (v2)

Field-tested guide for developing plugins for OpenCode 2.x (verified against opencode 2.5.1).

> **Evidence base:** every API name below was verified against a production recovery plugin ported to v2 (190+ v2-specific fix commits) plus the official 2.x docs (<https://opencode.ai/docs/plugins/>, <https://opencode.ai/docs/build/plugins/>, <https://opencode.ai/docs/build/plugins/server/>). The installed CLI is a compiled binary, so event and domain names come from the working plugin source and the official docs — when the docs and a running plugin disagree, the plugin wins. The `@opencode/plugin` package name and the granular event families below are stable; exact method sets on optional domains vary by host version, so feature-detect before calling.

---

## Extension Types — When to Use What

| Extension Type | Best For | Example |
|----------------|----------|---------|
| **Plugin (server)** | Event-driven automation, custom tools, recovery logic | Auto-resume stalled sessions, enforce agent selection |
| **Plugin (TUI part)** | Terminal UI extensions | Custom status widgets, panels |
| **Tools** | AI-triggered actions inside a plugin | `task_complete`, custom search |
| **MCP Servers** | External service integrations | Databases, GitHub, filesystem, remote APIs |
| **Skills** | Knowledge/prompt templates (this file is one) | Framework patterns, project conventions |
| **Commands** | Interactive slash shortcuts | `/deploy`, `/hello` |

A plugin package can expose parts: server (`.` or `./server`), TUI (`./tui`), GUI (`./gui-experimental`), RPC (`./rpc`). The server part's `Plugin.define` id is the plugin id.

---

## The v2 Plugin Contract — Read This First

The v2 plugin package is **`@opencode/plugin`** (not `@opencode-ai/plugin`, which is the 1.x package). Entry shape:

```typescript
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "my-plugin",
  setup(ctx) {
    // runs on load; wire up event subscriptions, tools, commands here
    const dispose = startWork(ctx)
    // setup may return a cleanup function, run on unload
    return () => dispose()
  },
})
```

Options reach the plugin via `ctx.options`. Config lives in `opencode.json`/`opencode.jsonc` under the **plural `plugins` key** (requires opencode 2.0.5+):

```jsonc
{
  "plugins": [
    { "package": "my-plugin", "options": { "timeoutMs": 30000 } },
    "./local-plugin",            // local paths must start with ./ or ../
    "-other-plugin"              // disable directive, matched against the exported id
  ]
}
```

**Do pass options only via `plugins[].options` because a config that uses any other key loads the plugin while its options silently stay at defaults.** A robust plugin falls back to reading the config file itself (`~/.config/opencode/opencode.json` or `opencode.jsonc`, both `plugins` and legacy keys) when `ctx.options` arrives empty, so a mis-keyed config still applies.

Discovery also loads `.opencode/plugins/` (direct `.ts`/`.js` files and package dirs) and `~/.config/opencode/plugins/`. Downloaded packages are cached at `~/.cache/opencode/packages/<name>@*`.

---

## Verify the Plugin Is Actually Active — the Loader Trap

A v2 host can call your plugin through **two loader paths**, and a load is not proof of activity:

1. The full `setup(ctx)` loader — event stream and domains available. Active.
2. The config-plugin service context — the host registers the plugin, then never runs a second loader. **The plugin is NOT active** even though it loaded without any error.

The production case: a host provided only the service context, no `setup()` ran, and the plugin was silently inert. Detect and report:

```typescript
setup(ctx) {
  if (!ctx.event || typeof ctx.event.subscribe !== "function") {
    // service context only — say so once, clearly, then stay inert
    console.warn("[my-plugin] loaded without an event stream — NOT active on this host")
    return
  }
  // ...real setup
}
```

**Do assert activity at startup and print one plain line about it because a plugin that loads silently-inert looks exactly like a broken plugin, and the user cannot tell the difference from the TUI.** Verify from the outside with `/status` inside opencode — it lists loaded plugins.

**Do not emit scary warnings for healthy states because users read any red text as an error** — a "v2 config-plugin API detected" notice was repeatedly misread as a failure. One neutral info line is enough.

---

## The v2 Context (`ctx`) — Domain Map

`ctx` is essentially an OpenCode server client plus plugin domains. Verified domains:

| Domain | Shape | Notes |
|--------|-------|-------|
| `ctx.options` | plugin options from `plugins[].options` | may be empty — see fallback above |
| `ctx.app.version` | host version string | era/version signal |
| `ctx.location` | `{ directory, workspaceID?, project }` | working-directory context |
| `ctx.event.subscribe` | `({ types?, signal? }) => AsyncIterable<Event>` | the event stream (below) |
| `ctx.session` | session domain | `prompt`, `synthetic`, `context`, `interrupt`, `active` + full ops: `create/get/list/remove/update/move/switchAgent/switchModel/generate/command/compact/wait`, and `hook("context"\|"fork"\|"prompt")` |
| `ctx.client` | server client, **optional** | wraps responses in `{ data }` envelopes |
| `ctx.model.get` | `(providerID, modelID) => Model.Info` | `.limit` is the context window — no raw provider walk needed |
| `ctx.plugin.list` | `() => Plugin.Info[]` | v2 has **no `config` domain** — use this to detect other plugins |
| `ctx.storage` | `{ get, set?, remove? }` plugin-scoped KV | **can be `undefined`** — guard it |
| `ctx.tool` | `{ transform, list, hook }` | see Tools below |
| `ctx.command.transform` | register slash commands | see Commands below |

**Do feature-detect optional domains (`ctx.storage`, `ctx.client`, `ctx.session.list`) before every use because hosts differ in what they expose — the production port hit `ctx.storage` being `undefined` 14 times in one day.** When a session domain method is missing, fall back to `ctx.client` — try the domain first, `try/catch`, then the client.

---

## Event Stream (`ctx.event.subscribe`)

Events arrive as `{ type, created, data? }` — no `properties` bag. The stream is **step-centric and granular** (35+ types), not message-centric. Families the production plugin handles:

| Family | Types | Signals |
|--------|-------|---------|
| `session.execution.*` | `started`, `succeeded`, `failed`, `interrupted` | a model turn began/ended; `interrupted` carries a `reason` |
| `session.step.*` | `started`, `streamed`, `ended`, `failed` | one step of a turn |
| `session.text.*` | `started`, `delta`, `ended` | assistant text streaming (deltas in `data`) |
| `session.reasoning.*` | `started`, `delta`, `ended` | reasoning/thinking stream |
| `session.tool.*` | `called`, `input.started`, `input.delta`, `progress`, `success`, `failed` | tool call lifecycle |
| `session.compaction.*` | `started`, `ended`, `failed` | context compaction ran |
| `session.revert.*` | `staged`, `committed`, `cleared` | checkpoint/revert |
| `session.shell.*` / `shell.*` | `started`/`ended`; `created`/`exited` | shell tool activity |
| `session.usage.updated` | — | token/cost accounting |
| `session.idle`, `session.deleted`, `session.synthetic`, `session.retry.scheduled` | — | lifecycle edges |
| `permission.*` | `asked`, `replied` | permission prompts |

**Do validate every `data` payload defensively (`typeof`, `Array.isArray`, `?.`) because event payloads are not guaranteed to match the documented shape — production crashes came from `todos` arriving as `{}` or `undefined`.**

**Do implement event-pump reconnection because the stream can disconnect mid-session and a plugin that never reconnects goes permanently deaf.** Subscribe with a `signal`, catch the stream error, resubscribe with backoff, and re-sync any state you kept (you may have missed events while disconnected).

### No todo event

v2 has **no `todo.updated`** and no built-in todo state. Todos are an opt-in experimental tool (`experimental.todo`); a plugin that needs the list must rebuild it by subscribing to `session.tool.*` and reading `todowrite` tool parts from `ctx.session.context()` history. Maintainer guidance: "a plugin can rebuild the list with `ctx.event.subscribe()`".

### Compaction resets what you were watching

Compaction is a v2 message type (often owned by a context-management plugin) that rewrites session history. **Do re-arm and reconcile your monitored state on `session.compaction.ended` because counters and latches computed from pre-compaction history no longer match the new history — the production plugin lost stall/retry counters across compaction until they were persisted in `ctx.storage` and reconciled after reload.**

---

## Hard-Won Rules (violate these and the plugin breaks)

### Rule 1 — Assert the plugin is active

Covered above: detect the service-context-only load, say one plain line, stay inert. A silent inert plugin is indistinguishable from a broken one.

### Rule 2 — Never let an async handler throw unhandled

Event handlers run fire-and-forget inside the host process. A rejected promise can become an unhandled rejection and take the host down. Wrap every handler body and every `setInterval` callback in a `safe()` boundary:

```typescript
async function safe<T>(fn: () => Promise<T>, label: string): Promise<T | undefined> {
  try { return await fn() }
  catch (e) {
    const msg = e instanceof Error ? e.message : String(e)
    console.error(`[my-plugin] ${label}: ${msg}`)
    return undefined
  }
}

for await (const event of ctx.event.subscribe({ signal })) {
  safe(() => handleEvent(event), "event handler").catch(() => {})
}
```

### Rule 3 — No cross-instance state files

**Do keep per-instance state in `ctx.storage` (or per-session in memory) because a marker file shared across concurrently running opencode processes corrupts state — the production plugin's shared `.paused` file broke as soon as two opencode instances ran at once.** Process-lifetime pause is acceptable; a file in `~/.config/` that any instance reads and all instances honor is not.

### Rule 4 — Fingerprint subagent loops

Subagents can loop on the same failing command. **Do fingerprint child-session activity (hash the tool name + input, e.g. from `state.input`) and break the loop after N repeats because nobody else is watching — the parent only sees a busy child.** On detection: nudge with a different instruction, or interrupt the child, and reset its todo list.

### Rule 5 — Match `shell`, not `bash`

The shell tool is named `shell` in v2 (it was `bash` in 1.x). **Do match tool names per host era because a name-based guard written for `bash` never fires on v2 and your watchdog silently watches nothing.**

### Rule 6 — English-only claim patterns

**Do write done/claim detection patterns in English only because claim phrases are prompts you send and match — mixing languages produces false negatives (a model answering in Italian is not "claiming done in Italian") and the pattern list becomes unbounded.** The model's replies may be any language; your *patterns* are English.

### Rule 7 — `codemode: false` for model-callable tools

A tool registered without `options: { codemode: false }` is only reachable through the Code Mode `execute` runtime, not callable by the model directly. If the model itself must call your tool (a completion signal, a commit gate), set it:

```typescript
ctx.tool.transform((editor) => editor.add({
  name: "task_complete",
  description: "Signal that all work is complete",
  options: { codemode: false },   // DIRECT, not Code Mode
  input: { type: "object", properties: {}, additionalProperties: false },
  execute: async (_input, toolCtx) => "acknowledged",
}))
```

### Rule 8 — `session.synthetic()` may be rejected

Some providers reject synthetic messages. **Do fall back to `ctx.session.prompt()` when `synthetic()` fails because a provider quirk must not disable your recovery path.**

---

## Tools, Commands, Storage

- **Tools**: `ctx.tool.list()`, `ctx.tool.transform((editor) => editor.add(...)/.remove(...))` — tool shape `{ name, description, input (JSON schema), options, execute }`; observe other tools' execution with `ctx.tool.hook("execute.after", cb)`.
- **Commands**: `ctx.command.transform((cmd) => cmd.add({ name, description, execute }))` — `execute` receives `{ sessionID, prompt, delivery }`.
- **Storage**: `ctx.storage.get/set/remove` — namespaced per plugin (you cannot read another plugin's data). Guard for `undefined`; persist recovery counters here so they survive reloads.
- **Sending into a session**: `ctx.session.prompt({ sessionID, text })` for a visible user turn; `ctx.session.synthetic({ sessionID, text })` for no-banner injection; `ctx.session.interrupt({ sessionID, resume })` to abort (v2 `session.execution.interrupted` carries a `reason` — check it before treating an interrupt as user-cancelled).
- **Logging**: v2 has **no `ctx.app.log`**. Write your own log file (per-line `appendFileSync` with a size cap/rotation) or plain `console` output — the server process output is the only host-provided channel.

---

## Debugging

### Plugin loaded but nothing happens

1. Run `/status` inside opencode — is the plugin listed?
2. If listed but inert: the service-context-only load (Rule 1) — check your startup line in the server output.
3. If not listed: check the config key (plural `plugins`), the package cache (`~/.cache/opencode/packages/<name>@*`), and that the built entry file exists.

### Options ignored

The config used a non-`plugins[].options` key — options silently default (see contract section). Print the received `ctx.options` once at startup.

### Event handlers never fire

The stream disconnected and there is no reconnect — see the event-stream section. Also check you subscribed with the right `types` filter.

### Wrong message shape

v2 parts arrive as granular events, not `message.updated` part streams: tool parts use `name`/`id`/`state.content[]` (an array of `{type, text}`) with status at `state.status`. Message types in history: `assistant`, `user`, `synthetic`, `idle`, `system`, `model-switched`, `compaction`.

---

## Summary Checklist

Before publishing a v2 plugin:

- [ ] Entry is `Plugin.define({ id, setup })` from `@opencode/plugin`, exporting a dispose function when it holds resources
- [ ] Startup detects the service-context-only load and prints one plain status line
- [ ] Config uses the plural `plugins` key with `options`; plugin falls back to reading config when `ctx.options` is empty
- [ ] `ctx.storage`/`ctx.client`/optional session methods feature-detected, never assumed
- [ ] Event pump reconnects after disconnects; state re-synced after reconnect
- [ ] `session.compaction.ended` re-arms counters and latches
- [ ] All event `data` payloads validated (`typeof`, `Array.isArray`, `?.`)
- [ ] Every async handler and timer wrapped in a `safe()` boundary
- [ ] Model-callable tools set `codemode: false`
- [ ] No cross-instance state files; per-plugin state in `ctx.storage`
- [ ] Claim/done patterns English-only
- [ ] `bun test` passes; `bun build` produces the entry the config points at

---

## Deep Dives

The following reference files contain detailed documentation on specific topics. They are loaded on demand from this entry file:

- **Event Catalog, Subagents & Tools** — full granular event families with payloads, message/part shapes, subagent loop fingerprinting, compaction survival, tool/command APIs → [`references/subagents-tools.md`](references/subagents-tools.md)
- **Client, SDK & MCP** — `ctx.client` usage, `{ data }` envelopes, session domain fallbacks, MCP server configuration → [`references/mcp-sdk-api.md`](references/mcp-sdk-api.md)
- **Testing & Real-World Patterns** — mock-`ctx` tests, contract/regression tests, injectable delays, poll-based waits → [`references/testing-patterns.md`](references/testing-patterns.md)
- **Configuration & Publishing** — config keys and options delivery, discovery paths, cache, build config, npm distribution → [`references/config-publishing.md`](references/config-publishing.md)
