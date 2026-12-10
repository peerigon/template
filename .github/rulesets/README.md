# Ruleset blueprints

The JSON files in this folder are **blueprints** for [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets-for-a-repository/about-rulesets). They are **not** applied automatically just because they live in the repository.

GitHub does **not** read ruleset definitions from files under `.github/rulesets/` (or anywhere else in the repo). Rulesets only take effect after you create or import them in **Repository settings → Rules → Rulesets** (or via organization rulesets and the API).

## Layers and levels

Each file is one **layer**. GitHub enforces every active ruleset that targets a branch and applies the strictest combination, so a project picks a protection **level** by importing a set of layers. It never edits a file:

| Layer                         | Rules                                                                                                                                       | Basic | Standard | Strict |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | :---: | :------: | :----: |
| `protect-main-branch.json`    | pull request, the required `🧪 Test` check, no force-push or deletion                                                                       |   ✓   |    ✓     |   ✓    |
| `linear-history.json`         | linear history; repository admins bypass it in pull requests                                                                                |   ✓   |    ✓     |   ✓    |
| `require-signed-commits.json` | signed commits                                                                                                                              |       |    ✓     |   ✓    |
| `require-review.json`         | one approval, approval of the last push by someone else, resolved threads, stale reviews dismissed; Dependabot bypasses it in pull requests |       |          |   ✓    |

`linear-history.json` is a separate layer so that repository admins can bypass it for a template sync: every pull request squashes, except a sync, which lands as a merge commit so that the template's commits stay in the project's history and the next sync starts where this one ended ([`docs/agents/pull-template.md`](../../docs/agents/pull-template.md)). Notes:

- `allowed_merge_methods` cannot be bypassed, so every layer allows `merge` and `squash`; `required_linear_history` alone rejects merge commits.
- The bypass is silent. Admins squash every pull request but a template sync by convention.

`require-review.json` lets the Dependabot app (`actor_id` 29110) bypass the review in pull requests, so its updates still need the required checks but no human approval. The bypass applies to this ruleset only, so it cannot skip the checks in `protect-main-branch.json`. Enable **Allow auto-merge** in the repository settings (**Settings → General → Pull Requests**) so that Dependabot's pull requests can merge themselves once the checks pass. Without it, someone has to merge each one by hand.

Add `require_code_owner_review` if the project has a `CODEOWNERS` file.

The template repository itself never merges a sync, so it applies all four layers but drops the admin bypass of `linear-history.json`.

By hand: **Settings → Rules → Rulesets → New ruleset → Import a ruleset**, once per layer. Align the required status check with your actual CI before enabling enforcement.
