# TypeScript Monorepo Architecture, Biome & Build Tooling Handbook

TypeScript Monorepo Architecture, Biome & Build Tooling Handbook — curated by Orange Legislator (@OrangeLegislator) covering typescript, biome, webpack, nodejs.

- **Repository**: `OrangeLegislator/ts-monorepo-handbook`
- **Skills**: 9 domain-native Agent Skills
- **Stacks**: Biome / Unified `biome.json`, Strict Lint Rules, Deterministic Formatting & `biome ci` Gates (1), Node.js 22 LTS / node:http, AsyncLocalStorage, Timeout Tuning & SIGTERM Drain (1), Python `unittest` / Contract-Driven, Deterministic & Boundary Testing (1), React 19 / TypeScript, Concurrent Transitions, Reducer State & Abortable Effects (1), TypeScript / Bun Runtime (`Bun.serve` & `bun:sqlite`) (1), TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions (1), Vercel Platform / `@vercel/functions`, Fluid Compute, CDN Cache Headers & HMAC Webhooks (1), Webpack 5 / Deterministic `contenthash`, Persistent Filesystem Cache, `splitChunks` & Asset Modules (1), tRPC v11 / `initTRPC`, Zod Input/Output Schemas, Auth Middleware, SuperJSON & `createCallerFactory` (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add OrangeLegislator/ts-monorepo-handbook
```

List available skills or install specific skills selectively:

```bash
npx skills add OrangeLegislator/ts-monorepo-handbook --list
npx skills add OrangeLegislator/ts-monorepo-handbook --skill typescript
npx skills add OrangeLegislator/ts-monorepo-handbook --skill typescript --skill biome
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`typescript`](./skills/typescript/SKILL.md) | TypeScript | Core Web Languages | TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill typescript` |
| 2 | [`biome`](./skills/biome/SKILL.md) | Biome | Web Runtime & Build Tools | Biome / Unified `biome.json`, Strict Lint Rules, Deterministic Formatting & `biome ci` Gates | [`check-biome.mjs`](./skills/biome/scripts/check-biome.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill biome` |
| 3 | [`webpack`](./skills/webpack/SKILL.md) | Webpack | Web Runtime & Build Tools | Webpack 5 / Deterministic `contenthash`, Persistent Filesystem Cache, `splitChunks` & Asset Modules | [`check-webpack.mjs`](./skills/webpack/scripts/check-webpack.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill webpack` |
| 4 | [`nodejs`](./skills/nodejs/SKILL.md) | Node.js | JavaScript & TypeScript Server Runtimes | Node.js 22 LTS / node:http, AsyncLocalStorage, Timeout Tuning & SIGTERM Drain | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill nodejs` |
| 5 | [`bun`](./skills/bun/SKILL.md) | Bun | JS TS Server Runtimes | TypeScript / Bun Runtime (`Bun.serve` & `bun:sqlite`) | [`check-bun.mjs`](./skills/bun/scripts/check-bun.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill bun` |
| 6 | [`testing`](./skills/testing/SKILL.md) | Testing | Software Architecture & Quality | Python `unittest` / Contract-Driven, Deterministic & Boundary Testing | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill testing` |
| 7 | [`trpc`](./skills/trpc/SKILL.md) | tRPC | Full-Stack TypeScript Web | tRPC v11 / `initTRPC`, Zod Input/Output Schemas, Auth Middleware, SuperJSON & `createCallerFactory` | [`check-trpc.mjs`](./skills/trpc/scripts/check-trpc.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill trpc` |
| 8 | [`react`](./skills/react/SKILL.md) | React | Frontend Frameworks | React 19 / TypeScript, Concurrent Transitions, Reducer State & Abortable Effects | [`check-react.mjs`](./skills/react/scripts/check-react.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill react` |
| 9 | [`vercel`](./skills/vercel/SKILL.md) | Vercel | Frontend Hosting & Platforms | Vercel Platform / `@vercel/functions`, Fluid Compute, CDN Cache Headers & HMAC Webhooks | [`check-vercel.mjs`](./skills/vercel/scripts/check-vercel.mjs) | `npx skills add OrangeLegislator/ts-monorepo-handbook --skill vercel` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`typescript`](./skills/typescript/SKILL.md) | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`), branded domain IDs, discriminated `Result` types, and exhaustive switches. | [Architecture](./skills/typescript/references/architecture-rules.md) · [Checklist](./skills/typescript/references/verification-checklist.md) |
| [`biome`](./skills/biome/SKILL.md) | Production Biome configuration unifying ultra-fast Rust linting, deterministic formatting, import sorting, accessibility checks, and fail-closed `biome ci` repository quality gates. | [Architecture](./skills/biome/references/architecture-rules.md) · [Checklist](./skills/biome/references/verification-checklist.md) |
| [`webpack`](./skills/webpack/SKILL.md) | Production Webpack 5 bundling architecture featuring deterministic module IDs, single runtime chunks, persistent filesystem caching, strict asset size budgets, and native Asset Modules. | [Architecture](./skills/webpack/references/architecture-rules.md) · [Checklist](./skills/webpack/references/verification-checklist.md) |
| [`nodejs`](./skills/nodejs/SKILL.md) | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLocalStorage correlation IDs, bounded body streaming, and zero-drop SIGTERM draining. | [Architecture](./skills/nodejs/references/architecture-rules.md) · [Checklist](./skills/nodejs/references/verification-checklist.md) |
| [`bun`](./skills/bun/SKILL.md) | Production Bun server runtime patterns covering native `Bun.serve` request bounds, WAL-mode `bun:sqlite` prepared statements, `bunfig.toml` pinning, and graceful signal teardown. | [Architecture](./skills/bun/references/architecture-rules.md) · [Checklist](./skills/bun/references/verification-checklist.md) |
| [`testing`](./skills/testing/SKILL.md) | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, boundary and invariant assertions, fast hermetic unit suites, and flake-free integration tests. | [Architecture](./skills/testing/references/architecture-rules.md) · [Checklist](./skills/testing/references/verification-checklist.md) |
| [`trpc`](./skills/trpc/SKILL.md) | Production tRPC v11 API engineering with end-to-end TypeScript inference, strict Zod input/output schemas, reusable authentication middleware, `superjson` serialization, and typed server-side caller testing. | [Architecture](./skills/trpc/references/architecture-rules.md) · [Checklist](./skills/trpc/references/verification-checklist.md) |
| [`react`](./skills/react/SKILL.md) | Production React 19 component engineering using concurrent transitions, deferred filter values, discriminated reducer state, abort-safe data effects, ref-as-prop composition, and accessible live regions. | [Architecture](./skills/react/references/architecture-rules.md) · [Checklist](./skills/react/references/verification-checklist.md) |
| [`vercel`](./skills/vercel/SKILL.md) | Production Vercel deployment architecture covering `@vercel/functions` background `waitUntil` tasks, explicit `Vercel-CDN-Cache-Control` policies, regional function timeouts, and signed webhook handlers. | [Architecture](./skills/vercel/references/architecture-rules.md) · [Checklist](./skills/vercel/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
ts-monorepo-handbook/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── typescript/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-typescript.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/typescript/scripts/check-typescript.mjs
node skills/typescript/scripts/check-typescript.mjs --json --cwd .
node skills/typescript/scripts/check-typescript.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Orange Legislator. See [LICENSE](./LICENSE).
