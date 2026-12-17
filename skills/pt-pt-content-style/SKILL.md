---
name: pt-pt-content-style
description: Write, review, translate, and standardise European Portuguese (pt-PT) copy with AO90 spelling, natural European terminology, and consistent grammar. Use when writing or correcting Portuguese translations, interfaces, notifications, validation messages, emails, and documentation.
---

# European Portuguese (pt-PT)

Write natural Portuguese as used in Portugal, following the 1990 Orthographic Agreement (AO90). Never convert copy to Brazilian Portuguese (pt-BR).

Remove silent consonants only where the resulting spelling is valid for European Portuguese. Do not remove every c or p before another consonant. Preserve accepted European forms already used consistently in the project; where variants exist, prefer the project's established valid spelling.

| Avoid | Prefer |
| --- | --- |
| Activo / Inactivo | Ativo / Inativo |
| Activar / Desactivar | Ativar / Desativar |
| Actualizar / Actualização | Atualizar / Atualização |
| Acção | Ação |
| Projecto | Projeto |
| Objectivo | Objetivo |
| Seleccionar | Selecionar |
| Correcção | Correção |
| seção | secção |
| contato | contacto |
| fato (meaning fact) | facto |
| usuário | utilizador |
| equipe | equipa |
| registro | registo |
| arquivo (meaning a computer file) | ficheiro |
| tela (meaning a screen) | ecrã |
| senha (meaning an account password) | palavra-passe |
| celular (meaning a mobile phone) | telemóvel |
| assinatura (meaning a service subscription) | subscrição |
| salvar (meaning save a file or settings) | guardar |
| gerenciar | gerir |
| excluir (meaning remove an item) | eliminar |
| compartilhamento | partilha |

The examples are illustrative, not a global replacement dictionary. Respect context and meaning: "assinatura" is valid for a signature, for example. Preserve forms such as **secção**, **contacto**, **facto**, **impacto**, **opção**, **receção** and **aspeto** in their appropriate contexts. Do not turn valid words into invalid ones by deleting pronounced consonants. Where pronunciation or spelling is uncertain, consult the official Vocabulário Ortográfico do Português or a dictionary configured for European Portuguese with AO90; preserve the existing valid form if alternatives are accepted.

Prefer concise, natural, consistent product terminology. Maintain the project's established form of address (e.g. informal "tu" or impersonal wording). Avoid unnecessarily changing the voice, register, or meaning.

## Workflow

1. Inspect project instructions, locale configuration, translation resources and component usages to determine the language and context of each string. When asked for a full review, cover every application and package, including visible UI, validation, accessibility labels, email templates, notifications and Portuguese documentation.
2. Restrict changes to Portuguese copy in scope. Correct spelling, grammar, terminology and naturalness. Preserve the existing capitalisation convention; use the separate `ui-capitalisation` skill only when requested or required by project instructions.
3. Preserve translation keys, placeholders, interpolation syntax, ICU plural/select branches, escaped characters, links, Markdown/HTML structure, product names, code identifiers, API paths and business logic. Do not edit other locales or user-generated content unless explicitly requested.
4. Review the diff for unwanted pt-BR forms, dropped pronounced consonants, inconsistent terminology and changed string semantics. Run the project's relevant locale validation or tests where available.
5. For a review without requested edits, report issues and proposed corrections. For implementation, apply fixes and summarise changed files, examples, checks and unresolved linguistic ambiguities.
