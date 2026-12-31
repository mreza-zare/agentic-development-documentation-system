---
name: documentation-impact
description: Assess and maintain project documentation after a specific change. Use when asked to determine documentation impact or update the affected project knowledge; not for initial documentation setup.
---

# Documentation impact

Follow the user's scope and repository instructions. Prefer English for documentation; another language may be used where needed for proper nouns or specific local terms. Preserve existing changes and read the documentation map, relevant current sources, applicable decisions and initiative plans, then inspect the change, connected implementation, schema, tests and configuration as needed.

In projects using the base structure, start at `docs/index.md`. Product behavior belongs in `docs/product.md`; technical structure and boundaries belong in `docs/architecture.md`, with module detail in linked sources (by default `docs/modules/<module>.md`). The root `AGENTS.md` or existing `CLAUDE.md` points agents to the index and maintenance workflow. Keep existing instruction files consistent when their pointers change; creating both is not required. Use existing sources if the project has not adopted this structure: a focused assessment does not authorize setup, file renames or a migration. Report structural gaps separately.

`docs/database.md` is required only when the repository owns or manages a database, its schema or migrations, or directly accesses a shared database with important data contracts. Repositories without that role, such as API-only frontends or stateless tools, do not need it. Update affected ownership, main entities and relationships, invariants, lifecycle, access and migration constraints, linking to authoritative schemas, migrations and any shared database owner's documentation instead of duplicating them. Keep architecture and index links accurate. If the change first introduces a database role, assess the conditional document within the requested scope; do not create an empty file or migrate unrelated documentation. In a legacy tree, maintain the existing equivalent source and report naming gaps separately.

Assess whether the change alters user or consumer behavior, architecture or module boundaries, data invariants, operations, durable decisions, or an initiative's execution context. Update only affected sources within authorized scope. Follow shared contracts to their owner and check relevant consumers; report inaccessible repositories and specific follow-up rather than asserting they were updated. Distinguish actual behavior, intent, plans and history. Investigate conflicts and report unresolved uncertainty; do not infer rationale or silently change a requirement to match potentially defective code.

Keep exact schema details in their authoritative source. Preserve historical documents and superseded decisions; if a durable decision changes, link its successor and update current truth separately. Update plans only for material initiative changes. An internal change with no semantic impact can require no documentation edits; state why.

Keep `docs/index.md` (or the existing map) complete when documents are added, renamed, removed or change status, including sources outside the documentation directory. Check changed links, status pointers and material claims against evidence. Review the diff for sensitive data and preserve unrelated work. Report the impact decision, files changed, checks, unresolved conflicts and any unverified consumers. Do not claim a spot check verifies the entire system.
