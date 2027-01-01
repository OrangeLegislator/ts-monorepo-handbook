# ts-monorepo-handbook — Workspace Agent Instructions

## Step 1 — Mandatory Workspace Baseline Check

Before generating, editing, or reviewing code in this workspace, run the bundled baseline verification script:

```console
node skills/typescript/scripts/check-typescript.mjs --json
```

If installed via `npx skills add OrangeLegislator/ts-monorepo-handbook`, run:

```console
node .agents/skills/typescript/scripts/check-typescript.mjs --json
```
