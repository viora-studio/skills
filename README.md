# Viora Studio Skills

Reusable agent skills for Viora Studio projects.

## Available Skills

| Skill | Description |
| --- | --- |
| [`pt-pt-content-style`](skills/pt-pt-content-style/SKILL.md) | European Portuguese (pt-PT) spelling, vocabulary and grammar conventions. |
| [`ui-capitalisation`](skills/ui-capitalisation/SKILL.md) | Title Case for short UI labels and Sentence case for longer headings and descriptions. |
| [`clean-code-craft`](skills/clean-code-craft/SKILL.md) | Readable, well-structured code with consistent formatting, meaningful naming and maintainable organisation. |

## Installation

Install the available skills with the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add viora-studio/skills
```

Install only the European Portuguese content style skill:

```bash
npx skills add viora-studio/skills --skill pt-pt-content-style
```

Install only the UI capitalisation skill:

```bash
npx skills add viora-studio/skills --skill ui-capitalisation
```

Install only the clean code craft skill:

```bash
npx skills add viora-studio/skills --skill clean-code-craft
```

## Usage

Ask your agent to use the `pt-pt-content-style` skill to review or write Portuguese copy. For example:

> Use the pt-pt-content-style skill to review all Portuguese translations and UI text in this project, correcting spelling and terminology without changing application behaviour.

Use `ui-capitalisation` to standardise headings, buttons, navigation and labels independently of language corrections. For example:

> Use the ui-capitalisation skill to apply Title Case to short UI labels and Sentence case to descriptions.

Use both `pt-pt-content-style` and `ui-capitalisation` when a Portuguese UI requires both language and capitalisation corrections.

Use `clean-code-craft` when writing, refactoring or reviewing code. For example:

> Use the clean-code-craft skill to refactor this module for readability, preserving its behaviour and following existing project conventions.

Each skill lives under `skills/<skill-name>/SKILL.md` and follows the Agent Skills format.
