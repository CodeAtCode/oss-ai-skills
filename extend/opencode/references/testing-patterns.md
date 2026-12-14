<!-- Loaded on demand from ../SKILL.md -->

# Testing & Real-World Patterns (v2)

## Mock `ctx` for v2

The v2 contract is `setup(ctx)` with an `event.subscribe` async-iterable and domain methods. Mock exactly that:

```typescript
import { mock } from "bun:test"

function createMockContext(opts: {
  events?: any[]                       // queued events to replay
  sessions?: Record<string, any[]>     // history per session id
} = {}) {
  const promptCalls: any[] = []
  const queue = [...(opts.events ?? [])]
  async function* subscribe() { while (queue.length) yield queue.shift() }
  const ctx = {
    options: {},
    app: { version: "2.5.1" },
    event: { subscribe: mock(subscribe) },
    session: {
      prompt: mock(async (cfg: any) => { promptCalls.push(cfg); return {} }),
      synthetic: mock(async (cfg: any) => { promptCalls.push(cfg); return {} }),
      context: mock(async (cfg: any) => opts.sessions?.[cfg.sessionID] ?? []),
      interrupt: mock(async () => ({})),
    },
    storage: { get: mock(async () => undefined), set: mock(async () => {}), remove: mock(async () => {}) },
    model: { get: mock(() => ({ limit: 128_000 })) },
    plugin: { list: mock(() => []) },
    tool: { transform: mock(() => {}), list: mock(() => []), hook: mock(() => {}) },
    command: { transform: mock(() => {}) },
  } as any
  return { ctx, promptCalls }
}
```

**Do replay events through the real `subscribe` async-iterable rather than calling your handler directly because the pump (reconnect, error handling, ordering) is half the v2 logic and bypassing it tests nothing.**

## Contract / Regression Tests (source-scanning)

bun's test runner does not fatal on unhandled rejections, so behavioral tests miss crash bugs. Read the source and assert structural rules:

```typescript
import { readFileSync } from "node:fs"

const SOURCE = readFileSync(join(import.meta.dir, "index.ts"), "utf8")

test("REGRESSION: subscribe loop wraps handleEvent in safe()", () => {
  expect(SOURCE).toMatch(/safe\(\(\) => handleEvent\(/)
})

test("REGRESSION: storage guarded before use", () => {
  expect(SOURCE).toMatch(/ctx\.storage\s*&&|!ctx\.storage/)
})

test("REGRESSION: event-pump reconnect exists", () => {
  expect(SOURCE).toMatch(/reconnect|resubscribe/i)
})
```

**Do pin the prod shape too because the entry file is what the host loads — assert the built module exports the `Plugin.define` result and nothing else:**

```typescript
test("PROD SHAPE: entry exports only the plugin definition", async () => {
  const mod = await import("./index")
  expect(Object.keys(mod).filter((k) => k !== "default")).toEqual([])
})
```

## Guard-Path Tests (the v2-specific ones)

Each known host gap deserves a missing-path test — the production suite grew exactly these:

- **storage-undefined path**: `ctx.storage` set to `undefined`; plugin must not throw and must degrade.
- **reconnect missing-path**: `subscribe` throws once, then yields; plugin must resubscribe and re-sync.
- **compaction re-arm**: replay `session.compaction.ended`; counters must reset/reconcile, not survive blindly.
- **service-context load**: `ctx.event` absent; plugin logs once and stays inert.
- **synthetic rejection**: `session.synthetic` throws; plugin falls back to `session.prompt`.

## Injectable Delays

**Do inject every timing knob (thresholds, warmup, delays) via `ctx.options` and zero them in tests because fixed waits in the suite are the difference between 104s and 23s runtime.**

```typescript
const warmupMs = options.warmupMs ?? 60_000
const stallThresholdMs = options.stallThresholdMs ?? 180_000

// in tests:
const hooks = await setup({ ...ctx, options: { warmupMs: 0, stallThresholdMs: 10 } })
```

## Poll-Based Waits

**Do poll for the expected condition with a deadline instead of a fixed `sleep(n)` because fixed waits are either flaky (too short) or slow (too long), and they never fail for the right reason:**

```typescript
async function until(cond: () => boolean, timeoutMs = 2_000, stepMs = 10): Promise<void> {
  const deadline = Date.now() + timeoutMs
  while (!cond()) {
    if (Date.now() > deadline) throw new Error(`condition not met within ${timeoutMs}ms`)
    await new Promise((r) => setTimeout(r, stepMs))
  }
}

// in a test:
await until(() => promptCalls.length === 1)
expect(promptCalls[0].text).toContain("continue")
```

## Type Checking

```bash
bun x tsc --noEmit -p tsconfig.json
```

**Do keep a local `PluginInput` interface mirroring the shipped contract types because the installed `@opencode/plugin` version may lag the host — but mark optional domains optional (`storage?`, `client?`) so `tsc` forces the guards the runtime needs** (the production port hit `'ctx.storage' is possibly 'undefined'` 14 times in one session before the types were fixed).

## Language Discipline

**Do keep claim/done detection patterns English-only and pin it with a test because pattern lists drift into other languages and then match nothing:**

```typescript
test("REGRESSION: done-claim patterns are English-only", () => {
  for (const pattern of DONE_CLAIM_PATTERNS) {
    expect(pattern).toMatch(/^[\x20-\x7E]+$/)   // printable ASCII only
  }
})
```
