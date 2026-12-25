# Upstream

- Repository: https://github.com/GoogleChrome/modern-web-guidance
- Version: v1.0.5 (`f86bda736bdb4cf7391e097b74adb0c2c8b700d0`), skill version `2026_12_03-43a3eefc`
- Skill source: https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance
- License: Apache-2.0; see `LICENSE` in this directory.
- Not vendored: the upstream `guides/` directory (210 files, 2.3 MB). `SKILL.md` never reads it; the `modern-web-guidance` npm package that the skill runs carries the same guides with its search index. The sibling `chrome-extensions` skill is also not vendored.
- Local changes: every command in `SKILL.md` runs the npm package at the version above, where upstream runs `@latest`, so a task never runs a release nobody here chose. Every command also sets `DISABLE_TELEMETRY=1`, and the "Using npx / pnpx" section has a bullet that says to keep it set and one for a machine without Node. The CLI otherwise sends each search query, each retrieved guide ID, the operating system, and the detected agent name to Google (`play.googleapis.com/log`). All other text is unchanged.
- Updating: copy upstream `SKILL.md`, re-apply the telemetry change and the new package version, and keep the `--skill-version` value upstream ships. The CLI prints an update notice when that value is older than the published package.
- Runtime requirements: Node.js 22 or later with `npx` or `pnpx`, and network access to the npm registry on first use. Installation links the skill but does not install these tools; the active environment policy governs how a missing `npx` is supplied. The work profile excludes this skill because it fetches an undeclared tool.

- Discovery metadata: shortened to a one-line description; explicit-only flags follow the local skill list. Codex discovery metadata is omitted. Skill bodies are unchanged by this metadata update.
