# ADR-0001: Local-first foundation

**Status:** Accepted  
**Date:** 2026-10-06

## Context

Meshmark is intended to remain useful without a hosted service and to give users direct ownership of their workspace data.

## Decision

The desktop application will be local-first. Durable workspace content must live outside any rebuildable application index. SQLite may store search/index/query acceleration and derived relationships, but the workspace must remain recoverable when that database is removed.

Cloud synchronization and collaboration are optional later layers rather than prerequisites for normal editing.

## Consequences

- Offline operation is a core requirement.
- Sync cannot become the canonical owner of user content.
- Schema migrations must prioritize recoverability and exportability.
- The project must define conflict semantics before adding multi-device editing.
