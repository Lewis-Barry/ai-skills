# Agent skills

Reusable skills for AI agents. The source for Clearcopy is [skills/clearcopy/SKILL.md](skills/clearcopy/SKILL.md).

## Install Clearcopy

With GitHub CLI 2.90 or later, preview the skill and install it for your user account:

```sh
gh skill preview Lewis-Barry/ai-skills clearcopy
gh skill install Lewis-Barry/ai-skills clearcopy --agent github-copilot --scope user
```

To install for another supported agent, replace `github-copilot` with its agent name. See the [GitHub CLI installation reference](https://cli.github.com/manual/gh_skill_install) for supported agents and scopes.

Alternatively, point an AI tool at the [skill file](https://github.com/Lewis-Barry/ai-skills/blob/main/skills/clearcopy/SKILL.md), or place the `clearcopy` directory in that tool's skills location. Loading and activation depend on the tool.

## Maintain and update

Edit `skills/clearcopy/SKILL.md` in this repository. Installed skills are copies and do not update automatically. To update a copy installed with GitHub CLI, run:

```sh
gh skill update clearcopy
```

Version-pinned installations require reinstalling with a new pin. See the [GitHub CLI update reference](https://cli.github.com/manual/gh_skill_update).
