# Git Workflow

Deployment branch names and delivery behavior follow [Deployment conventions](deployment.md). Keep those branches as pointers to runnable revisions, distinct from the repository's feature/integration/release branching model.

## Conventional Commits

All commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/) format:

```
type(scope): description
```

### Types
- `feat` — a new feature
- `fix` — a bug fix
- `refactor` — code change that neither fixes a bug nor adds a feature
- `perf` — code change that improves performance
- `style` — formatting or lint-only change with no behavior change
- `chore` — maintenance tasks, dependency updates, config changes
- `docs` — documentation only changes
- `test` — adding or updating tests
- `build` — changes to the build system or dependencies
- `ci` — changes to CI configuration
- `revert` — reverts a previous commit

### Rules
- **Scope** is optional but encouraged (e.g., `feat(parser): accept trailing commas`)
- **Description** is lowercase, imperative mood, no trailing period
- Keep the first line under 72 characters
- Use the body for additional context when the description alone isn't enough
- Mark breaking changes with `!` after the type/scope (e.g., `feat(config)!: remove deprecated aliases`) and/or a `BREAKING CHANGE:` footer

### Examples
```
feat(parser): accept trailing commas in config files
fix(cli): honor per-step environment overrides
refactor(api): extract payload validation into shared utility
feat(config)!: remove deprecated aliases
chore: update typescript to 6.0
```

## Atomic Commits

Each commit is exactly **one logical change**.

- Every commit should compile and pass tests independently
- If a change requires multiple steps, each step is its own commit
- Don't mix refactoring with feature work in one commit
- Don't mix formatting changes with logic changes

If you find yourself writing "and" in a commit message, consider splitting it into two commits.

## Commit Identity

- Commit with the repository's configured `user.name` and `user.email`. Never override identity with `--author`, `-c user.email=…`, or `GIT_AUTHOR_EMAIL` / `GIT_COMMITTER_EMAIL`.
- Before pushing, check author and committer: `git log --format='%h %ae %ce' @{u}..HEAD` (on a branch with no upstream yet, compare against its base, e.g. `origin/main..HEAD`).

## Repository Hygiene

Use LF line endings and case-sensitive filenames; never commit tool caches or generated output. On repositories built or tested on Windows, commit a `.gitattributes` enforcing LF line endings (`* text=auto eol=lf` and explicit `eol=lf` for shell scripts) so formatting checks and fixtures behave identically across operating systems. See [xy-toolchain › Repository policy](../xy-toolchain/commands.md#repository-policy) for the enforcing command in `@ariestools/toolchain` repos.

For branch, worktree and stash audits or cleanup, read [Repository hygiene](repository-hygiene.md). Preserve useful unmerged work, verify recovery before removal, and keep integration/deployment branches unless their retirement is explicitly in scope.

## Never Rewrite History

Git history on shared branches is append-only. Repository instructions (CLAUDE.md, AGENTS.md) take precedence over this section.

**Never rewrite `main`, `develop`, or any branch others have built on.** That includes amend, rebase, `git push --force`, `git push --force-with-lease`, `git reset --hard`, `git filter-branch`, and `git rebase --onto`. If a push to one of those branches is rejected, resolve it with a merge.

On your own unpushed topic branch, leave the commits as they are unless the user asks you to amend or rebase them. When a correction is only for commit identity, keep the tree, parents, message, and dates. A topic branch that is already pushed is rewritten only with the user's explicit approval, and then with `--force-with-lease`.

**Why:** Rewriting a shared branch destroys the audit trail, breaks collaborators' branches, and makes releases irreproducible — what you see should be what actually happened and what was actually shipped.

**If you made a mistake in a commit:**
- Wrong code? Make a new commit that fixes it, unless the user asked you to amend an unpushed commit.
- Bad commit message? Let it stand, unless the user asked you to amend it. The next commit's message can provide context.
- Committed to the wrong branch? Cherry-pick to the right branch, revert on the wrong one.

## Branching Model

Work in the checkout you were given. Do not create a git worktree. Creating one is a host or user action. If the session is already in a worktree, that directory is the repository root: branch, commit, and validate there, and leave the main checkout unchanged.

Take the base branch from the repository's `AGENTS.md` when it names one. Otherwise detect the model with `git ls-remote --heads origin develop`.

- **`develop` exists → [Gitflow](https://nvie.com/posts/a-successful-branching-model/).** Branch off `develop` and merge back into `develop`.
- **No `develop` → trunk.** Use short-lived branches off `main`, merged back into `main`. The Aries Tools library repos work this way.

### Long-lived Branches
- **`main`** — released or releasable code. Releases are tagged.
- **`develop`** (Gitflow only) — integration branch for the next release. Feature branches merge here.

### Short-lived Branches
- **`feature/<description>`** — new functionality, branched from the integration branch (`develop`, or `main` in trunk repos) and merged back to it
- **`fix/<description>`** — bug fixes during development, same base as features
- **`hotfix/<description>`** (Gitflow) — urgent production fixes, branched from `main` and merged into `main`, then returned to `develop` through the repo's automated `main` → `develop` sync or a back-merge PR

### Branch Naming
- Match the prefixes the repo already uses (`feature/` or `feat/`; check `git branch -r`)
- Use kebab-case for the description: `feature/add-export-button`, `fix/session-timeout-crash`
- Keep it short but descriptive enough to understand the purpose at a glance

## Pull Requests

- Follow the repo's documented merge method. Don't merge at all where the repo reserves merging for maintainers or curators.
- Never squash between long-lived branches (`develop` ↔ `main`); use a merge commit. Squashing there leaves the originals on the source branch without ancestry, so `git log main..develop` fills with phantom commits.
- Squashing a topic branch is a per-repo choice, not a rule. A squash merge done by the hosting platform is a merge method, not a history rewrite.
- When a PR will be squash-merged, its title becomes the commit subject — write it as a valid conventional-commit subject.
- Where the repo lints PR titles, use its allowed types. In the Aries Tools skill packs, PRs into `main` take `feat:` or `fix:` (use `fix:` for an integration PR with no features); PRs into `develop` take any conventional type.

## Releases

Releases follow the repository's documented process. Never hand-edit version fields owned by release automation.

- In `@ariestools/toolchain` JS/TS trunk library repositories, when the owner directs a release, `pnpm xy version <level>` (deprecated alias `pnpm xy deploy <level>` before 11.1.0) bumps versions (and builds when no `pipelines` is configured; since 11.5.0, `--changelog`, `--commit`, and `--pr` automate the release PR); commit the bumps if left uncommitted and create an annotated `vX.Y.Z` tag (or let `pnpm xy publish` or `autoTag` tag and trigger the CI release pipeline when `pipelines` is configured, then approve staged packages and run `pnpm xy publish --finalize`); otherwise run `pnpm xy publish` and push commits and tags. `xy version` / `xy deploy` alone neither tags nor publishes. See [xy-toolchain › Releasing](../xy-toolchain/commands.md#releasing-owner-directed).
- In other ecosystems (Rust, Go, .NET, C/C++, Python, Kotlin, Swift), follow the repository's release workflow — typically keeping manifest/header versions in sync where required, pushing an annotated `vX.Y.Z` (or module-prefixed Go `module/vX.Y.Z`) tag, and letting CI build, test, checksum, and publish packages (crates.io, NuGet via OIDC, PyPI, GitHub Releases, JitPack, or SwiftPM tags).
