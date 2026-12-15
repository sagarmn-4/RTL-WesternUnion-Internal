# RTL-Western-Union-Internal — Figma Plugin

## What this is
An internal Western Union Figma plugin for translating and RTL-adapting designs. Functionally identical to the public RTL Multilingual plugin but branded for internal use with WU-specific font mappings (PP Right Grotesk → Noto weight mappings).

Distributed internally — not published on Figma Community.

## Repo
- GitHub: sagarmn-4/RTL-WesternUnion-Internal
- Local: OneDrive/.../Figma/PluginDevemopment/RTL/RTL-Western-Union-Internal

## File structure
- `code.ts` — main plugin logic (TypeScript source)
- `code.js` — compiled output, embedded with ui.html (DO NOT edit directly)
- `ui.html` — plugin UI (HTML/CSS/JS, no framework)
- `build.mjs` — esbuild build script
- `manifest.json` — Figma plugin manifest (ID: a14e05fc-3359-442e-9517-a207dd14633d)

## Build — IMPORTANT SANDBOX CONSTRAINT
The sandbox write allowlist uses the OLD folder name `RTL-WesternUnion-Internal` (hyphenated), but the actual folder is `RTL-Western-Union-Internal` (extra hyphen). This means:

- **Bash `npm run build` CANNOT write `code.js`** to the actual folder
- Workaround: build to `$TMPDIR` via inline node script, then write with the Write tool

```bash
cd "/Users/319264/.../RTL-Western-Union-Internal" && node -e "
const esbuild = require('esbuild')
const fs = require('fs')
const ui = fs.readFileSync('ui.html', 'utf8')
esbuild.buildSync({
  entryPoints: ['code.ts'],
  bundle: true,
  outfile: process.env.TMPDIR + '/internal-code.js',
  platform: 'browser',
  target: 'es2017',
  define: { __html__: JSON.stringify(ui) }
})
console.log('Built OK')
"
```

Then read `$TMPDIR/internal-code.js` and write it to `code.js` using the Write tool.

Git commits/pushes are also blocked in the sandbox — the user must run them manually in their terminal.

## Architecture
Identical to the public plugin. See the public plugin's CLAUDE.md for full architecture details.

Key difference: `mappedStyle()` in `code.ts` includes WU-specific font mappings:
```typescript
if (family.startsWith('pp right grotesk')) {
  if (style === 'widemedium') return 'ExtraBold'
  if (style === 'wideblack') return 'Black'
}
```

## Conventions
- Never call `figma.notify` for debug output — remove before committing
- Always edit `code.ts` + `ui.html`, then build to `code.js` using the workaround above
- U+2028 (Shift+Enter) must NEVER appear as a literal character in JS source — use `String.fromCharCode(0x2028)` in `ui.html` instead
- `setTextDirection` is called ONLY in `adaptLayout`. Do NOT add it to `applyTranslations` — causes double-flip that cancels alignment mirroring
- User must commit/push manually (sandbox blocks git on this path)

## Version history
- v2.1 (Dec 2026): Fix line break preservation (U+2028), fix text alignment preservation for same-direction translations, fix double-flip bug in cross-direction alignment mirroring
