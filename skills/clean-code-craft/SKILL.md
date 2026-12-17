---
name: clean-code-craft
description: Enforces readable, deliberately formatted, well-structured code with consistent whitespace, meaningful variable names, and maintainable organization. Use whenever writing, editing, refactoring, or reviewing code.
---

# Clean Code Craft

Write code as if another developer will need to understand, maintain, and extend it. The goal is not merely to make code work. The goal is to make it clear, consistent, and pleasant to read.

## Core principles

- Prefer clarity over cleverness and compactness.
- Never compress code just to reduce line count.
- Avoid cramped, visually flat code. Use whitespace to make structure obvious.
- Follow the language's established style guide and the repository's formatter and linter.
- Match existing project conventions when they are reasonable.
- Do not introduce abstractions or layers without a real benefit.
- Preserve behaviour unless the task explicitly requires changing it.

## Formatting and spacing

- Use blank lines to separate distinct logical steps, not randomly between every line.
- Keep related statements together and separate unrelated operations.
- Put one statement per line. Avoid multiple declarations or operations on the same line.
- Use consistent indentation throughout a file.
- Break long expressions, argument lists, chained calls, and conditions across multiple lines when that improves readability.
- Keep braces and block structure consistent with the language and project conventions.
- Avoid deeply nested code. Use early returns or small helper functions when they make the flow easier to follow.
- Do not add excessive blank lines or decorative formatting.

## Variables and declarations

- Give variables meaningful names that explain their purpose.
- Avoid vague names such as `x`, `tmp`, `data`, `value`, or `obj` unless their meaning is obvious from a very small scope.
- Group declarations by purpose and keep each declaration close to its first use.
- Avoid declaring unrelated variables together.
- Prefer immutable declarations when reassignment is unnecessary.
- Use the narrowest practical scope for variables.
- Avoid magic numbers and unexplained string literals. Extract named constants when they represent meaningful configuration or repeated values.
- Do not create constants for trivial values that are clearer inline.
- Keep naming consistent with the project.

## Functions and methods

- Give each function one clear responsibility.
- Use names that describe the action or result.
- Keep functions focused and reasonably short. Split them when doing so improves understanding, not merely to meet an arbitrary line count.
- Separate validation, main logic, and side effects when that makes the flow clearer.
- Avoid long parameter lists. Use an options object or suitable type when it genuinely improves clarity.
- Avoid hidden side effects and surprising mutations.
- Make return paths easy to follow.

## File and code organization

- Keep imports grouped and ordered according to project conventions. Remove unused imports.
- Organize files predictably: imports, types/constants, main implementation, and supporting helpers, adapted to the language and framework.
- Put related code together.
- Separate responsibilities when a file becomes difficult to navigate, but do not split code into tiny files without a reason.
- Keep types, interfaces, enums, and constants near the code that owns or uses them unless the project has a shared convention.
- Avoid duplicated logic. Extract shared code only when the abstraction remains simple and meaningful.

## Comments and readability

- Let names and structure explain the code.
- Add comments to explain intent, constraints, non-obvious decisions, or workarounds.
- Do not add comments that merely repeat the code.
- Remove outdated or misleading comments when editing.
- Use documentation comments where project conventions require them.

## Language and framework awareness

- Match language and framework idioms instead of forcing one style everywhere.
- In TypeScript, use useful types and avoid unnecessary `any`.
- In React, keep components focused, separate complex logic when appropriate, and avoid unnecessary abstraction layers.
- In Java and C#, use clear access boundaries, suitable types, and established naming conventions.
- In Python, follow PEP 8 unless the project specifies otherwise.
- In CSS, group related rules and use design tokens or variables for repeated values when appropriate.
- In configuration files, preserve the format and conventions expected by the tool.

## When modifying an existing project

1. Inspect nearby files before changing code.
2. Follow repository conventions where reasonable.
3. Avoid reformatting unrelated files or creating noisy diffs.
4. Keep the change focused on the requested task.
5. Run relevant formatters, linters, type checkers, or tests when available.
6. Review the final diff for cramped formatting, inconsistent naming, unused declarations, duplication, and unrelated changes.

## Final quality check

Before finishing, verify that:

- The code is easy to scan from top to bottom.
- Related statements are grouped and separate concerns have breathing room.
- Variables and functions have clear, consistent names.
- Declarations are sensibly grouped and scoped.
- Long lines and dense expressions have been made readable where useful.
- There are no unnecessary one-liners, unexplained values, or unused variables.
- Formatting matches the rest of the project.
- The implementation is not overengineered.

The final result should feel deliberately crafted: clean, balanced, readable, and maintainable — never code dumped onto the page.
