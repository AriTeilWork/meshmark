# Meshmark Roadmap

## M0 — Foundation

- [x] Project identity
- [x] AGPL-3.0 Community Edition licensing
- [x] Contributor licensing baseline
- [x] Product principles
- [x] Architecture decision records
- [ ] Tauri + React + TypeScript scaffold
- [ ] Rust workspace core
- [ ] CI for formatting, linting, tests, and license checks
- [ ] Initial document/entity schema

## M1 — Local Workspace

- Open/create a workspace
- File explorer
- Create, rename, move, and delete content
- Autosave
- Filesystem watcher
- Tabs and recent documents
- Command palette and keyboard shortcuts
- SQLite index that can be completely rebuilt from workspace data

## M2 — Rich Editor

- ProseMirror-based visual editor
- Paragraphs, headings, formatting, lists, checklists, tables, links, images, code, quotes, and callouts
- Slash commands
- CodeMirror source/code editing
- Visual and source-oriented editing modes

## M3 — Knowledge Engine

- Wiki-style links
- Backlinks
- Tags and typed properties
- Full-text search with SQLite FTS5
- Entity relations
- Graph view

## M4 — Projects and Issues

- Typed issue entities
- Status, priority, assignee, project, and relationships
- Table/list views
- Kanban board
- Convert selected document content into an issue
- Same entity represented consistently across document, board, graph, and search

## M5 — Git History

- Workspace Git integration
- Human-friendly timeline
- Visual diffs
- Snapshots and restore
- Optional advanced Git controls

## M6 — Technical Writing

- LaTeX-style math input and KaTeX rendering
- Citations and bibliography
- Cross-references
- Table of contents
- DOCX/Markdown/HTML/LaTeX export
- Typst/PDF export pipeline

## M7 — Plugin Platform

- Permissioned plugin manifest
- Commands
- Blocks
- Views
- Sidebars
- Importers/exporters
- Plugin SDK and starter template

## M8 — Power Features

- Canvas/whiteboard
- PlantUML and diagram integrations
- Queries and computed views
- Charts and timelines
- Embedded files/PDFs
- Sandboxed code/notebook blocks
- Templates and daily notes

## M9 — Optional Sync and Collaboration

- Remains fully usable offline
- Optional first-party sync
- Self-hostable sync option
- Conflict handling
- Collaboration/presence later via CRDTs

## M10 — Commercial Layer

The Community Edition remains open source. Potential paid offerings may include managed sync, hosted collaboration, enterprise administration, SSO, support, and separate commercial licensing.
