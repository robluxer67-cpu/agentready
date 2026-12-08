# agentready

**One command that writes tailored instructions for every AI coding agent in your repo.**

`agentready` scans a project, detects the real stack, package manager and commands, and writes the files that Claude Code, Cursor, Codex and GitHub Copilot read automatically, filled in from your actual setup instead of copied from a template:

```text
$ python3 agentready.py --claude-settings
agentready 1.0.0: taxonomy
  stack: TypeScript · Next.js · Prisma, Tailwind CSS, Zod, ESLint, Prettier, Stripe, NextAuth
  package manager: pnpm
  wrote AGENTS.md                         ← Codex, Cursor, Copilot, Claude Code
  wrote CLAUDE.md                         ← imports AGENTS.md, never drifts
  wrote .cursor/rules/project.mdc         ← always-applied Cursor rule
  wrote .github/copilot-instructions.md
  wrote .claude/settings.json             ← allows your checks, blocks .env / push / rm -rf
```

## See real output

These were generated, unedited, from public open-source repositories:

| Repo | Stack detected | Output |
|---|---|---|
| shadcn-ui/taxonomy | Next.js · pnpm · Prisma · Tailwind · Zod | [AGENTS.md](examples/nextjs-taxonomy.AGENTS.md) |
| fastapi/full-stack-fastapi-template (backend) | FastAPI · uv · Alembic · pytest · Ruff · mypy | [AGENTS.md](examples/fastapi-full-stack-template-backend.AGENTS.md) |
| fastapi/full-stack-fastapi-template (frontend) | React · Vite · bun · TanStack Query · Playwright · Biome | [AGENTS.md](examples/react-vite-full-stack-template-frontend.AGENTS.md) |
| gothinkster/golang-gin-realworld-example-app | Go · Gin · GORM · golangci-lint | [AGENTS.md](examples/go-gin-realworld.AGENTS.md) |
| flutter/samples (compass_app) | Flutter · Provider · go_router · freezed | [AGENTS.md](examples/flutter-compass-app.AGENTS.md) |

Each file has the exact install / dev / build / test / **single-test** / lint / type-check commands, a folder map, stack-specific conventions, project facts (migrations, pinned versions, hooks), a working loop, hard boundaries and a definition of done.

## What it detects

- **Ecosystems:** JavaScript/TypeScript, Python, Go, Rust, Ruby, PHP, Java/Kotlin, C#/F#, Dart/Flutter
- **Package managers:** npm, pnpm, yarn, bun, uv, poetry, pipenv, pip, cargo, go modules, bundler, composer, Maven, Gradle, NuGet, pub (including lockfiles at a monorepo root)
- **Frameworks:** Next.js, React, React Native, Expo, Vue, Nuxt, SvelteKit, Astro, Remix, Angular, Express, Fastify, NestJS, Hono, Electron, Django, FastAPI, Flask, Gin, Echo, Fiber, chi, Axum, Actix, Tauri, Rails, Laravel, Symfony, Spring Boot, Android, ASP.NET Core, Flutter
- **Tooling:** Prisma, Drizzle, Alembic, EF Core, Tailwind, Zod, Vitest, Jest, Playwright, pytest, Ruff, mypy, ESLint, Biome, Prettier, golangci-lint, Clippy, RuboCop, PHPStan and more
- **Project facts:** monorepos, CI workflows, pinned runtime versions, `.env.example`, pre-commit/Husky hooks, ESM vs CommonJS, migration workflows

## Also included: 6 Claude Code slash commands

`/plan` · `/review` · `/tdd` · `/fix-ci` · `/explain` · `/ship-check`. Each one reads your AGENTS.md, so it uses your project's real commands.

## Details

- One Python file, **zero dependencies**, Python 3.8+
- Runs locally and makes **no network requests**
- **Never overwrites** existing files (writes `*.agentready` suggestions instead) unless you pass `--force`
- `--dry-run` to preview, `--print-detect` to see what was detected

## Get it

**[Get agentready: $7 one-time](https://checkout.dodopayments.com/buy/pdt_0NtdOW3OZx5Jj00vvqyZr?quantity=1)**: instant download, unlimited personal, work and client projects, free updates.

Questions or a stack that isn't detected? Open an issue in this repo.
