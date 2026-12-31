# Agent skills

Skills for writing, interface design and code review in Claude Code, Codex, GitHub Copilot and OpenCode.

| Skill | When to use it |
| --- | --- |
| [Clearcopy](skills/clearcopy/SKILL.md) | Tighten a draft, cut repetition and make vague wording concrete. |
| [ClearContent](skills/clearcontent/SKILL.md) | Write concise copy and guide attention with headings, spacing and contrast. |
| [SlideContent](skills/slidecontent/SKILL.md) | Turn notes or transcripts into slides with one message per slide and supporting speaker notes. |
| [Menu design](skills/menudesign/SKILL.md) | Design or review menus, navigation, keyboard focus and accessibility. |
| [App map](skills/app-map/SKILL.md) | Create or refresh `APP_MAP.md` so contributors can trace features to the code behind them. |
| [Readable code](skills/readable-code/SKILL.md) | Structure new code and refactors so decisions are easy to test and debug. |
| [Readability audit](skills/readability-audit/SKILL.md) | Check a diff or repository against the Readable code guidelines before merging. |

## Install

With [GitHub CLI](https://cli.github.com/) 2.90 or later, run the following command and choose a skill and agent. Select the user scope to use the skill across projects.

```sh
gh skill install Lewis-Barry/ai-skills
```

<details>
<summary>Install a specific skill with flags</summary>

For example, install Clearcopy for Claude Code across all projects.

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent claude-code --scope user
```

Replace `clearcopy` with the skill’s folder name and `claude-code` with `codex`, `github-copilot` or `opencode` as needed. For Menu design, install `menudesign` and invoke `menu-design`.

</details>

For Claude on the web or in Cowork, follow [Claude’s skill upload instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Use

Try `/clearcopy` in Claude Code, `$clearcopy` in Codex or `@clearcopy` in OpenCode. If the skill doesn’t appear, restart the agent.

To map a project and set up maintenance instructions, run `/app-map` in Claude Code or `$app-map` in Codex. Add `update` to cover recent changes or `check` for a read-only audit.

## Update

To update a single skill, pass its name to [`gh skill update`](https://cli.github.com/manual/gh_skill_update).

```sh
gh skill update clearcopy
```
