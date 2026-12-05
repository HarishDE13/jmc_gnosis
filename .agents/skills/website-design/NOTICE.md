# Sources and licences

This skill combines four third-party skills. Each is copied unchanged into `sources/`, except that
each `SKILL.md` was renamed `SOURCE-SKILL.md` (so only the combined skill is discovered and
taste-skill's Stop hook does not run on its own), and test folders and coverage files were left out.

| Folder | Upstream | Commit | Licence |
|---|---|---|---|
| `sources/frontend-design` | https://github.com/anthropics/skills/tree/main/skills/frontend-design | c82f95bc9d46711013adb11f692bcd915f559ce0 | Apache 2.0 (`LICENSE.txt`) |
| `sources/ui-styling` | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/ui-styling | 81926e821c58e2fd2072db285ff21ae68c19d01f | Apache 2.0 (`LICENSE.txt`); bundled fonts under SIL OFL (`canvas-fonts/*-OFL.txt`) |
| `sources/ui-ux-pro-max` | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/ui-ux-pro-max | 81926e821c58e2fd2072db285ff21ae68c19d01f | MIT (`LICENSE`, from the repository root) |
| `sources/taste-skill` | https://github.com/Leonxlnx/taste-skill (skills/taste-skill) | 952435f63acece7d2fcb4b4d3c1786c1c43603e0 | MIT (`LICENSE`, from the repository root); photographs carry their own credits in `assets/photos/photos.json` |

`SKILL.md` at the top of this folder is new work that merges and reconciles their guidance.

To update a source, copy the upstream folder over its `sources/` folder again, rename its
`SKILL.md` to `SOURCE-SKILL.md`, and update the commit above.
