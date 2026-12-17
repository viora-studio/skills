---
name: pt-pt-content-style
description: Write, review, translate, and standardise European Portuguese (pt-PT) user-facing copy with AO90 spelling and consistent UI capitalisation. Use for Portuguese translation files, headings, buttons, labels, navigation, descriptions, validation messages, notifications, and documentation across applications.
---

# European Portuguese Content Style

Apply the following two policies together when creating or revising Portuguese copy. This is a project-specific style convention, not a rule that Portuguese grammar requires Title Case.

## 1. European Portuguese (pt-PT)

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

## 2. UI capitalisation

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
| Inactivo | Inativo |
| Secção | Secção |

Use Sentence case for full sentences, questions, instructions, descriptive subtitles, explanatory text, errors, notification bodies, paragraphs and longer headings that exceed two principal words. Preserve normal punctuation and capitalisation for proper nouns, brands, acronyms and identifiers. Never capitalise a string mechanically just because it is short: use its UI role and context.

Keep these examples unchanged:

- Analisa a receita, os serviços, a equipa e a evolução dos clientes.
- Gere as marcações e os horários da tua equipa.
- Não foi possível concluir o pagamento.
- Queres eliminar este serviço?
- Adicionar um novo método de pagamento
- A tua subscrição está ativa.

Use explicit source text; do not implement this convention through global CSS text-transform, automatic case conversion, or a blanket search-and-replace.

## Workflow

1. Inspect project instructions, locale configuration, translation resources and component usages to determine the language and role of each string. When asked for a full review, cover every application and package, including visible UI, validation, accessibility labels, email templates, notifications and Portuguese documentation.
2. Restrict changes to Portuguese copy in scope. Correct spelling and terminology first, then apply the capitalisation policy according to each string's actual role. Check shared translation keys in all their contexts; if a string serves incompatible roles, report the conflict rather than silently breaking another context.
3. Preserve translation keys, placeholders, interpolation syntax, ICU plural/select branches, escaped characters, links, Markdown/HTML structure, product names, code identifiers, API paths and business logic. Do not translate other locales, create a Portuguese translation for non-Portuguese content unless asked, or edit user-generated content. Use ordinary Sentence case in documentation prose.
4. Review the diff for unwanted pt-BR forms, dropped pronounced consonants, excessive capitalisation, inconsistent labels and changed string semantics. Run the project's relevant locale validation or tests where available.
5. For a review without requested edits, report issues and proposed corrections. For an implementation request, apply fixes and summarise the files changed, representative examples, checks performed and any unresolved linguistic or context ambiguity.
