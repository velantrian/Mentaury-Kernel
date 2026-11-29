# 🪁 Mentaury-Kernel

## 👋 Назначение за 30 секунд

> 🪁 **Спецификация безопасного обмена смыслом между Native Kernel и Mentaury Soul.**
>
> **Зачем:** При переходе сведений между компонентами могут теряться источник, неопределённость и авторство. Mentaury-Kernel определяет, что должно оставаться явным.
>
> **Пример:** Переданная интерпретация не должна незаметно стать проверенным убеждением или автобиографической памятью другого компонента.
>
> **Границы:** Архитектура и ограниченные проверки соответствия; общего когнитивного runtime нет.

> **Технологически нейтральная спецификация композиции для безопасного семантического взаимодействия между 🧬 Velantrim Native Kernel и 🌀 Mentaury Soul.**

Mentaury-Kernel определяет **правила композиции**, а не создаёт третью когнитивную систему. Его задача — сохранять смысл, provenance, неопределённость, scope, явно объявленные потери, identity attribution и границы полномочий, когда информация пересекает независимо управляемые домены.

[🇬🇧 English version](README.md)

## 📌 Статус

- **Document envelope:** `DRAFT v0.2.4 · DOCUMENT_RECONCILIATION_ONLY`
- **Semantic architecture baseline:** `v0.2.3`
- **Стадия репозитория:** `SPECIFICATION_BOOTSTRAP_ONLY`
- **Архитектура:** `ARCHITECTURE_ONLY · TECHNOLOGY_NEUTRAL`
- **Runtime-код:** `NONE`
- **Executable conformance:** `CAPABILITYPORT PROFILE V0 · IMPLEMENTED ON main · PROFILE STATUS DRAFT`
- **Cognition runtime:** `NONE`
- **Truth / identity / action authority:** `NONE`
- **Production authority:** `NONE`

`v0.2.4 ≠ новый semantic Canon`

### 🧭 Полномочия документации

Модель [MK-DOC-AUTH-01 v0.1](docs/DOCUMENTATION_AUTHORITY.md) действует: [явное утверждение владельца](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252819348), PR #26 объединён, [сверка с Notion проверена](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252886881). Она заменяет переходное правило NOTION-FIRST только в области управления документацией.

Notion хранит утверждённые владельцем смысловой замысел и концептуальную архитектуру; GitHub — факты о репозитории и явно утверждённые версионированные инженерные спецификации в их границах. Ни merge, ни успешный CI не превращают новое смысловое правило в Canon. При расхождении нужно сохранить обе версии, зафиксировать конфликт и не применять спорную интерпретацию до явного решения владельца.

## 🧭 Основная граница

```text
🧬 Velantrim Native Kernel
        │
        │ versioned meaning / continuity material
        ▼
🌉 Semantic Continuity Port
        │
        ▼
🌀 Mentaury Soul

🪁 Mentaury-Kernel
= composition invariants
≠ cognition
≠ truth authority
≠ identity authority
≠ runtime coordinator
```

### Базовые законы

```text
COMPOSITION ≠ COGNITION
INTEGRATION ≠ AUTHORITY TRANSFER
REPRESENTATION ≠ REALITY / TRUTH
TRANSPORT SUCCESS ≠ SEMANTIC APPROVAL
DELIVERED ≠ TRUE ≠ IDENTITY_ADMITTED
SHARED HISTORY ≠ SAME CURRENT IDENTITY
RECORD MERGE ≠ IDENTITY MERGE
SOURCE UPDATE ≠ AUTOMATIC COMPOSITION UPDATE
```

## ⚖️ Владение доменами

| Контур | Владеет | Не владеет |
|---|---|---|
| 🧬 **Velantrim Native Kernel** | epistemic-history semantics: provenance, uncertainty, accountable revision / retention / loss | cognition, identity admission, consent, relationship truth |
| 🌀 **Mentaury Soul** | cognition-domain и identity-domain semantics | переписыванием upstream provenance или автоматическим повышением claim до truth |
| 🌉 **Continuity Port** | transport, version / compatibility checks, structural validation, declared loss, bounded receipts | truth, identity, consent, action decisions |
| 🪁 **Mentaury-Kernel** | composition invariants, authority boundaries, cross-system threat model, conformance specification | внутренними алгоритмами, superior authority, runtime coordination |
| 🏛️ **Governance** | bounded authorization / admission procedures соответствующего проекта | автоматической truth- или identity-content authority |

