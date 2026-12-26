# Changelog

## Unreleased

### Modern web guidance

- `modern-web-guidance` runs its npm package at 1.0.5 instead of `latest`, and its text moves to the same release: a report credits the guides in one line instead of a section.

### Zig

- Split `zig`: its 88,555-character `SKILL.md` was read whole by every run that wrote Zig. The change notes and the tooling section moved unchanged into `references/`, behind a table that says when to read each, which leaves 25,000 characters.

### Prototype

- `prototype` opens the finished prototype in a terminal browser beside the conversation when pi's `browser` tool or the `terminal-browser` CLI is available, and falls back to giving the path or URL.

### Codebase audit

- `codebase-audit` hands every ten candidates to a second read-only agent that tries to disprove them. Only what stands is ranked, and the report lists what was dropped and why.
- Replace the simplification and untangling skills with explicit-only codebase-audit, also informed by the pinned Pocock architecture audit. Rank by reduced change burden and defect risk relative to effort. End at a Markdown report without implementation, HTML, or browser tooling. Personal descriptions now total 2,925 characters.

### Skill discovery

- Shorten all shared descriptions to one line, totaling 3,057 characters for personal. Make tigerstyle, wizard, frontend-design, and research explicit-only. Vendor explicit-only handoff and new-module codebase-design from mattpocock/skills at abeeaf95660. Keep devshell-preflight body unchanged.

### Communication

- Remove i-have-adhd. Keep eli5 model-invocable, including simpler re-explanations when the user is lost. Clarify native Mermaid replies versus diagrams committed to docs.

### Scope changes

- Keep five explicit flake outputs: omp-personal, omp-work, copilot-work, claude-cloud, and skills-only pi-personal. Remove Codex, generic, and pi installer machinery. pi instructions and agents move to pi-extensions.

### Added

