# Agent skills

| Skill | Source |
|-------|--------|
| Clearcopy | [skills/clearcopy/SKILL.md](skills/clearcopy/SKILL.md) |
| Menu design | [skills/menudesign/SKILL.md](skills/menudesign/SKILL.md) |
| Readable code | [skills/readable-code/SKILL.md](skills/readable-code/SKILL.md) |
| Readability audit | [skills/readability-audit/SKILL.md](skills/readability-audit/SKILL.md) |

## Install

Requires GitHub CLI 2.90 or later. Each command installs a user-level copy.

**Claude Code**

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent claude-code --scope user
gh skill install Lewis-Barry/ai-skills menudesign --agent claude-code --scope user
gh skill install Lewis-Barry/ai-skills readable-code --agent claude-code --scope user
gh skill install Lewis-Barry/ai-skills readability-audit --agent claude-code --scope user
```

**OpenCode**

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent opencode --scope user
gh skill install Lewis-Barry/ai-skills menudesign --agent opencode --scope user
gh skill install Lewis-Barry/ai-skills readable-code --agent opencode --scope user
gh skill install Lewis-Barry/ai-skills readability-audit --agent opencode --scope user
```

**GitHub Copilot**

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent github-copilot --scope user
gh skill install Lewis-Barry/ai-skills menudesign --agent github-copilot --scope user
gh skill install Lewis-Barry/ai-skills readable-code --agent github-copilot --scope user
gh skill install Lewis-Barry/ai-skills readability-audit --agent github-copilot --scope user
```

**Codex**

```sh
gh skill install Lewis-Barry/ai-skills clearcopy --agent codex --scope user
gh skill install Lewis-Barry/ai-skills menudesign --agent codex --scope user
gh skill install Lewis-Barry/ai-skills readable-code --agent codex --scope user
gh skill install Lewis-Barry/ai-skills readability-audit --agent codex --scope user
```

Restart the tool if a skill does not appear. Claude Code runs Clearcopy with `/clearcopy`, OpenCode with `@clearcopy`, Codex with `$clearcopy`. Menu design is named `menu-design`. Use `readable-code` to structure new code and refactors around decisions you can test and debug.

For Claude on the web or in Cowork, follow [Claude's skill upload instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Update

```sh
gh skill update clearcopy menudesign readable-code readability-audit
```