## 🧬 Технологическая нейтральность

Mentaury-Kernel намеренно **не привязан** к конкретному вычислительному субстрату или современному AI-стеку.

Он не требует и не канонизирует:

- конкретную LLM или семейство моделей;
- prompts или механику context window;
- embeddings или vector database;
- graph database;
- RAG;
- конкретный язык программирования;
- конкретный storage engine;
- agent framework;
- конкретное устройство или среду выполнения.

Будущая реализация может использовать такие технологии, но они остаются **implementation profiles**, а не Canon Mentaury-Kernel.

## 🚫 Что не является целью

Mentaury-Kernel — это **не**:

- третий production-runtime;
- Cognition Engine;
- Identity Engine;
- Truth Gate;
- autonomous loop или scheduler;
- архитектура базы данных или graph;
- зеркало live GitHub / CI статуса соседних проектов;
- утверждение о сознании, жизни, sentience или AGI.

## 🔬 Дисциплина включения

Новый invariant может войти сюда только если одновременно:

1. он относится к **cross-domain composition**;
2. без него существует конкретный semantic / authority / provenance / scope / loss failure;
3. существующие invariants этот failure не покрывают;
4. правило можно выразить минимальной technology-neutral границей;
5. оно не описывает внутреннее cognition Mentaury Soul или внутренний epistemic-history mechanism Native Kernel.

```text
ARCHITECTURAL FIT ≠ ARCHITECTURAL NECESSITY
IMPORTANT IDEA ≠ MENTAURY-KERNEL RESPONSIBILITY
```

## 📚 Структура репозитория

```text
README.md
README.ru.md

docs/
├── AI_CONTEXT.md
├── CURRENT_STATUS.md
├── DOCUMENTATION_AUTHORITY.md
├── AUDIT_AND_FUTURE_WORK.md
├── GITHUB_GOVERNANCE_RUNBOOK.md
├── FOUNDER_ORIGIN_AND_LINEAGE.md
├── ARCHITECTURE.md
├── PROVENANCE_MATRIX.md
├── COMPOSITION_INVARIANTS.md
├── THREAT_MODEL.md
├── CONFORMANCE_SCENARIOS.md
├── NEUTRALITY_TEST_SCENARIO.md
├── research/README.md
├── research/EITI_COMPOSITION_RESEARCH_INPUT.md
├── research/HISTORY_PROVENANCE_BOUNDARY_REFINEMENT_2026_09_18.md
├── spec/CAPABILITY_PORT_V0_1.md
└── spec/CAPABILITY_PORT_EXECUTABLE_PROFILE_V0.md

conformance/          # bounded validators; no runtime execution
tests/                # deterministic conformance tests
.github/workflows/    # exact-revision conformance CI

.github/
└── pull_request_template.md
```

Для AI/contributor navigation начинай с [`docs/AI_CONTEXT.md`](docs/AI_CONTEXT.md). Future-work ledger — только orientation surface и сам по себе не разрешает реализацию.

## 🚦 Текущая инженерная граница

Этот репозиторий создаётся прежде всего как **specification repository**. Сначала здесь фиксируются документация, conformance definitions, provenance records и governance boundaries.

Сам факт создания репозитория **не** разрешает runtime implementation, wire protocol, выбор базы данных, model integration, executable autonomy или production deployment.

Перед любым изменением см. [`docs/CURRENT_STATUS.md`](docs/CURRENT_STATUS.md).

---

### 🏁 North Star

> Mentaury-Kernel не создаёт интеллект, identity или truth. Он определяет условия, при которых независимо управляемые системы могут обмениваться смыслом без молчаливой потери provenance, uncertainty, semantic distinctions и authority boundaries.

## Лицензия

Оригинальный код, спецификации и опубликованная документация этого репозитория распространяются по [Apache License 2.0](LICENSE) (`Apache-2.0`) в пределах прав, которыми проект обладает для их лицензирования. На сторонние материалы продолжают действовать их собственные права и уведомления. Лицензия не распространяется автоматически на внешние материалы по ссылкам, закрытые исследовательские документы или другие репозитории. Она не предоставляет дополнительных прав на товарные знаки сверх условий лицензии и не устанавливает semantic Canon или runtime authority.

Решение владельца: [Issue #2](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252527572).
