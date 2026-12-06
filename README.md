# dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix

English | [中文](README.zh.md)

A DSH plugin that fixes two related bugs in the `sandbox_permissions` and `justification` fields across four tools: `pwsh`, `bash`, `fs` (write/edit), and `dsh-sandbox`.

> **This fork (`Huaxidesu/…`) repairs the patch engine itself.** Upstream `1.0.7` silently failed to patch `dsh-tool-bash` at all, and left `dsh-tool-pwsh`/`dsh-tool-fs` referencing an **unimported** `WIDER_MODES` — which turns a missing fix into a hard `ReferenceError`. See [Fork changes](#fork-changes) below.

## The Bug

When a session is already at `danger-full-access` mode, two errors can occur:

1. **Empty justification**: The model sends `justification: ""` (empty string), which triggers `validateEscalationArgs` to throw `invalid justification: expected a non-empty sentence`.
2. **No-op escalation**: The model sends `sandbox_permissions: "danger-full-access"` (same as current mode), which triggers `approveEscalation` to throw `sandbox escalation to "X" is not strictly wider`.

This is the 4th independent report ([GitHub #3519](https://github.com/deepseek-ai/deepseek-harness/discussions/3519) → [#4359](https://github.com/deepseek-ai/deepseek-harness/discussions/4359) → [#4383](https://github.com/deepseek-ai/deepseek-harness/discussions/4383) → [#4412](https://github.com/deepseek-ai/deepseek-harness/discussions/4412)) and affects all sessions using non-default models.

## The Fix

Two-layer defense:

1. **Schema descriptions**: Updated to clearly explain that same-mode retries are accepted as no-ops, reducing the model's tendency to send empty fields.
2. **Runtime normalization**: Added normalization logic at each tool's execute/resolvePolicy entry point to clear escalation parameters when the requested mode is not strictly wider than the effective mode.

Real widening is untouched: `workspace-write → danger-full-access` still asks for approval. Only requests that cannot widen (same mode, or narrower) are dropped.

## Fork changes

Upstream `1.0.7` shipped a patch engine whose anchors no longer matched the DSH tool sources, so several operations failed **silently**:

| Problem | Effect upstream | Fix in this fork |
|---|---|---|
| `dsh-tool-bash` anchors all mismatched (import line, `validateBashArgs` signature, schema text) | **bash was never patched** — the tool most likely to hit the bug stayed broken | Anchors rewritten against the real source; normalization is now an `insertAfter` on the existing `standingPolicy` line |
| `dsh-sandbox` used `replaceRange` starting at the function signature | The whole `async function approveEscalation(request, approval) {` line was **deleted**, leaving a bare `return` → `SyntaxError: Illegal return statement`, so the module would not load at all | Replaced with a new `replaceLineWithBlock` op that swaps **only** the throwing line and keeps the signature |
| `index.js` used `require('node:child_process')` in an ES module | `ReferenceError` killed `checkAndPatch`, so the advertised **auto-repair never ran** | Removed the stray `require`; `execSync` was already imported at the top |
| `pwsh`/`fs` normalization inserted but import anchor missed | `WIDER_MODES` was **not imported** → `ReferenceError` at every call | Import anchors corrected (real line carries `sandboxPermissionsDescription`, not `canonicalPath`) |
| `sandbox_permissions` description patched as a literal in three files | That text is produced by `sandboxPermissionsDescription()` in `dsh-sandbox`, so all three ops were no-ops | Replaced by one op on the shared function in `dsh-sandbox` |
| `justification` description anchor missed | Stale description, model still tempted to send blanks | Anchors updated to the real text (includes the “Use the language…” sentence) |
| `index.js` dereferenced `baseDirs[0]` before the empty-array guard | Crash when no `@deepseek-ai` directory resolved | Guard moved above the dereference |

Verified in this fork, from a pristine tree:

- `patch.js debug` → **11/11** operations match across all four files.
- Importing all four modules succeeds (no `SyntaxError`).
- `approveEscalation` behaviour: same-mode and narrower requests **return** the current mode; genuine widening still **throws** “requires approval”.

> **Why the `dsh-sandbox` op matters most.** The original code already short-circuits `mode === effectiveMode`, but `danger-full-access` has no key in `WIDER_MODES`, so `(WIDER_MODES[effectiveMode] ?? [])` is empty and `.includes(mode)` is `false` — the guard fell through to the throw every time. Turning that throw into a return is the whole fix, and it must not touch the function signature.

## How It Works

- **Install** (`dsh plugin add`): The plugin is installed and Cordis injects the dynamic plugin line.
- **First load**: The `apply()` function in `index.js` runs `patch.js apply`, which backs up original files and applies all modifications. This happens automatically on first plugin load.
- **Auto-repair**: On every client start/restart, the plugin checks if patches are still valid. If patches are lost (e.g., after a desktop client update), it automatically re-applies them.
- **Multi-target**: The plugin detects both DSH_HOME and desktop installation directories. If the hard link is broken (e.g., after a desktop update), it modifies both locations.
- **Uninstall** (`dsh plugin remove`): The `preuninstall` script runs `patch.js restore`, which restores all original files from backups.

## Installation

```powershell
dsh plugin --profile web add dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix@latest
```

## Uninstallation

**Step 1**: Restore original files from backups:

```powershell
cd $env:DSH_HOME\profiles\web\node_modules\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix
node scripts/patch.js restore
```

This restores the four tool files (`dsh-sandbox`, `dsh-tool-pwsh`, `dsh-tool-bash`, `dsh-tool-fs`) to their original state using backups stored in `$env:DSH_HOME\backups\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix\`.

**Step 2**: Remove the plugin:

```powershell
dsh plugin --profile web remove dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix
```

> **How backups work**: When the plugin first applies patches, it copies the original files to `DSH_HOME\backups\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix\` (outside the plugin directory). These backups persist even after the plugin is removed, so you can always restore.

## What Gets Modified

| File | Change |
|------|--------|
| `dsh-sandbox/lib/index.js` | `approveEscalation`: throw → return effectiveMode; `sandboxPermissionsDescription`: documents the same-mode no-op |
| `dsh-tool-pwsh/lib/index.js` | import `WIDER_MODES`, execute normalization, `justification` description |
| `dsh-tool-bash/lib/index.js` | import `WIDER_MODES`, execute normalization, `justification` description |
| `dsh-tool-fs/lib/index.js` | import `WIDER_MODES`, resolvePolicy normalization, `justification` description |

## Verifying the patch

```powershell
cd $env:DSH_HOME\profiles\<profile>\node_modules\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix
node scripts/patch.js status   # MARKER present per file?
node scripts/patch.js debug    # dry run: do the anchors still match?
node scripts/patch.js apply    # patch for real
node scripts/patch.js restore  # back to pristine
```

`debug` prints one line per operation. A `✗ … 锚点=0 / 行 未找到` means the DSH version you run moved that line — the engine skips it, so the corresponding fix is **not** applied. `apply` is idempotent: already-patched operations report `已是目标状态`.

After `apply`, **restart DSH** — these four files are loaded at startup, so an in-place edit does not take effect in a running session.

## Compatibility

- Compatible with the latest `dsh-std` plugin meta protocol
- Does not conflict with other plugins (modifies only tool implementation files)
- Works with both desktop and web installations (modifies DSH_HOME, which is hard-linked to the desktop app)
- Anchors are written against the DSH `0.2.2` tool sources; re-run `patch.js debug` after a DSH upgrade (see [Verifying the patch](#verifying-the-patch))

## License

MIT
