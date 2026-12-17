# Viora Studio Skills

Reusable agent skills for Viora Studio projects.

## Available Skills

| Skill | Description |
| --- | --- |
| [`pt-pt-content-style`](skills/pt-pt-content-style/SKILL.md) | European Portuguese (pt-PT) spelling, vocabulary and UI capitalisation conventions. |

## Installation

Install the available skills with the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add viora-studio/skills
```

Install only the European Portuguese content style skill:

```bash
npx skills add viora-studio/skills --skill pt-pt-content-style
```

## Usage

Ask your agent to use the `pt-pt-content-style` skill to review or write Portuguese copy. For example:

> Use the pt-pt-content-style skill to review all Portuguese translations and UI text in this project, correcting spelling and capitalisation without changing application behaviour.

Each skill lives under `skills/<skill-name>/SKILL.md` and follows the Agent Skills format.
