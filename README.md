# Meshmark

**Meshmark** is a local-first workspace for technical knowledge, documents, and projects.

The long-term goal is to combine rich technical writing, linked knowledge, issue/project management, and Git-backed history in one extensible desktop application without locking users into a proprietary file silo.

## Product principles

- **Local-first** — your workspace remains usable without a cloud service.
- **User-owned data** — files are the durable source of truth; indexes are rebuildable.
- **Git-friendly history** — versioning should be useful even to people who do not know Git.
- **Rich technical writing** — visual editing, Markdown/source editing, math, code, diagrams, citations, and export.
- **Everything is connected** — documents, issues, requirements, projects, sources, and other entities can reference each other.
- **Extensible by design** — advanced features should grow through a permissioned plugin API instead of bloating the core.

## Planned stack

- Tauri 2
- Rust
- React + TypeScript + Vite
- ProseMirror
- CodeMirror 6
- SQLite + FTS5
- KaTeX
- dnd-kit
- Git/libgit2 integration
- Typst for high-quality document output
- Yjs later for optional collaboration

The dependency policy prefers permissive licenses such as MIT, Apache-2.0, BSD, and public-domain software wherever practical.

## Status

Meshmark is at **M0 — Foundation**. The architecture and data model are intentionally being defined before the application surface expands.

See [ROADMAP.md](ROADMAP.md) and [docs/architecture/README.md](docs/architecture/README.md).

## License

Meshmark Community Edition is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](LICENSE).

Commercial licensing may be offered separately for organizations that require different terms.

External contributions are accepted under the terms described in [CLA.md](CLA.md). The CLA is intended to preserve the project's ability to offer both AGPL and commercial licensing; it should receive legal review before broad external contribution is enabled.
