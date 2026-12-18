# Agent skills

Reusable skills for AI agents. Clearcopy's source is [skills/clearcopy/SKILL.md](skills/clearcopy/SKILL.md).

## Install Clearcopy

The same skill works with Claude Code, OpenCode, GitHub Copilot and Codex. With GitHub CLI 2.90 or later, preview it:

```sh
gh skill preview Lewis-Barry/ai-skills clearcopy
```

Run the commands for the tools you use. Each installs a user-level copy:

```sh
# Claude Code
gh skill install Lewis-Barry/ai-skills clearcopy --agent claude-code --scope user

# OpenCode
gh skill install Lewis-Barry/ai-skills clearcopy --agent opencode --scope user

# GitHub Copilot
gh skill install Lewis-Barry/ai-skills clearcopy --agent github-copilot --scope user

# Codex
gh skill install Lewis-Barry/ai-skills clearcopy --agent codex --scope user
```

Ask the agent to use Clearcopy. Claude Code also supports `/clearcopy`, OpenCode supports `@clearcopy`, and Codex supports `$clearcopy` in its skill picker. If the skill does not appear, restart the tool. OpenCode can discover Claude Code and Codex skills as well as its own; when duplicate skill names exist, its [precedence rules](https://opencode.ai/docs/skills/#precedence) select one.

These commands install for coding tools, not Claude on the web or in Cowork. For those, follow [Claude's skill upload instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude). Uploaded copies must be maintained separately.

## Maintain and update

Edit `skills/clearcopy/SKILL.md` in this repository. Installed skills are copies and do not update automatically. To check for updates to copies installed with GitHub CLI, run:

```sh
gh skill update clearcopy
```

The command scans supported agent locations. Version-pinned installations require unpinning or reinstalling. See the [GitHub CLI update reference](https://cli.github.com/manual/gh_skill_update).
