# AGENTS.md: mastodon

Notes for AI coding agents working on this repo. Keep it short and keep it true. If an agent gets the same thing wrong twice, add a line here.

## Project

Mastodon is a free, open-source social network server based on ActivityPub where users can follow friends and discover new ones.

- **Stack:** Ruby, TypeScript · Ruby on Rails, React Router, React, Vite · RuboCop, Redux Toolkit, Vitest, Testing Library, ESLint, Storybook
- **Package managers:** bundler for the backend, yarn for front-end assets. Use each for its own dependencies only.
- **Monorepo:** workspaces. Run commands from the right package, and scope changes to it.
- **CI:** GitHub Actions (`build-push-pr.yml`, `check-i18n.yml`, `format-check.yml`, `lint-css.yml`, `lint-js.yml`, `lint-ruby.yml` and 15 more). Changes must pass CI.

## Commands

Run these as written. Don't swap in other tools or guess at flags.

```bash
# Install dependencies
./bin/setup
# Run locally
bin/rails server
# Run all tests
bundle exec rspec
# Lint
bundle exec rubocop
# Run a single test
bundle exec rspec spec/path/to/file_spec.rb:LINE
# JavaScript/TypeScript part: run locally
yarn dev
# JavaScript/TypeScript part: run all tests
yarn test
# JavaScript/TypeScript part: lint
yarn lint
# JavaScript/TypeScript part: format
yarn format
# JavaScript/TypeScript part: type-check
yarn typecheck
# JavaScript/TypeScript part: run a single test
yarn vitest run path/to/file.test.ts
```

Before saying a task is done, run: `bundle exec rubocop` → `bundle exec rspec`.
If you changed JavaScript/TypeScript code, also run: `yarn typecheck` → `yarn lint` → `yarn test`.

## Layout

- `.github/`: CI workflows and GitHub config
- `app/`: application code / routes
- `chart/`
- `config/`: configuration
- `db/`: database code
- `docs/`: documentation
- `lib/`: shared library code
- `public/`: static assets served as-is
- `spec/`: tests
- `streaming/`

## Conventions

- Keep methods short and intention-revealing; follow the style of the surrounding code.
- Keep `strict` TypeScript clean: no `any`, no `@ts-ignore`; use `unknown` plus narrowing, or fix the type.
- Prefer type inference for locals; annotate exported function signatures and public APIs.
- Model variants with discriminated unions instead of optional-field soup.
- Follow Rails conventions (fat models/thin controllers or the project's service objects); use strong params.
- Avoid N+1 queries with `includes`; add DB indexes alongside new foreign keys.
- Function components and hooks only. Keep components small; lift state only as far as needed.
- Do not use `useEffect` to derive state from props or other state; compute it during render.
- Every list item needs a stable `key` (never the array index when items can reorder).
- Code must pass `bundle exec rubocop`; follow its configuration rather than personal style.
- Match the existing code style, naming and file structure; when in doubt, copy the nearest similar file.
- Keep functions small and names descriptive; comment *why*, not *what*.

## Project facts

- Schema changes go through `bin/rails generate migration`; run `bin/rails db:migrate` and commit `db/schema.rb`.
- Node version is pinned to `26.14` (see .nvmrc/.node-version).
- Supported Node range: `>=24`.
- Local services are defined in Docker Compose (`docker compose up -d`).
- Husky git hooks run on commit; do not bypass them with `--no-verify`.
- Follow .editorconfig for indentation and line endings.
- `db/schema.rb` says in its header that it's generated. Don't edit it by hand; change the source and regenerate.

## How to work

1. Before editing, read the relevant files and any nearby tests; restate the goal in one sentence.
2. For anything larger than a small fix, write a short plan (files to touch, approach, risks) before coding.
3. Make the smallest change that solves the problem, matching the surrounding style and patterns.
4. Add or update tests for behaviour you change. Bug fixes start with a failing test when practical.
5. Run the checks listed under **Commands** and fix what fails before reporting back.
6. Finish with a brief summary: what changed, why, how it was verified, and anything left undone.
7. If requirements are ambiguous or a change would be large or risky, stop and ask instead of guessing.

## Boundaries

- Never commit secrets or tokens, and never print secret values in logs or output. `.env.development` is tracked in git, so keep only non-secret settings there; real secrets go in a file git ignores.
- Do not edit lockfiles by hand; change dependencies only through the package manager, and ask before adding new dependencies.
- Do not modify generated files, vendored code or build output; change the source and regenerate.
- Do not run destructive commands (`rm -rf`, `git reset --hard`, `git push --force`, dropping databases) without explicit approval.
- Do not push, merge, deploy or publish anything unless explicitly asked.
- Do not weaken tests, lint rules or type checks to make a change pass. Fix the code, or stop and explain.
- Do not make unrelated refactors or formatting sweeps in the same change.

## Definition of done

- [ ] The change does what was asked, and nothing unrelated.
- [ ] Tests cover the new or changed behaviour.
- [ ] `bundle exec rubocop`, `bundle exec rspec` pass.
- [ ] No secrets, debug logging or commented-out code left behind.
- [ ] Summary written: what, why, how verified, follow-ups.

<!-- Generated by agentready 1.7.0. It's your file now, so edit it however you like. -->
