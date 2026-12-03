# Stage 6 — architecture and import-boundary check design

**Status:** DESIGN ONLY — no checker implementation or build configuration change  
**Baseline:** accepted Stage 6 modular-monolith direction and actual Stage 4 source layout

## Purpose

Turn the agreed module boundaries into deterministic checks that can prevent architectural drift without introducing a new dependency or a heavyweight architecture framework.

## Intended dependency model

    src/main.ts
      -> src/app/**

    src/app/**
      -> src/application/** (use cases/contracts)
      -> src/features/**
      -> src/platform/obsidian/** (concrete adapters, Composition Root only)
      -> src/core/**

    src/ui/**
      -> src/application/** public UI-facing contracts
      -> src/core/** public types
      -> Obsidian UI host APIs only through approved UI/platform boundary

    src/features/**
      -> src/application/** and src/core/**

    src/application/**
      -> src/core/** and typed ports
      -> never concrete platform adapters

    src/platform/obsidian/**
      -> src/application/** ports and src/core/**
      -> never UI or feature implementations

    src/core/**
      -> src/core/** only; no Obsidian, DOM, UI, Vault, filesystem or platform imports

The exact folder/API layout must follow the actual code and accepted Stage 6 contracts; do not create empty layers solely to match this diagram.

## Rules to enforce

| Rule | Enforcement | Failure example |
|---|---|---|
| R-01 Core purity | Reject imports from obsidian, DOM/browser globals as runtime dependencies, src/ui, src/platform, src/features, src/application outside core | src/core/x.ts imports Plugin or HTMLElement |
| R-02 Dependency direction | Resolve each relative import and validate source-layer → target-layer allowlist | src/features/catalog imports a concrete Obsidian adapter |
| R-03 Composition Root ownership | Only the Composition Root may instantiate/select concrete repository and platform adapters | UI creates an adapter directly |
| R-04 UI boundary | UI calls application use cases/contracts; it does not call repositories or storage APIs directly | Button handler calls saveData |
| R-05 Palette/Background type separation | Enforce typed IDs/refs and separate repositories/use cases; shared render contracts are allowed only at explicit shared boundaries | Palette ID passed to Background command/repository |
| R-06 No reverse imports | Core/application/platform must not import UI modules | Platform adapter imports a component |
| R-07 No production dependency on spikes | Production entry, app, core, features and platform must not import src/spikes/** | src/main.ts imports the G-04 spike |
| R-08 Lifecycle ownership | UI/adapter event handlers must use Obsidian Component lifecycle registration or an explicit disposer owned by the view | Untracked global listener survives view close |
| R-09 No storage leakage into Stage 6 UI | Stage 6 UI does not directly call Plugin.loadData / Plugin.saveData; persistent adapter remains Stage 7-gated | Editor persists by writing plugin data directly |
| R-10 Android-safe platform boundary | No Node.js, Electron or filesystem imports in Android-executed modules | Core/UI imports node:fs |

## Implementation approach

- Prefer a small in-repository Node script using the already installed TypeScript compiler API to parse import declarations and resolve relative module paths.
- If the compiler API proves too heavy for a simple check, use a small deterministic source scanner with a documented parser limitation; do not add a package just for architecture checks.
- Store the allowlist as explicit layer rules in one testable module.
- Report source file, import specifier, resolved target and violated rule ID.
- Fail CI for forbidden dependencies; do not silently auto-rewrite imports.
- Add focused fixtures for allowed and forbidden edges.
- Detect cycles in the resolved application/module graph where they violate the documented DAG.
- Keep this checker separate from runtime behavior and user data.

## Validation strategy

1. Unit-test rule evaluation with synthetic import graphs.
2. Run against the current repository and review every finding before enabling as a hard CI gate.
3. Add a baseline only for explicitly accepted legacy edges; never blanket-ignore a directory.
4. Enable CI failure after the baseline is reviewed.
5. Re-run after module moves or new feature boundaries.

## Non-goals

- No dependency installation.
- No build/tsconfig/eslint/workflow edits in this Wave 0 design task.
- No generic plugin architecture, service locator or heavy DI.
- No enforcement of unaccepted folder names.
- No changes to Semantic IDs, Action IDs, schemas or ADR-002.
- No parser, CM6 semantic decorations, ::: syntax, Light/Dark variants, table cell backgrounds or decorative Callouts.
