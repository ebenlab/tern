# Tern

A local-first operating system and fleet control plane for human-agent systems.

> **Status:** Architecture phase. Tern does not yet have a public runtime or OS release.

Tern is an umbrella project:

- **Tern Core** — runtime-neutral fleet protocol, policy, state, and node supervision.
- **Tern Fleet** — self-hosted PWA/CLI for agents, nodes, approvals, budgets, traces, and audit.
- **Tern OS** — a future signed, immutable reference-appliance image.
- **Tern Store** — open OCI/Wasm catalog with local trust and capability policy.
- **Tern Relay** — optional hosted, end-to-end encrypted connectivity.
- **Tern Device** — first a headless reference appliance; touch hardware later.

The first target is an installable Rust-based Tern Core and Fleet on existing Linux, with a headless reference appliance, a Hermes adapter, rootless OCI workloads, sandboxed Wasm components, and end-to-end action tracing.

## Architecture

Read [RFC 0001 — Tern: Platform, Fleet, OS, and Device Architecture](docs/architecture/TERN-ARCHITECTURE-RFC.md).

## Principles

- Local authority; hosted services are optional.
- Runtime-neutral; Hermes, Claude, Codex, and future harnesses integrate through adapters.
- Open ingestion, gated activation.
- Metadata and redacted traces by default; encrypted payload capture is opt-in.
- Signed artifacts, explicit capabilities, least privilege, and rollback-capable updates.
- Portable software first; custom OS depth must be earned by measured requirements.

## License

Apache License 2.0. The Tern name and marks will be governed separately by a forthcoming trademark policy.
