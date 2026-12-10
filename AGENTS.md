# AGENTS.md

This file provides guidance to AI coding assistants when working with code in this repository.

**Important**: You **must** follow [these rules](./node_modules/@peerigon/configs/ai/rules.mdc) and its language-specific rules referenced in that file.

## Keeping This File Updated

When you make changes to the project that affect how AI agents should work with the codebase, update this file accordingly. This includes changes to:

- Overall folder structure
- Tech stack (frameworks, libraries, languages)
- npm scripts and development commands
- Testing approaches
- Build and deployment processes

**Important: Keep this file concise**. Only include information that is relevant for most or all development tasks. Omit specific implementation details that don't affect how agents interact with the codebase.

## Development Commands

This project uses npm scripts for all development tasks:

- **Test all**: `npm test` - Runs all tests in parallel (format, lint, types, unit)
- **Unit tests**: `npm run test:unit` - Run Vitest tests once
- **Watch tests**: `npm run vitest` - Run Vitest in watch mode
- **Lint**: `npm run test:lint` - ESLint with zero warnings allowed
- **Type check**: `npm run test:types` - TypeScript compiler check
- **Format check**: `npm run test:format` - Oxfmt format validation

**Important**: Use the typescript-lsp MCP (`getDiagnostics`, `getTypeAtPosition`, `getDefinition`, etc.) for type information
**Important**: Run individual tests with `npx vitest --run <file>` (a path or a name filter), never the whole suite while iterating.
**Important**: Use the eslint MCP to check for linting errors.

## Project Structure

- **Source**: `src/` - All source code and tests
- **Tests**: Co-located with source files using `.test.ts` suffix
- **Configuration**: Uses `@peerigon/configs` for shared TypeScript, ESLint, and Oxfmt configs

## Code Organization

- Functions are implemented in individual files in `src/`
- Each function has comprehensive unit tests using Vitest
- Uses ES module syntax throughout (`.ts` extensions in imports)
- **Environment variables**: Use `src/env.ts`; destructure at top-level module scope so missing vars fail immediately.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/) for all commit messages (e.g. `feat: ...`, `fix: ...`, `chore: ...`).

In `peerigon/template`, a pull request description ends with the [Downstream fields](./docs/agents/pull-template.md#downstream-fields) that tell forks how to take the change in. Put them last, after any attribution line: `Downstream-Applies-If` for the condition under which a fork takes the change, `Downstream-Action` for every step its agent takes beyond the diff, `Downstream-Manual` for every step a human takes outside the repository (for example re-importing a ruleset). Leave them out when every fork takes the diff unchanged. Only the template's own pull requests carry them; a project removes this paragraph.

## Template as a git remote

Configure the `template` remote so it can **only be fetched**, never pushed to:

```bash
git remote set-url --push template DISABLED
```

Verify with `git remote -v`: `template` should show a normal fetch URL and `DISABLED` (or empty) for push.

## Opening pull requests

Projects generated from this template usually have a `template` git remote pointing at `peerigon/template` (see "Template as a git remote" above) — whether the project is a literal **GitHub fork** (Option A) or an existing repo that merged the template in (Option B). Either way, `gh` sees a remote pointing at `peerigon/template` and both the web UI's compare page and a fresh `gh` checkout default a new pull request's base to that **upstream** repo. A PR opened that way targets the template, and checks that depend on the project's own repo (CODEOWNERS, rulesets) then fail against the wrong repository.

Run this once per clone of the project's repo:

```bash
gh repo set-default <owner>/<repo>
```

After that `gh pr create` targets the fork. The web UI keeps preselecting the upstream — always confirm the base is `<owner>/<repo>` before creating a PR there, or use `gh pr create --repo <owner>/<repo>`.

## Pulling Updates from Template

If the user is asking you to pull in updates from the template repository, run `git fetch template`, then follow `git show template/main:docs/agents/pull-template.md`, which is newer than this repository's copy. It triages every template commit and reads the Downstream fields of its description.
