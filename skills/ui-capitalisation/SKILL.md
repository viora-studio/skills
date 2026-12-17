---
name: ui-capitalisation
description: Standardise UI capitalisation using Title Case for short headings, buttons, labels and navigation with one or two principal words, and Sentence case for longer headings and explanatory prose. Use when creating or reviewing interface text, translations, or UI copy.
---

# UI Capitalisation

Use Title Case for short UI headings, buttons, navigation items, tabs, card titles, table headers, status labels and field labels with one or two principal words. Capitalise the first word and each principal word. Keep internal articles, prepositions, contractions and conjunctions lowercase (e.g. de, da, do, das, dos, em, no, na, para, por, com, e, ou, a, o). Count principal words, not connecting words.

| Before | After |
| --- | --- |
| Histórico de subscrições | Histórico de Subscrições |
| Receita recebida | Receita Recebida |
| Métodos de pagamento | Métodos de Pagamento |
| Nova marcação | Nova Marcação |
| Criar serviço | Criar Serviço |
| Definições da conta | Definições da Conta |
| Total de clientes | Total de Clientes |
| Guardar alterações | Guardar Alterações |
| Adicionar profissional | Adicionar Profissional |
| Visão geral | Visão Geral |
| Estado do pagamento | Estado do Pagamento |
| inativo | Inativo |
| Secção | Secção |

Use Sentence case for full sentences, questions, instructions, descriptive subtitles, explanatory text, errors, notification bodies, paragraphs and longer headings that exceed two principal words. Preserve normal punctuation and capitalisation for proper nouns, brands, acronyms and identifiers. Never capitalise a string mechanically just because it is short: use its UI role and context.

Keep these examples unchanged:

- Analisa a receita, os serviços, a equipa e a evolução dos clientes.
- Gere as marcações e os horários da tua equipa.
- Não foi possível concluir o pagamento.
- Queres eliminar este serviço?
- Adicionar um novo método de pagamento
- A tua subscrição está ativa.

This is a project-specific UI style convention, not a requirement of Portuguese grammar. Use explicit source text; do not implement this convention through global CSS text-transform, automatic case conversion, or a blanket search-and-replace.

## Workflow

1. Inspect the project's UI conventions, locale resources and component usages to identify the language and purpose of each string. When asked for a full review, cover all applications and packages.
2. Apply the capitalisation policy in context. For Portuguese, keep the connecting words listed above lowercase. For other languages, respect their own grammar and conventions; apply this style only to locales in scope. Do not translate or change spelling, terminology, or meaning as part of capitalisation; use the separate `pt-pt-content-style` skill for European Portuguese language corrections.
3. Check all usages of shared translation keys. If a string serves incompatible roles, report the conflict rather than silently breaking another context.
4. Preserve translation keys, placeholders, interpolation syntax, ICU plural/select branches, escaped characters, links, Markdown/HTML structure, branded spelling, code identifiers and application behaviour. Do not change user-generated content.
5. Review the diff for excessive capitalisation, inconsistent labels and changed string semantics. Keep ordinary Sentence case in documentation prose. Run relevant locale validation or tests when available.
6. For a review without requested edits, report issues and proposed corrections. For implementation, apply fixes and summarise files changed, examples, checks and unresolved context ambiguities.
