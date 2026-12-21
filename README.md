# Agent skills

| Skill | Source |
|-------|--------|
| Clearcopy | [skills/clearcopy/SKILL.md](skills/clearcopy/SKILL.md) |
| Menu design | [skills/menudesign/SKILL.md](skills/menudesign/SKILL.md) |

## Install

Requires GitHub CLI 2.90 or later. Each command installs a user-level copy.

**Claude Code**

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent claude-code --scope user
gh skill install Lewis-Barry/ai-skills menudesign --agent claude-code --scope user
```

**OpenCode**

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent opencode --scope user
gh skill install Lewis-Barry/ai-skills menudesign --agent opencode --scope user
```

**GitHub Copilot**

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent github-copilot --scope user
gh skill install Lewis-Barry/ai-skills menudesign --agent github-copilot --scope user
```

**Codex**

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent codex --scope user
gh skill install Lewis-Barry/ai-skills menudesign --agent codex --scope user
```

Restart the tool if a skill does not appear. Claude Code runs Clearcopy with `/clearcopy`, OpenCode with `@clearcopy`, Codex with `$clearcopy`. Menu design is named `menu-design`.

For Claude on the web or in Cowork, follow [Claude's skill upload instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Update

```sh
gh skill update clearcopy menudesign
```