- A `pi` harness (home `~/.pi/agent`) in both installers and as `pi-<profile>` flake packages. Its personal instructions are `instructions/pi-personal.md`, a shorter text that leaves the worktree, devshell, and command guard rules to pi extensions; any `instructions/<harness>-<profile>.md` replaces the rendered profile text for that harness. Its agents are pi-subagents definitions: scout, worker, security-reviewer, and max-reasoning under `agents/pi/`, plus the rendered change-reviewer and researcher, each loading its extensions from `~/.pi/agent/extensions/`. A diagnosis-only `devshell-preflight` under `pi/` replaces the shared one for pi, because pi's devshell extension already runs commands in the environment.
- `ponytail` is hidden from automatic invocation (`disable-model-invocation`, and `allow_implicit_invocation: false` for Codex): its full-mode rules are already in the instructions.
- `modern-web-guidance` vendored from `GoogleChrome/modern-web-guidance` at v1.0.0 (`4dd9683`) with its Apache-2.0 license: before HTML, CSS, or client-side JavaScript work it searches and retrieves current web platform guides, with Baseline-aware fallbacks, through `npx modern-web-guidance`. Local change: every command sets `DISABLE_TELEMETRY=1`, because the CLI otherwise sends each search query and guide ID to Google. The 2.3 MB `guides/` mirror is not vendored; the npm package carries it. The work profile excludes the skill because it fetches an undeclared tool.
- Eight more skills, each with its upstream note and license. From `mattpocock/skills` at `5863806` (MIT): `diagnosing-bugs` (no hypothesis before one command that goes red on the reported symptom), `wizard` (a generated interactive script for steps only a person can do, such as signing credentials and CI secrets), and `writing-for-agents` (how to write skills and `AGENTS.md`). From `getsentry/skills` at `a582c51` (Apache-2.0): `iterate-pr` (fix CI failures and review feedback until the actionable checks pass; it pushes but never merges) and `gha-security-review` (exploitable GitHub Actions workflow flaws only); the work profile excludes both. From `anthropics/skills` at `1780c5e` (Apache-2.0): `frontend-design`. From `zaxified/zig-skills` at `87c299c` (MIT): `zig`, renamed from `zig-0.17` with a shortened description; upstream's checkers passed against Zig 0.17.1 (1,128 of 1,129 `std` paths, all 31 standalone examples). `tigerstyle` bundles TigerBeetle's `TIGER_STYLE.md` at `ba8d4b3` (Apache-2.0) with a locally written `SKILL.md` for adding the guide to a repository, recording the project's adaptations, and reviewing against it.
- The work profile also excludes `zig` and `tigerstyle`: no work task uses them, and `zig` alone is about 1 MB of third-party reference text.
- An omp-only `docs-author` subagent under `agents/omp/`, with the instructions of the Codex documentation author.
- An omp sticky rules file, `instructions/omp-rules.md`, installed as `~/.omp/agent/RULES.md` by both installers and the `omp-<profile>` flake packages, with its name exposed as `lib.entries.omp.<profile>.rules`. `omp` task subagents do not receive `AGENTS.md` but do receive `RULES.md`. The rules send file changes to `edit` and `write` and ad hoc Python to `eval` instead of Python scripts in `bash`: in 4,009 recorded sessions, 12,400 of 14,500 `python3 - <<EOF` calls were in-place file edits, most of them from subagents.
- A `cloud` profile for Claude Code on the web sandboxes: Nix available, no cluster or host access, temporary Nix tooling without approval, and activation handed back to the user. It excludes `warp-skill-doctor`. Install it from the environment's setup script with `install.sh claude cloud`.
- `untangle-codebase` vendored from `caldoai/skills` at `f3cf477` with its MIT license: an explicit-invocation, whole-codebase refactor that lists hidden links, needless links, surplus, and special cases, redesigns from first principles, and repeats until subagents find nothing worth fixing. Local change: it stops after the decision log, and again before each new round of fixes, so the user can review before any code changes.
- `anatomy` vendored from `wheresryan22/anatomy` at `bc943e4`, including its rendering kit, reference guides, scripts, eight examples, Codex display metadata, and MIT license.
- omp-only `fast` and `smol` general-purpose subagents under `agents/omp/`, each running on the model role of the same name so the consumer's `modelRoles` picks the model and thinking level.
- An omp-only `max-reasoning` subagent under `agents/omp/` on the `@max-reasoning` model role: read-only, limited to the narrow part of a task that needs reasoning beyond weaker models, and spawned only after the user approves the call and its scope.
- An omp-only `designer` subagent under `agents/omp/`: the UI/UX implementation and review agent omp removed from its bundled set, kept with its upstream prompt and running on the parent session's model.
- Oh My Pi (`omp`) as a fourth harness: `install.sh omp <profile>`, `install.ps1 omp <profile>`, and the `omp-<profile>` flake packages install the instructions to `~/.omp/agent/AGENTS.md`, link skills into `~/.omp/agent/skills/`, and render the shared `change-reviewer` and `researcher` subagents into omp's task-agent format under `~/.omp/agent/agents/`. Verified against a live `omp` session: all non-hidden skills, the managed instruction file, and both agents are discovered, and `change-reviewer` spawns.
- A Nix flake exposing `packages.<system>.<harness>-<profile>`: store paths with the instruction file, skills, and agents laid out as the installer would, so Nix configurations can link them without running the installer.
- Explicit installation profiles. `install.sh <harness> <profile>` and `install.ps1 <harness> <profile>` pair any harness with `personal`, `work`, or a new `generic` profile that assumes no operating system, stack, or tools. Each profile owns its environment policy and excluded-skill list under `profiles/`.
- A Jinja2 renderer (`scripts/render.py`) that writes the combined instructions and the shared subagents into a committed `dist/` directory; `check` fails when `dist/` is stale.
- Copilot custom agents: exactly `reviewer` and `researcher`, pinned to GPT-6 Luna, unable to nest subagents, rendered from the same bodies as the Claude and Codex reviewer and researcher.
- A GitHub Actions workflow that runs `devenv test` on pull requests and pushes to `main`.
- `lib.entries.<harness>.<profile>`, the skill and agent entry names and the instruction path each flake package installs, so a consumer that links one entry at a time does not have to enumerate the built tree.

- Common working instructions with separate personal and work policies, and reproducible workflow scenarios.

