# agentready

AI coding agents do better work when they know how your project actually runs: which package manager it uses, how to run a single test, which linter has to pass. Most of them don't know that, so they guess. agentready reads your repo and writes it down for them.

[![A 26-second demo: an AI agent guesses the wrong commands, then agentready writes AGENTS.md with the real ones](demo.gif)](https://getagentready.netlify.app/agentready-ad.mp4)

It's one Python file. Run it in your project folder and it looks through your `package.json`, `pyproject.toml`, `Makefile`, CI config and the rest, then writes:

- `AGENTS.md`, which Codex, Cursor, Copilot and Claude Code all read
- `CLAUDE.md`, which imports `AGENTS.md` so the two never drift apart
- `.cursor/rules/project.mdc` for Cursor
- `.github/copilot-instructions.md` for Copilot
- `.claude/settings.json` if you ask for it. This lets Claude Code run your checks without asking every time and keeps it away from `.env` files, force pushes and `rm -rf`.

It also checks whether the repo already breaks the rules it's about to write, because an agent copies what the code does, not what the file says. If your scripts skip git hooks, a generated file was edited by hand, a `.env` file is committed, `dist/` is checked in, or `package-lock.json` no longer matches `package.json`, it adjusts the wording and tells you about it.

Here's what a run looks like on a Next.js app:

```text
$ python3 agentready.py --claude-settings
agentready 1.7.2: taxonomy
  stack: TypeScript · Next.js · Prisma, Tailwind CSS, Zod, ESLint, Prettier, Stripe, NextAuth
  package manager: pnpm
  wrote AGENTS.md
  wrote CLAUDE.md
  wrote .cursor/rules/project.mdc
  wrote .github/copilot-instructions.md
  wrote .claude/settings.json
```

## Examples

These are real files it wrote for public repos. Nothing has been edited, so you're seeing exactly what you'd get. Open the one closest to your stack.

| Repo | What kind of project | Output |
|---|---|---|
| shadcn-ui/taxonomy | Next.js app with Prisma and Tailwind | [AGENTS.md](examples/nextjs-taxonomy.AGENTS.md) |
| fastapi/full-stack-fastapi-template (backend) | FastAPI with uv, Alembic, pytest and mypy | [AGENTS.md](examples/fastapi-full-stack-template-backend.AGENTS.md) |
| fastapi/full-stack-fastapi-template (frontend) | React and Vite on bun, with Playwright and Biome | [AGENTS.md](examples/react-vite-full-stack-template-frontend.AGENTS.md) |
| mastodon/mastodon | Rails backend with a React front end | [AGENTS.md](examples/mastodon-rails-react.AGENTS.md) |
| laravel/laravel | Laravel app with Vite and Tailwind | [AGENTS.md](examples/laravel-app.AGENTS.md) |
| django/django | A large Python project with its own test runner | [AGENTS.md](examples/django.AGENTS.md) |
| gothinkster/golang-gin-realworld-example-app | Go API with Gin and GORM | [AGENTS.md](examples/go-gin-realworld.AGENTS.md) |
| flutter/samples (compass_app) | Flutter app with Provider, go_router and freezed | [AGENTS.md](examples/flutter-compass-app.AGENTS.md) |
| denoland/fresh | Deno workspace | [AGENTS.md](examples/deno-fresh.AGENTS.md) |
| immich-app/immich | One repo holding TypeScript, Python, Flutter and Rust projects | [AGENTS.md](examples/immich-polyglot-monorepo.AGENTS.md) |

Each file has the commands to install, run, build, test, lint and type-check, plus how to run just one test. It also has a short map of the folders, rules that fit the stack, things that are easy to get wrong (migrations, pinned versions, git hooks), what the agent shouldn't touch, and a checklist for when a task is finished.

## How it's tested

Before a release goes out, I run it against a pile of real open-source projects and check the results. These numbers are from version 1.7.2, on 21 December 2026:

- **324 public repos**, from small starter templates up to Django, kubectl, Home Assistant, Next.js, Rails, Grafana and the Swift, Zig and Haskell toolchains. The newest batches covered SvelteKit, Remix, Kotlin Multiplatform, Spring Boot, Hugo, pydantic-ai, OpenAI Codex, Vercel's AI SDK, Biome, Ruff and Excalidraw, and they found real gaps (Hugo sites read as Go code, `make typecheck`, `just clippy` and `lint:types` scripts ignored, a `format` script that only checks). Those are fixed in 1.7.2.
- **Compared with files written by maintainers.** 142 of those projects ship their own hand-written AGENTS.md or CLAUDE.md. Wherever both say how to do the same job (run the tests, lint, format and so on), agentready chose the same command 271 times out of 348. Most of the rest are judgement calls, like a project that wants you to test one module at a time or go through its own wrapper script.
- **12,100 folders scanned**, each one on both Python 3.8 and Python 3.13. Nothing crashed, and both versions gave exactly the same output.
- **606 projects and packages where every command was checked against the repo.** If the file says `pnpm test:unit`, that script has to exist in `package.json`. If it says `make lint`, the Makefile needs that target, and the same goes for `just` recipes and Taskfile tasks. Zero commands failed the check.
- **The new "repo already breaks this rule" warnings** have their own tests: 39 small repos built to trigger (or not trigger) each warning, 40 real file headers checked for what counts as a generated file, and 18 projects downloaded with their full commit history to make sure normal regeneration commits aren't flagged as hand edits.
- **22 deliberately messy repos**: npm's placeholder test script that always fails, a test script stuck in watch mode, two competing lockfiles, a plain HTML site, a folder of shell scripts, C with only a Makefile, notebooks, an empty folder. Each one has an expected result, and they all pass.
- **22 tests for awkward situations**: a broken `package.json`, folder names with spaces and accents, a folder it can't write to, symlink loops, a 10 MB README, and running it twice in a row.
- **Fast.** A typical repo takes about a twentieth of a second. The slowest, Apache Airflow, took under half a second.

Already have an AGENTS.md? The free, open-source [agentsmd-check](https://github.com/robluxer67-cpu/agentsmd-check) scores it and tells you which commands and folders in it no longer exist in your repo.

I'll update these numbers as I test more. If something in your repo trips it up, open an issue and I'll add a project like yours to the test set.

## What it knows about

- **Languages:** JavaScript/TypeScript, Python, Go, Rust, Ruby, PHP, Java/Kotlin, C#/F#, Dart/Flutter, Elixir, Deno, Swift, Zig, Haskell and C/C++ (Make, CMake, Meson and Autotools), plus basic support for shell scripts and plain HTML sites
- **Package managers:** npm, pnpm, yarn, bun, uv, poetry, pipenv, pip, hatch, cargo, go modules, bundler, composer, Maven, Gradle, NuGet, pub, mix, deno, Swift Package Manager, Cabal, Stack
- **Frameworks:** Next.js, React, React Native, Expo, Vue, Nuxt, SvelteKit, Astro, Remix, Angular, Express, Fastify, NestJS, Hono, Electron, Django, FastAPI, Flask, Gin, Echo, Fiber, chi, Axum, Actix, Tauri, Rails, Sinatra, Laravel, Symfony, Spring Boot, Android, ASP.NET Core, Flutter, Phoenix, Fresh, Vapor
- **Tools:** Prisma, Drizzle, Alembic, EF Core, Tailwind, Zod, Vitest, Jest, Playwright, pytest, Ruff, mypy, ESLint, Biome, Prettier, golangci-lint, Clippy, RuboCop, PHPStan, php-cs-fixer and more

It also picks up project scripts like `scripts/test` or `bin/setup`, `just` recipes, `composer` scripts, tox and nox setups, monorepos and workspaces, and repos that hold several separate projects. When a repo mixes two languages at the top level, like a Rails app with a React front end, each one gets its own set of commands.

## Six Claude Code commands come with it

`/plan`, `/review`, `/tdd`, `/fix-ci`, `/explain` and `/ship-check`. Each one reads your `AGENTS.md` first, so it uses your project's real commands.

## The details

- One Python file with no dependencies. Works on Python 3.8 and newer.
- Runs on your machine and doesn't connect to the internet.
- If you already have an `AGENTS.md` or `CLAUDE.md`, it leaves yours alone and writes its version next to it as `AGENTS.md.agentready` so you can compare. Use `--force` if you want it to overwrite.
- Use `--dry-run` to see the output without writing anything.

## Get it

**[agentready, $7 one time](https://checkout.dodopayments.com/buy/pdt_0NtdOW3OZx5Jj00vvqyZr?quantity=1&redirect_url=https%3A%2F%2Fgetagentready.netlify.app%2Fthanks.html).** You get the download right away and every update after that. Use it on personal, work and client projects.

More about it, including the refund policy and a contact form, at [getagentready.netlify.app](https://getagentready.netlify.app).

Questions, or a stack it doesn't handle well? Open an issue.
