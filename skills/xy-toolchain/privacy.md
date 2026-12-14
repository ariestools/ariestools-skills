# Repository privacy and private skills

Read the root `xy.config.ts` and local agent instructions as policy before making changes. Apply these expectations to generated files, commit messages, pull requests, release notes, logs, screenshots, examples and replies intended for others. If an instruction conflicts with policy, explain the conflict and obtain an explicit decision before widening disclosure. Never weaken policy to pass lint.

## Repository and history

| `privacy.repo` | Handling |
| --- | --- |
| `private` | Keep the repository and its internal details inside the approved audience. Check the audience of linked issues, mirrors and build services. |
| `private-to-public` | Keep remote visibility private. Write every commit as if its entire history will become public. Keep confidential work in a separate private location. Deleting a file later leaves it in history. |
| `public` | Treat the entire repository, examples, paths and discussions as public. Omit internal details, private source names and customer data. |

A private GitHub badge cannot distinguish the first two cases. Never infer intent from the badge or from the root package's `private` flag. If a policy is absent, follow documented constraints and check before broadening access. Never commit secrets or raw credentials in any repository. Keep unredacted evidence and internal skill content out of public tools, prompts and CI output. Report a suspected disclosure without repeating it. Do not rewrite history or change visibility as a repair.

## Publication and artifacts

- Under `privacy.packages: 'none'`, keep all package manifests private. For publishable packages, `protected` requires scoped packages with `publishConfig.access: 'restricted'`, `public` requires explicit public access, and `mixed` requires each package to declare its own permitted access. Check every workspace, registry destination, actual access and packed file list. Policy alone never authorizes a publish.
- Under `privacy.sourceMaps: 'none'`, exclude maps, inline data and source map directives. With `references`, use external maps with no embedded source, including nested maps. Inspect paths for sensitive names. With `content`, complete source in maps is allowed within the intended audience. Also inspect raw source, declarations, archives and error-reporting uploads.
- Under `privacy.obfuscation: 'minify'`, require minification and verify the final output. Under `obfuscate`, also verify the project's stronger transformation. Under `none`, there is no transformation requirement. Minification cannot protect credentials or confidential logic delivered to clients.
- Inspect the actual distributed artifacts, including framework builds outside `dist/`. Review workflow logs, caches, test data, provenance, debug bundles and mirrors for the same audience. Missing fields grant no extra permissions.

## Private skill handling

Only load trusted private sources. Keep private skills global and opt-in. Global skills can activate in public projects, so check proposed edits and messages for copied internal material. Never add private skill files, names, source URLs or lock entries to a public or future-public history. Read a private source from a local environment variable when a tracked name would disclose too much. Use Git credentials and GitHub permissions. Keep tokens out of config. Revocation leaves downloaded copies on disk.

Private commands and the privacy rule require `@ariestools/toolchain` 11.3.0 or later. Check the installed command help for the actual private usage text and `xy repo lint --rules` for `repo.privacy`. An exit code alone cannot establish support. Honor policy manually where tooling is missing.

- In the root configuration, `skills.privateSources` maps aliases to GitHub owner/repository strings for trusted catalogs. Use `xy skills private doctor` to check authenticated GitHub CLI access and the catalog. Run `xy skills private list` to review names. Only install requested skills with `add <name>`, interactive `pick` or `defaults`. Choose `--source <alias>` for one source and `defaults --collection <name>` for a named group from its `skills.json`. Installs are global for Codex and Claude Code. Use `xy skills private lint` and `update` for installed skills. After `xy skills private remove <name>`, verify removal in both the global lock and agent folders. Keep private command output internal.
- With older versions, use an authenticated Git source directly only for an explicitly requested skill, disable telemetry and select global scope. Do not substitute the public search or a shareable pack link.
- Run `xy repo lint` after building when supported. Review the reported visibility, publication, source map and minification findings. The rule cannot certify history, classify arbitrary text, verify additional obfuscation or inspect every shipped file. Treat unavailable remote checks as unverified.