- A `devshell-preflight` skill for resolving a repository's command entry point (direnv, `devenv.nix`, `flake.nix`, `shell.nix`) before running its commands, including the `devenv.nix`-without-`flake.nix` case where `nix develop` is the wrong entry point, git worktrees that are not part of the flake, and the `python3.withPackages` wrapper needed to put a library on the interpreter's path.
- An `activation-and-state.md` reference for `nixos-change-validation` covering what `nixos-rebuild test` cannot validate, impermanence and secret-decryption failures that appear only at activation, evaluation scope, and deploy-rs magic-rollback behavior.
- An `immutability-and-rollout.md` reference for `kubernetes-delivery` covering in-place-immutable fields, verified image pull policy defaults, rollout and probe semantics, and the Helm rendering and upgrade behavior that local validation cannot prove.
- A `failure-signatures.md` reference for `kubernetes-diagnose` mapping pod, traffic, and rollout failure signatures to the check that discriminates between their plausible causes.
- An `expressions-and-variables.md` reference for `azure-pipelines-maintenance` covering the three expression syntaxes, output-variable reference forms per producer/consumer distance, the deployment-job double-name quirk, and condition semantics for skipped and canceled upstreams.
- Codex display metadata for `ponytail` and `audit-your-codebase`, the only shared skills that were missing an `agents/openai.yaml`.
- An `eli5` skill for explaining something at the reader's actual level, grounded in the real implementation, with optional `eli5`, `colleague`, and `expert` altitudes.
- A `diagram` skill for deriving Mermaid diagrams from repository evidence and committing them beside their subject, including the Azure DevOps wiki's Mermaid limitations.
- A Claude Code `change-reviewer` subagent: read-only review of a completed change for demonstrable merge-blocking defects on Sonnet at high effort, with fixed verdicts and one bounded verification pass. `start-feature` now delegates its review step to this agent instead of reviewing its own plan's output.
- GitHub Copilot CLI skill support: `shared/` skills are now also linked into `~/.copilot/skills`, and Copilot reads `generic/` skills from `~/.agents/skills` natively.
- A PowerShell installer (`install.ps1`) for Windows, with a `pwsh` smoke test that `check` runs when PowerShell is available.
- Claude Code skill support: a `claude/` directory linked into `~/.claude/skills` and a `shared/` directory linked into both `~/.codex/skills` and `~/.claude/skills`.
- A Claude Code `start-feature` skill that establishes feature context through a grilling interview with domain-modeling documentation before planning, then delegates implementation to the Sonnet `feature-implementer` subagent, which loads Ponytail in full mode.
- Installer links and structural validation for Claude Code subagent definitions in `claude-agents/`.
- Focused Kubernetes delivery, Kubernetes diagnosis, NixOS validation, and Azure Pipelines maintenance skills.
- A `check` command in the devenv shell for running repository validation.
- Ponytail v4.8.4 as a vendored skill with its upstream MIT license and source metadata.
- `i-have-adhd` as a vendored skill with its upstream MIT license, Codex display metadata, and source metadata.
- A Claude Code `researcher` subagent: read-only information gathering (repo facts, code lookups, web searches) on Sonnet at high effort, used automatically, fanned out in parallel (capped at 4 unless the user sets a limit) for deep research, and unable to spawn subagents.
- `audit-your-codebase` as a vendored skill from aarondfrancis's gist, for a read-only, agent-orchestrated audit of a whole repository for simplifications in data structures, state representation, and ownership.
- `warp-skill-doctor` as a vendored skill from warpdotdev/common-skills, renamed from upstream's `skill-doctor` to avoid clashing with Claude Code's built-in `/skill-doctor` command, with its upstream MIT license, Codex display metadata, and source metadata, for grading installed skills against recent local Warp, Claude Code, and Codex conversations.
- `wayfinder` as a vendored skill from mattpocock/skills, with its `research` and `prototype` dependencies vendored alongside and the upstream issue-tracker docs bundled in its `trackers/` directory in place of the un-vendored `setup-matt-pocock-skills` skill.

### Changed

- The work profile investigates by default: it reports the findings, the evidence, and the change it would make, and edits files, changes live state, or commits only when the user asks for that change. This replaces the default to proceed directly on clear, reversible work.
- pi's worktree rule ends with `worktree` action `prune` once a branch merges, so merged worktrees and their branches do not pile up.
- pi's worktree rule: the agent creates or enters a worktree with the `worktree` tool before its first write in a main checkout, and moves a file the user edited in the main checkout (such as a sops secret) into it with `carry`.
- Skill fixes from a review of omp session transcripts:
  - `devshell-preflight` defers tool approval to the environment policy instead of always asking, which contradicted the personal profile. It skips resolution when the assignment or AGENTS.md names the prefix, and it does not wrap `git`, `gh`, or `ssh` in the shell. The macOS userland note moves to the personal profile, where sessions without the skill also see it.
  - `nixos-change-validation` reads its activation reference only for host-affecting changes. It defers shell entry to `devshell-preflight` and keeps full check output in a log file. It asks before a large prebuild and does not re-ask for a deploy the user already requested.
  - `research` and `audit-your-codebase` descriptions exclude the reviews, comparisons, and subagent slices that loaded them without effect. `domain-modeling` excludes content glossaries and edits a legacy `CONTEXT.md` in place.
  - `wayfinder` defaults to the GitHub tracker and confirms that a subagent's reported close took effect. `grilling` notes that omp's `ask` has no four-question limit. `diagram` renders with `mmdc` instead of skipping the check.
  - `warp-skill-doctor` lists Oh My Pi through the Pi collector. Its edits are drafted against the skill's source repository rather than an installed copy. The collector detects `skill://` reads and omp slash invocations, and with `--include-subagents` it collects omp's nested subagent sessions.
  - `anatomy` builds a Hero version in the same turn when a request is Epic-sized, and documents a harness-browser fallback with an injected line-end check for when its scripts cannot start Chrome.
