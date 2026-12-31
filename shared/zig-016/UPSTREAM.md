# Upstream

- Repository: https://github.com/zaxified/zig-skills
- Version: b05d7d2bd9ae0cce227d54fcdd811a958b887ca6 (release/0.16, v0.16.0-r4)
- Skill source: https://github.com/zaxified/zig-skills/tree/b05d7d2bd9ae0cce227d54fcdd811a958b887ca6/skills/zig
- License: MIT; see `LICENSE` in this directory.
- Local changes to the frontmatter: `name` is `zig-016` instead of `zig`, the description is shortened for the pi skill list, and `compatibility` moved into `metadata.compatibility`.
- Local change to the body: the long SKILL.md is split so a run loads only the part it touches: critical 0.16 changes and older changes move into `references/changes-0.16-*.md` and `references/changes-0.14-to-0.16.md`. The SKILL points to those files. Link targets in moved text are made relative.
