# Aries Tools Skills

Agent skills for Aries Tools development (TypeScript, Rust, Go, C#/.NET, C/C++, Python, Kotlin, and Swift), `@ariestools/*` tooling and libraries, distributed architecture, and product planning. The same skill content is published to agent skill marketplaces and to [Skills.sh](https://skills.sh).

## What's Included

Eight skills: three layers, with three sibling skills on Layer 3, and three cross-cutting companions.

| Skill layer | Skill | Covers |
|-------|-------|--------|
| 3 | `ariestools-sdk` | `@ariestools/sdk` umbrella modules, specialist packages (`express`, `storage-adapters`, `threads`, `testing`, `telemetry`, …), fetch/HTTP patterns, import conventions |
| 3 | `ariestools-sdk-react` | `@ariestools/sdk-react` umbrella and subpaths, the focused `sdk-react-*` packages, peer matrix (React 19, MUI 9, `react-router` 8), the import rule that keeps one copy of each React context, house patterns, migration from `@xylabs/react-*` |
| 3 | `ariestools-actor` | actor-kit (`@ariestools/actor`, `actor-engine`, `provider`, …), the cli-kit and browser-kit host kits, provider bindings, engine launch and supervision, migration from `actor-system` and `actor-cli` |
| 2 | `xy-toolchain` | `@ariestools/toolchain` (`xy` CLI and experimental `xyex`), project profiles, ESLint flat configs, TypeScript configs, `@ariestools/vitest-config`, `@ariestools/lib-neutral`, deplint, repository policy, `xy work`, `xy agent` |
| 1 | `xy-development` | Language conventions (TypeScript, Rust, Go, C#/.NET, C/C++, Python, Kotlin, Swift), Git workflow, safe branch/worktree/stash audits and cleanup, deployment conventions, testing principles, behavior-preserving refactors, workflow, Definition of Done |
| — | `xy-agent` | `AGENTS.md` entry point, per-tool adapters, `docs/` and `papers/` lifecycle, documentation audits; builds on Layer 1; checked by `xy agent lint` (toolchain ≥ 10.1.1), which `xy check` runs where a root `AGENTS.md` exists or `commands.agentLint` is declared (every repository on 10.1.1) |
| — | `xy-product-plan` | Product planning from idea to buildable plan: discovery, the White, Yellow, Green, Red and Light papers, version pins and amendments, `docs/ROADMAP.md` with the MVP line, one PRD per major version; builds on Layer 1 and `xy-agent`, with its toolchain support in `xy-toolchain` |
| — | `ariestools-architecture` | Tool-independent distributed architecture: protocol-governed autonomous, replaceable workers; independent discovery, evidence and reconciliation, safe concurrency, recovery, and scoped coordination justified by explicit invariants |

Each layer builds on the ones below it; links up a layer are navigation only. `ariestools-sdk-react` and `ariestools-actor` are siblings of `ariestools-sdk` on Layer 3: each builds on Layers 1 and 2 and on `ariestools-sdk`, and links to the other Layer-3 skills as navigation only. `xy-agent` builds on Layer 1 and points to Layer 2 for the `xy agent` and `xy work` commands. `xy-product-plan` builds on Layer 1 and `xy-agent`, and points to Layer 2 for `xy repo init` and the experimental `xyex plan`. `ariestools-architecture` defines a shared architectural preference independently of the toolchain and SDKs; product papers and decision records specify the actual protocol and fault assumptions. Local actor lifecycle supervision is compatible with that preference; application-level authority requires its own justification.

Skills use progressive loading — each `SKILL.md` is a lightweight router that directs the agent to read sub-files on demand.

For XL1 / XYO protocol product skills (chain, patterns, scaffold, etc.), use the sibling stack at [XYOracleNetwork/xyo-skills](https://github.com/XYOracleNetwork/xyo-skills). Those skills depend on Layers 1–3 here, so the full stack reads:

```
this repo    xy-development (+ xy-agent, xy-product-plan, ariestools-architecture) → xy-toolchain → ariestools-sdk (+ ariestools-sdk-react, ariestools-actor)
xyo-skills   → xyo-knowledge → xl1-*
```

**All eight skills are owned only here.** `xyo-skills` may still ship redirect stubs for `xy-development` and `xy-toolchain`; do not expand them — change this repo, release, and let `xy skills` / Skills.sh pull the update.

## How These Work in Multiple Places

Agent skills are Markdown files with YAML frontmatter (`name`, `description`). This repo is the source of truth; marketplace install URLs point at rendered mirrors:

| Install via | Repo to point at | Notes |
| --- | --- | --- |
| Claude Code marketplace | `ariestools/ariestools-claude-plugin` | Mirror — written by release automation. |
| Codex marketplace | `ariestools/ariestools-codex-plugin` | Mirror — written by release automation. |
| Skills.sh | `ariestools/ariestools-skills` | Source of truth. |

## Install

### Skills.sh

```shell
# Per-project: every skill, for the agents detected in this project
npx skills add ariestools/ariestools-skills --skill '*' -y

# Global (user-level)
npx skills add ariestools/ariestools-skills --skill '*' -g -y

# Only the agents you name
npx skills add ariestools/ariestools-skills --skill '*' -a claude-code codex -y
```

Avoid `--all`. It is shorthand for `--skill '*' --agent '*' -y`, so it installs into every agent Skills.sh supports, not only the ones you use. Without `-a`, Skills.sh targets the agents it detects and falls back to all agents only when it detects none; name the agents with `-a` to be sure. To install a subset, list the skills instead of `'*'`, for example `--skill xy-development xy-toolchain`.

Update later with `npx skills update`.

`npx skills update` does not repair an install where an `XYOracleNetwork/xyo-skills` redirect stub replaced `xy-development` or `xy-toolchain`: it refreshes each skill from the source it was installed from, so it fetches the stub again. In a project on `@ariestools/toolchain` 10.1.2 or later, run `pnpm xy skills lint --fix`, which detects the stub and reinstalls the canonical skill from `ariestools/ariestools-skills`. Otherwise reinstall it with `npx skills add ariestools/ariestools-skills --skill xy-development xy-toolchain -y`.

### Claude Code marketplace

```shell
/plugin marketplace add ariestools/ariestools-claude-plugin
/plugin install ariestools-skills
```

### OpenAI Codex marketplace

```shell
codex plugin marketplace add ariestools/ariestools-codex-plugin --ref main
codex plugin add ariestools-skills@ariestools-skills
```

## Contributing

For local development, editing skills, and the release process, see [DEVELOPMENT.md](./DEVELOPMENT.md). Agents working in this repository start at [AGENTS.md](./AGENTS.md).

## License

[LGPL-3.0-only](LICENSE)