- The personal profile no longer installs `kubernetes-delivery`, `kubernetes-diagnose`, or `azure-pipelines-maintenance`, which no personal session used; the work profile keeps them.
- Refreshed the six mattpocock/skills copies and bundled tracker docs to `4ae2317`. Research, grilling lookups, and wayfinder research tickets start subagents with a fresh context window; the GitHub tracker uses `gh` 2.94 sub-issue and blocked-by flags, counts open blockers, comments before closing, and checks the target repository before the first issue; the GitLab tracker links children to the map. Ponytail's recorded upstream moves to v5.3.3, whose skill file is unchanged.
- The personal profile allows ad hoc tooling without prior approval and reports each tool and its purpose afterward. It forbids permanent installs, requires temporary Nix tooling, and adds often-reused tools to the repository's devshell. Ponytail's validation rule now defers missing-tool handling to the profile policy.
- The work and cloud profiles no longer require linked worktrees under `.worktrees/` or a main checkout pinned to the default branch; branching follows the harness default.
- `research` returns source-cited findings without repository edits by default; persistent notes are written only when requested.
- The work profile's Ponytail override governs activation and level only, not task requirements, user constraints, or approval boundaries. Cloud persistence guidance explicitly requires push authorization, and development commands respect the active environment policy.
- `nixos-change-validation` requires a `nix build --dry-run` check of what an input bump or package change will build, and a report of any heavy uncached package before the pull request opens, so CI does not compile it from source unannounced.
- The `wayfinder` GitHub tracker doc adds a bulk-creation rule: run the ticket batch with a timeout that covers every `gh` call, and skip titles that already exist so a stopped batch can resume without duplicates.
- Refreshed `anatomy` to `1482e84`, including A4/Letter PDF sheets, the push-button example, and upstream geometry, browser-automation, and publishing fixes. The recorded frontmatter adaptation is retained.
- Refreshed the six mattpocock/skills copies and bundled tracker docs to `5beb35b`. Domain modeling now uses `GLOSSARY.md` and `GLOSSARY-MAP.md` in place of `CONTEXT.md` and `CONTEXT-MAP.md`; grilling questions make “yes” accept the recommendation; wayfinder clarifies labels, issue cross-references, and research-branch handling. Recorded local adaptations are retained.
- Refreshed Ponytail to v5.3.2, `i-have-adhd` to `1ecea19`, and `warp-skill-doctor` to `acb107a`. Ponytail adopts upstream's shorter complete-change workflow while preserving local approval, testing, output, and persistence rules. Skill Doctor adds procedure-compliance and verbosity scoring plus Hermes session support.
- The rendered instructions carry the `ponytail` skill body as a Ponytail section, and the skill's description now limits it to explicit invocation and level selection. Ordinary coding no longer spends a turn loading the skill in every session.
- The common Git instructions require branch work in a per-branch worktree under `.worktrees/`, created and git-ignored when missing, with a separate worktree for each agent and subagent branch. The main checkout stays on the latest default branch and is updated only by fast-forward. After a branch is merged upstream, its worktree and local branch are removed without force. This repository ignores `.worktrees/`.
- The skill validator accepts an optional `metadata` frontmatter mapping, as upstream skills such as `i-have-adhd` ship it.
- `grilling` adopts upstream's round-by-round frontier interview and asks each round's closed questions through the harness's structured question tool when one exists (Claude Code's `AskUserQuestion`), with two to four options, a one-line trade-off each, and the recommendation first; open-ended questions stay in chat. The common instructions and README no longer prescribe one decision per turn and defer to the skill.
- Vendored skills updated to their current upstreams: mattpocock/skills `959a8e9` (`grilling`, `grill-with-docs`, `domain-modeling`, `wayfinder`, `research`, `prototype`, and the bundled tracker docs), ayghri/i-have-adhd `0a84de4`, ponytail v4.10.0, and warpdotdev/common-skills `82d2bd9`. Local adaptations are re-applied and listed in each `UPSTREAM.md`; `i-have-adhd` gains upstream's persistence section, harness-precedence exceptions, and Gemini CLI command, `domain-modeling` triggers on CONTEXT.md and ADR edits, and `warp-skill-doctor` collects Pi, Grok Build, and ZCode sessions.
- The work profile keeps Ponytail in full mode without an opt-out; the personal and generic profiles keep the existing opt-out.
- The reviewer body now states that it is not pedantic and shares one source across Claude, Codex, and Copilot. Codex and Claude agent files that are not shared moved to `agents/codex/` and `agents/claude/`; the installers relink existing links from the former locations.
- `instructions/personal-skills.txt` moved to `profiles/work/excluded-skills.txt`; the generic profile keeps `warp-skill-doctor`.

