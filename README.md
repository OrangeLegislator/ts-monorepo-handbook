# Ts Monorepo Handbook

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-OrangeLegislator%2Fts-monorepo-handbook-0A66C2?logo=github)](https://skills.sh/OrangeLegislator/ts-monorepo-handbook)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/OrangeLegislator/ts-monorepo-handbook)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/OrangeLegislator/ts-monorepo-handbook)

Production-ready AI coding agent skills for **Ts Monorepo Handbook** (`typescript`, `biome`, `webpack`, `nodejs`, `bun`, `testing`, `trpc`, `react`, `vercel`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add OrangeLegislator/ts-monorepo-handbook@typescript -y && node .agents/skills/typescript/scripts/check-typescript.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add OrangeLegislator/ts-monorepo-handbook -y && node .agents/skills/typescript/scripts/check-typescript.mjs --json
npx -y skills add OrangeLegislator/ts-monorepo-handbook --skill typescript --skill biome -y && node .agents/skills/typescript/scripts/check-typescript.mjs --json
```

## Included Skills (9)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@typescript -y && node .agents/skills/typescript/scripts/check-typescript.mjs --json` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |
| 2 | **[`biome`](./skills/biome/SKILL.md)** | Web Runtime & Build Tools | [`check-biome.mjs`](./skills/biome/scripts/check-biome.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@biome -y && node .agents/skills/biome/scripts/check-biome.mjs --json` | Production Biome configuration unifying ultra-fast Rust linting, deterministic formatting, import sorting, accessib... |
| 3 | **[`webpack`](./skills/webpack/SKILL.md)** | Web Runtime & Build Tools | [`check-webpack.mjs`](./skills/webpack/scripts/check-webpack.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@webpack -y && node .agents/skills/webpack/scripts/check-webpack.mjs --json` | Production Webpack 5 bundling architecture featuring deterministic module IDs, single runtime chunks, persistent fi... |
| 4 | **[`nodejs`](./skills/nodejs/SKILL.md)** | JavaScript & TypeScript Server Runtimes | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@nodejs -y && node .agents/skills/nodejs/scripts/check-nodejs.mjs --json` | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLoca... |
| 5 | **[`bun`](./skills/bun/SKILL.md)** | JS TS Server Runtimes | [`check-bun.mjs`](./skills/bun/scripts/check-bun.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@bun -y && node .agents/skills/bun/scripts/check-bun.mjs --json` | Production Bun server runtime patterns covering native `Bun.serve` request bounds, WAL-mode `bun:sqlite` prepared s... |
| 6 | **[`testing`](./skills/testing/SKILL.md)** | Software Architecture & Quality | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@testing -y && node .agents/skills/testing/scripts/check-testing.mjs --json` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 7 | **[`trpc`](./skills/trpc/SKILL.md)** | Full-Stack TypeScript Web | [`check-trpc.mjs`](./skills/trpc/scripts/check-trpc.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@trpc -y && node .agents/skills/trpc/scripts/check-trpc.mjs --json` | Production tRPC v11 API engineering with end-to-end TypeScript inference, strict Zod input/output schemas, reusable... |
| 8 | **[`react`](./skills/react/SKILL.md)** | Frontend Frameworks | [`check-react.mjs`](./skills/react/scripts/check-react.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@react -y && node .agents/skills/react/scripts/check-react.mjs --json` | Production React 19 component engineering using concurrent transitions, deferred filter values, discriminated reduc... |
| 9 | **[`vercel`](./skills/vercel/SKILL.md)** | Frontend Hosting & Platforms | [`check-vercel.mjs`](./skills/vercel/scripts/check-vercel.mjs) | `npx -y skills add OrangeLegislator/ts-monorepo-handbook@vercel -y && node .agents/skills/vercel/scripts/check-vercel.mjs --json` | Production Vercel deployment architecture covering `@vercel/functions` background `waitUntil` tasks, explicit `Verc... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/typescript/scripts/check-typescript.mjs --json
node skills/typescript/scripts/check-typescript.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
