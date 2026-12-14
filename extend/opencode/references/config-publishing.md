<!-- Loaded on demand from ../SKILL.md -->

# Configuration, Build & Publishing (v2)

## Configuration

### Install a plugin

In `~/.config/opencode/opencode.json` (or `opencode.jsonc`, or the project's `.opencode/` config). Requires opencode 2.0.5+:

```jsonc
{
  "plugins": [
    "my-plugin@1.0.0",                       // from npm
    "./local-plugin",                        // local: must start with ./ or ../, resolved relative to the config file
    { "package": "my-plugin", "options": { "timeoutMs": 30000, "enabled": true } },  // with options
    "-other-plugin"                          // disable directive; matched against the plugin's exported id ("*" disables all)
  ]
}
```

**Do put options in the object form under the plural `plugins` key because options reach a v2 plugin only via `plugins[].options` — every other placement loads the plugin with options silently at defaults.**

### The options-fallback pattern

Because a mis-keyed config silently drops options, a production plugin reads the config itself when it receives none:

```typescript
setup(ctx) {
  let options = ctx.options ?? {}
  if (Object.keys(options).length === 0) {
    // config may have used a legacy/other key — read the file once
    for (const candidate of ["~/.config/opencode/opencode.json", "~/.config/opencode/opencode.jsonc"]) {
      const parsed = readConfigIfExists(candidate)   // JSONC-tolerant parse
      const block = parsed?.plugins?.find((p) => typeof p === "object" && p.package === "my-plugin")
      if (block?.options) { options = block.options; break }
    }
  }
  // ...proceed with options
}
```

### Discovery locations

| Location | Purpose |
|----------|---------|
| `plugins[]` in `opencode.json`/`opencode.jsonc` | npm packages and local paths (`./`, `../`) |
| `.opencode/plugins/` (project) | direct `.ts`/`.js` files and immediate package dirs |
| `~/.config/opencode/plugins/` | user-level plugin files and packages |
| `~/.cache/opencode/packages/<name>@*` | download cache for npm packages |

To force a fresh copy after publishing a new version:

```bash
rm -rf ~/.cache/opencode/packages/my-plugin@*
```

then restart opencode (or re-run the config reload) so the package is fetched again.

### Verify what loaded

Run `/status` inside opencode — it lists loaded plugins. **Do not treat "no load error" as "active" — a config-plugin service-context load produces no error while leaving the plugin inert** (see the entry file's loader-trap section).

---

## Build Configuration

```json
{
  "name": "my-opencode-plugin",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "scripts": {
    "build": "bun build src/index.ts --outdir dist --target bun",
    "dev": "bun build src/index.ts --outdir dist --target bun --watch",
    "test": "bun test",
    "prepublishOnly": "bun run build"
  },
  "files": ["dist", "README.md", "LICENSE"],
  "dependencies": {
    "@opencode/plugin": "latest"
  },
  "devDependencies": {
    "@types/bun": "latest",
    "typescript": "latest"
  }
}
```

> `--target bun` is required — OpenCode runs on bun, and the plugin runs inside the host process. The output is a single bundled entry file.

**Do import from `@opencode/plugin` (not `@opencode-ai/plugin`) because the 1.x package does not define `Plugin.define` and the v2 host expects the v2 entry shape.** If the exact types are not on this machine, mirror the contract in a local interface (the production plugin defines its own `PluginInput` mirroring the shipped `app.ts`) and feature-detect at runtime.

### One package, two host generations

A single npm package can serve both 1.x and 2.x hosts: the entry exports both shapes and dispatches by context shape — `ctx.app.version` present → v2 `setup(ctx)`; `ctx.serverUrl` or `ctx.client.session` present → 1.x loader; a service-only context (no event stream) → inert. The production reference for this dispatch is `opencode-auto-resume`'s `src/dispatch.ts` on GitHub. Keep the v2 build at a separate output (e.g. `dist/v2/index.js`) and point the right entry per host.

---

## Publishing & Distribution

### Package structure

```
my-opencode-plugin/
├── package.json
├── tsconfig.json
├── src/
│   └── index.ts
├── dist/
│   └── index.js
└── README.md
```

### Publishing to npm

```bash
npm run build   # produces dist/index.js
npm test
npm publish --access public
```

**Do document the config key and the options block in the README because most "my options are ignored" reports are config-key mistakes, not code bugs.** Include the `/status` verification step in the install instructions.