- Install one selected agent at a time, with self-contained common plus environment instructions, explicit backup-and-replace migration for unmanaged instructions, and preserved unrelated configuration. Copilot Chat in VS Code receives only work-compatible skills and policy.

- Aligned Ponytail, Grilling, domain validation skills, and optional agents with selective clarification, environment restrictions, useful testing, and dependency-ordered working commits.
- Replaced exact prompt-wording validation with structural agent checks and cross-platform skill invocation consistency checks.

- `nixos-change-validation` now triggers on repo-wide mechanical `.nix` edits such as formatting, comment, or refactor sweeps; requires resolving the repository's development shell before running its commands; requires proving a behavior-preserving change by comparing derivation paths rather than asserting it; and warns that piping a long check through `tail` discards the error that made it fail.
- `grilling` now extends its look-up-the-fact rule to facts the interview asserts, not only ones it would otherwise ask about, and requires naming the source checked before closing a branch as impossible or infeasible.
- `wayfinder`'s ticket-resolution step now says to read a map's research fact sheets with the harness's file-reading tool rather than a shell `cat`, and to change tools rather than re-issue a read that came back truncated.
- The README now states that `audit-your-codebase` is vendored from a gist with no stated license, unlike the other vendored skills.
- The start-task coordinator now asks whether to record docs before the interview (choosing `grill-with-docs` or plain `grilling`), splits each approved plan into ordered implementation parts dispatched one at a time, and treats implementer commits as final history it never amends, squashes, rebases, or resets.
- The Codex `feature_implementer` agent now commits after each logical change rather than once per assignment, stages only touched files, and its commit rules take precedence over the task prompt — matching the Claude `feature-implementer` subagent.
- Calibrated `i-have-adhd` to the reader's stated expertise and context while preserving its action-first, command-by-command guidance.
- Moved every skill except the Codex-specific `start-task` from `codex/` to `shared/` so Codex and Claude Code reuse them, and reworded skill descriptions to be agent-neutral. The installer relinks existing skill links that point at former locations inside the repository.
- The start-task coordinator now validates each request through Grill with Docs before planning, while its feature implementer continues to load Ponytail in full mode.
- Simplified the start-task agents around scoped clarification, practical implementation, one bounded review and repair pass, and required changelog maintenance.
- Replaced the installer and validation matrix with focused symlink installation, configuration preservation, structural checks, and smoke tests.
- Configured the feature implementer to use Ponytail in full mode while preserving approved requirements and test-plan precedence.
- The start-feature skill now invokes `grill-with-docs` by name (model invocation enabled on that skill), flags multi-outcome requests during scope confirmation, prepares branch and dirty-worktree state before spawning the implementer, and reviews the cumulative diff with at most one repair assignment.
- The Claude `feature-implementer` subagent now commits in logical targeted chunks — one conventional commit per plan step with validation passing — stages only touched files, and keeps an existing repository-root `CHANGELOG.md` current, while still never pushing or switching branches.
- The Claude `feature-implementer` subagent now commits after each logical change (a plan step may yield several commits), and its commit rules take precedence over the task prompt: a prompt telling it not to commit is disobeyed and reported.
- The start-feature skill now asks whether to create docs before the interview (choosing `grill-with-docs` or plain `grilling`) and forbids the main agent from countermanding, amending, squashing, rebasing, or resetting the implementer's commits.

### Fixed

- Added git to the devenv shell so the `check` command can run its final `git diff --check` step.

### Removed

- The `grill-with-docs` skill, which no session invoked; `wayfinder` already calls `grilling` and `domain-modeling` directly. Both installers remove their owned skill links on reinstall.
- The `actual-budget-import` skill and CLI reference. Both installers remove their owned legacy skill links on reinstall.

- The `start-task` and `start-feature` launchers, mandatory task coordinator, and automatic Codex concurrency configuration. Ordinary requests use the shared dynamic workflow.

- The prompt-validator and AGENTS.md-author roles, repeated adversarial review loops, exact-prose validators, and stale workflow progress log.
