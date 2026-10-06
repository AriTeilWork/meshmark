# Architecture

## Core invariant

**Workspace data is durable; indexes are disposable.**

Deleting Meshmark's generated index/database must never destroy user-authored workspace content. The application must be able to rebuild derived state from durable workspace data.

## Initial layers

```text
React / TypeScript UI
        |
     Tauri IPC
        |
      Rust core
   /      |      \
Files   SQLite    Git
        + FTS5
```

## Editor model

The visual editor should use a structured document model rather than treating rendered Markdown as the only canonical editing representation. Import/export must remain first-class so users are not trapped in an opaque database.

## Entity model

Meshmark aims to model documents, issues, requirements, projects, references, meetings, and other structured objects through a common identity/property/relation layer.

A conceptual starting point:

```text
Entity
- id
- type
- title
- properties
- relations
- content
```

The exact on-disk representation is intentionally deferred until ADRs establish round-trip, portability, Git-diff, and rich-editing requirements.
