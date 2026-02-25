# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

`@ant-design/agentic-ui` is a React component library for AI agent UIs, built on Ant Design 5 + Slate.js. It is a single-package repo (no monorepo tooling). There are no backend services, databases, or Docker dependencies.

### Key commands

All commands are defined in `package.json`. Reference that file for the full list.

| Task | Command |
|---|---|
| Install deps | `pnpm install` |
| Dev server (Dumi docs) | `pnpm run dev` (serves on `localhost:8000`) |
| Lint | `pnpm run lint` (runs both `lint:es` and `lint:css`) |
| Unit tests | `pnpm run test` (vitest, excludes e2e) |
| E2E tests | `pnpm run test:e2e` (Playwright, requires `npx playwright install chromium` first) |
| Library build | `pnpm run build` (father → ESM to `dist/`) |
| Docs build | `pnpm run docs:build` |
| Type check | `pnpm run tsc` |

### Gotchas

- **pnpm v10 build scripts**: pnpm 10.x blocks postinstall scripts by default. An `.npmrc` with `onlyBuiltDependencies=*` is needed so `esbuild`, `@swc/core`, and `less` native binaries install correctly. Without this, `father build` and `dumi dev` will fail.
- **Unit tests are slow**: The full test suite (7800+ tests) takes ~5 minutes. Consider running specific test files with `pnpm vitest run <path>` during development.
- **Pre-commit hook** (`.husky/pre-commit`) runs `npm run lint`. This works because pnpm supports `npm run` as a fallback.
- **Git submodules** (`.gitmodules` references `pro-components`, `ant-design`, `umi`): these are optional upstream references and are **not** needed for build/test.
