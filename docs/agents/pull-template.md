# Pull updates from the template

A template commit was written for the template, not for this project. Some apply unchanged, some need adapting to what this project became, some do not apply at all, and some need a human to act outside the repository. So the sync is a **triage** of every template commit since the last sync, not a blind merge.

A sync lands as a **merge commit**, never squashed. The template's commits then stay in this project's history and `git merge-base` moves with every sync. Every other pull request is squashed. `linear-history.json` in `.github/rulesets/` enforces that, and repository admins bypass it to merge a sync.

## Steps

1. **Fetch and read the current playbook.** Why: this file changes with the template, and the copy in this repository is the one from the last sync.

   ```bash
   git fetch template
   git show template/main:docs/agents/pull-template.md
   ```

   Done when you are following the `template/main` version. If it differs from this file, drop this one and continue with that one from step 2.

2. **Find the last sync.** Start from an up-to-date `main` with a clean working tree, on a new branch:

   ```bash
   git switch -c chore/merge-template
   base=$(git merge-base HEAD template/main)
   ```

   `base` is right when the project's last template pull was a merge commit, or when it never pulled before. If `git log --merges --oneline "$base"..HEAD` prints nothing but `git log --no-merges --oneline -i --grep=template "$base"..HEAD` lists squashed pulls, or if there is no merge base at all, ask the user which template commit the project last took in, proposing the last one dated before the most recent squashed pull. Record it as merged, without changing a file:

   ```bash
   git merge -s ours --allow-unrelated-histories -m "chore: record template sync baseline at <sha>" <sha>
   base=<sha>
   ```

   Done when `git log --oneline "$base"..template/main` lists the commits to triage. An empty list means there is nothing to pull.

3. **Triage every commit.** Read each one in full, oldest first:

   ```bash
   git log --reverse --stat --format='%n=== %H%n%B' "$base"..template/main
   ```

   Its [Downstream fields](#downstream-fields) are addressed to this project; a commit whose `Downstream-Applies-If` does not hold here gets the verdict **skip**, and its other Downstream lines do not apply. Commits older than the convention are listed under [Commits before Downstream fields](#commits-before-downstream-fields). The rest of the message describes the template change, and its other manual steps are addressed to the template maintainers: carry one over only when the same step applies here. Judge each commit against this project as it is now: the files it kept, renamed or deleted, its protection level, and its own changes to the same files.

   Give every commit one verdict:
   - **apply**: take the diff as it is.
   - **adapt**: take the change, reshaped for this project. Name what changes.
   - **skip**: undo the change after the merge. Name the reason in terms of this project.

   Dependency bumps (`chore(deps…): …`) form a single row with the verdict **apply**. Where they conflict with this project's own updates, keep the higher version.

   Independently, collect every **manual step**: each `Downstream-Manual` that applies, plus anything outside the repository the diff implies (a new secret or variable, a GitHub App, a ruleset re-import, a changed required check).

   Done when every commit in the range has a verdict and a reason, in a table with one row per commit. Show it to the user. If any verdict is **adapt** or **skip**, wait for their confirmation before step 4.

4. **Merge.**

   ```bash
   git merge --no-ff template/main
   ```

   - **package-lock.json**: take this project's side (`git checkout --ours package-lock.json && git add package-lock.json`). Step 6 regenerates it, so it is never merged by hand.
   - **Other conflicts**: resolve each by reading both sides against the intent of the commits that touched it (`git log "$base"..template/main -- <file>`). Keep the project's code and take the template's change on top of it; see [Project-specific files](#project-specific-files). A file this project deleted stays deleted (`git rm` it).

   Done when the merge commit exists and `git status` is clean.

5. **Skip and adapt**, one commit per template commit, so that the history shows each decision:
   - **skip**: `git revert --no-edit <sha>`, then `git commit --amend -m "$(git log -1 --format=%B)" -m "<reason>"` to add the reason to the message without opening an editor.
   - **adapt**: make the change, and commit it as `chore: adapt <short sha> to this project` with what changed and why. A `Downstream-Action` goes into the same commit.

   Done when every **skip** and **adapt** row has its commit.

6. **Verify.** Run `npm install` to update the lockfile, then `npm test`. Commit the regenerated `package-lock.json`. Done when all of them pass and `git status` is clean.

7. **Write the pull request description** to `$(git rev-parse --git-dir)/template-sync-pr.md`, so that it survives the session. The merge commit takes it as its body. It contains:
   - one paragraph summarising what the sync brings in
   - the triage table from step 3, with its final verdicts
   - a **Manual steps** checklist, each item saying whether it must happen before or after the merge

   Use `chore: merge template updates` as the title.

8. **Hand over.** Push and open the pull request only once the user has reviewed the branch. End the turn with the manual steps checklist and with how to merge: a repository admin chooses **Create a merge commit**, which bypasses "Linear history". A squash merge would throw the template's commits away, and the next sync would start from the old base again. The merge button offers no merge commit if any of these fails:

   ```bash
   gh api "repos/{owner}/{repo}" --jq .allow_merge_commit   # true
   gh api "repos/{owner}/{repo}/rulesets" --jq '[.[].name]'   # lists "Linear history"
   gh api "repos/{owner}/{repo}/rules/branches/main" \
     --jq '[.[] | select(.type == "pull_request") | (.parameters.allowed_merge_methods // ["merge"]) | index("merge") != null] | all'   # true
   ```

   The last one catches a ruleset that still allows only squash: `allowed_merge_methods` cannot be bypassed. Then add "re-import the ruleset layers from this branch (`.github/rulesets/README.md`)" to the checklist, before the merge. It has to be this branch, because `main` still has the old ruleset blueprints. From the command line, an admin merges with `gh pr merge --merge`.

## Downstream fields

Lines in a template pull request description that tell a fork how to take the change in. The template squash-merges, so the description becomes the commit message. They go in one paragraph at the very end of the description, after any attribution line, one field per line, and each field may repeat. For the fields to reach the commit, the repository's squash merge message must be the pull request body (`squash_merge_commit_message` is `PR_BODY`). They are plain lines, not git trailers: GitHub appends `Co-authored-by` after them, which hides them from `git interpret-trailers`.

```text
Downstream-Applies-If: the project has its own required status checks
Downstream-Action: add the project's check names to .github/rulesets/protect-main-branch.json
Downstream-Manual: after merging, re-import .github/rulesets/protect-main-branch.json (.github/rulesets/README.md)
```

- `Downstream-Applies-If`: the condition under which a fork takes the change. Leave it out when every fork does.
- `Downstream-Action`: what the fork's agent does beyond taking the diff.
- `Downstream-Manual`: what a human does outside the repository, and whether before or after merging.

A template pull request with no Downstream fields asserts that every fork takes the diff unchanged and needs no manual step.

## Commits before Downstream fields

The template's pull requests only carry Downstream fields from this playbook onwards. The manual step of the earlier ones:

- **[peerigon/template#150](https://github.com/peerigon/template/pull/150)** (layered rulesets): the single branch ruleset is split into stackable layers, and "Protect main branch" no longer requires signed commits. Ask the user for the protection level and re-import the layers (`.github/rulesets/README.md`); enable "Allow auto-merge" if the project uses Dependabot.

## Project-specific files

- **package.json**: keep the project's identity, dependencies and scripts, and take the template's version bumps and new scripts.
- **README.md**: keep the project's documentation. Add only what documents a command or behaviour the sync brings in.
- **AGENTS.md**: keep the project's instructions and take the template's changes to the shared sections.
- **src/**: keep the project's code and apply the template's change to it.
