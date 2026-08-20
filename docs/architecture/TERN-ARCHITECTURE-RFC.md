# RFC 0001 — Tern: Platform, Fleet, OS, and Device Architecture

**Status:** Proposed for owner review  
**Owner:** Daniel Kobina  
**Repository:** [`ebenlab/tern`](https://github.com/ebenlab/tern)  
**License posture:** Apache-2.0 core and protocol; Tern marks reserved; paid hosted relay and support  
**Last updated:** 2026-08-20  
**Implementation scope:** This RFC defines boundaries and proof gates. It does not authorize production deployment, hardware purchase, or an app-store launch.

---

## 1. Executive decision

Tern should **not begin as a Linux distribution fork** and should **not use AOSP as its universal base**.

Tern should begin as a local-first, runtime-neutral agent-fleet platform that installs on existing Linux and ships simultaneously as a small reference appliance. The product earns the name **Tern OS** when it is delivered as a signed, recoverable, immutable appliance image. The portable software beneath it remains useful without Tern-branded hardware.

The umbrella has six layers:

1. **Tern Core** — the Rust domain runtime, protocol, policy, state, node supervision, and adapter SDK.
2. **Tern Fleet** — the self-hosted control plane, PWA/CLI, desired-state management, approvals, budgets, and audit explorer.
3. **Tern OS** — a signed immutable Linux appliance image built from an upstream foundation selected by a measured spike.
4. **Tern Store** — an open catalog and trust policy for OCI and Wasm artifacts; distribution is registry-neutral.
5. **Tern Relay** — an optional hosted, end-to-end encrypted connectivity service that is not the source of truth and cannot read full local traces by default.
6. **Tern Device** — first a headless reference appliance built from an off-the-shelf x86/ARM mini-PC; later a separate touch-oriented hardware profile.

The first credible public release must prove:

- Tern Core and Fleet install on existing Linux;
- one headless reference appliance image boots and recovers;
- Hermes integrates through a first-party adapter without becoming Tern's core;
- OCI workloads and sandboxed Wasm components launch under explicit capability policy;
- one request can be traced from human intent through agents, models, tools, approvals, artifacts, and outcome;
- the same protocol and workload manifest work across one control-plane installation and 1–10 nodes / up to roughly 100 agents;
- signed automatic updates pass health checks and roll back on failure.

This architecture preserves the Eben Labs definition of sovereignty: an operator can inspect, change, fork, transfer, and continue running the system without permission from Tern or Eben Labs.

---

## 2. What is observed, accepted, proposed, and assumed

### 2.1 Observed

- `https://github.com/ebenlab/tern` was available, then created as a public repository on 2026-08-20.
- The repository has an Apache-2.0 `LICENSE`, `main` branch, and the description: “A local-first operating system and fleet control plane for human-agent systems.”
- Eben Labs already operates multiple agent profiles across Hermes, Claude, GPT, and local models.
- A 24-hour usage audit required joining Hermes logs, five Hermes SQLite stores, Claude JSONL, and a Kanban database. No single runtime held the complete trace.
- The existing Eben Labs strategy keeps one durable control plane and treats other hosts as execution planes.
- Hermes is MIT licensed and already provides model routing, tools, skills, channels, delegation, profiles, and durable queues, making it a valuable adapter and bundled application rather than a required substrate.

### 2.2 Accepted through the owner interview

- First wedge: agent fleet runtime and control plane that installs on existing Linux.
- First hardware: a small always-on headless reference appliance; touch hardware follows later.
- First operator: technical individuals and small teams.
- First scale: 1–10 nodes and up to roughly 100 agents.
- Compatibility: Linux/OCI applications plus sandboxed Wasm components.
- Control: self-hosted local control plane with an optional hosted relay.
- Interface: web/PWA console plus CLI; appliance may run headless.
- Runtime strategy: runtime-neutral core; first-party Hermes adapter; optional Kubernetes/K3s backend.
- Ecosystem: open ingestion, gated activation; signatures, provenance, and capability approval before execution.
- Telemetry: metadata and redacted summaries by default; encrypted full payloads are opt-in, quota-bound, and retained under policy.
- Node compromise: identity and revocation must limit lateral movement in v1; hardware attestation and strong post-root guarantees are deferred.
- Repository: one public monorepo initially; split only when trust, permissions, or release cadence demand it.
- Updates: signed automatic A/B-style updates with health checks and rollback.
- Human identity: one owner plus scoped operator/viewer roles; multi-tenant isolation comes later.
- Licensing/business: Apache-2.0 core/protocol, reserved trademark, paid hosted relay and support.
- Appliance OS foundation: run a measured spike before selecting bootc/Fedora, Yocto, Kairos, Ubuntu Core, or another upstream.

### 2.3 Proposed by this RFC

- Rust is the default language for privileged and long-lived Tern services, not a requirement for every UI or third-party app.
- Wasm Component Model is the default third-party extension ABI.
- Rootless OCI is the compatibility tier for existing native Linux agents and services.
- OCI registries are the distribution transport for OCI and Wasm artifacts.
- Cedar is the initial authorization policy language.
- W3C Trace Context supplies cross-process correlation; Tern owns agent/action/approval/audit semantics above it.
- SQLite/WAL plus a content-addressed encrypted blob store is sufficient for the first local control plane.
- Tern's audit stream is tamper-evident, not marketed as tamper-proof.

### 2.4 Assumptions to validate

- An off-the-shelf x86_64 or aarch64 mini-PC can satisfy the first appliance's Secure Boot, storage, networking, and recovery requirements.
- A PWA can serve the first human interaction model without a native touch shell.
- Wasmtime and rootless OCI together cover enough real agent workloads to avoid privileged host execution as the default.
- The first 1–10-node fleet does not need a multi-node database or Kubernetes control plane.
- A simple Tern node PKI can remain SPIFFE-compatible without deploying the full SPIRE stack in v0.

---

## 3. The central challenge: Tern is a platform before it is an OS

The initial vision mixes four different portability claims:

1. “Run Tern services on Linux.”
2. “Run Tern in an OCI container.”
3. “Run Tern extensions in WebAssembly.”
4. “Boot a complete Tern operating-system image.”

These are not equivalent.

A normal container is an isolated process that shares the host kernel; it is not a portable Linux machine with its own kernel.[12] A Wasm component imports typed interfaces; it does not receive Linux syscalls, `/proc`, cgroups, namespaces, arbitrary device access, or an ELF loader.[13] A bootable OS image owns the kernel, init system, bootloader integration, update path, and recovery model.

> **Education — portability has layers**
>
> “One Tern everywhere” should mean one source release, protocol, state schema, identity model, app manifest, policy semantics, and conformance suite. It should not mean one byte-identical binary or one execution mechanism on every target.

Tern therefore promises **behavioral and protocol portability**, while publishing target-specific artifacts:

- native Linux binaries for `x86_64` and `aarch64`;
- DEB/RPM packages where host integration matters;
- a rootless OCI control-plane image;
- Wasm components for portable third-party extensions;
- cloud/provider images derived from a signed OS release;
- a bootable Tern OS image for the appliance.

### 3.1 The “deepest layer” is not automatically the strongest foundation

A custom Linux distribution gives control, but also transfers responsibility for:

- kernel and userspace CVE response;
- package/source mirrors;
- board-support packages and firmware;
- bootloaders and installers;
- secure and measured boot;
- update signing and rollback;
- recovery media;
- hardware qualification;
- reproducible builds and SBOMs;
- years of support and field repair.

Those responsibilities do not create agent-fleet differentiation. They become justified only after Tern's runtime and appliance measurements prove that an upstream image cannot meet a signed requirement.

---

## 4. Product model and component boundaries

```mermaid
flowchart TB
    H[Human owner / operator / viewer]
    UI[Tern Fleet PWA + ternctl]
    CP[Tern Core control plane]
    RELAY[Optional Tern Relay\nopaque E2E routing]
    N1[Tern Node Supervisor]
    N2[Tern Node Supervisor]
    HERMES[Hermes adapter]
    OTHER[Claude / Codex / other adapters]
    OCI[Rootless OCI workloads]
    WASM[Wasm components]
    AUDIT[Audit + trace store]
    STORE[Tern Store catalog\nOCI registries]

    H --> UI --> CP
    CP <--> RELAY
    RELAY <--> N1
    CP <--> N2
    CP --> AUDIT
    STORE --> CP
    N1 --> HERMES
    N1 --> OTHER
    N1 --> OCI
    N1 --> WASM
    N1 --> AUDIT
    N2 --> OCI
    N2 --> WASM
    N2 --> AUDIT
```

### 4.1 Tern Core

Tern Core owns domain semantics, not hardware drivers or one model vendor:

- fleet, cohort, node, agent, runtime, task, release, and app identities;
- desired and reported state;
- model/provider budget accounting;
- human roles, approvals, and delegated intent;
- policy bundles and capability grants;
- release/admission manifests;
- trace and audit taxonomy;
- adapter interfaces;
- state migrations and compatibility.

Tern Core should run without direct root access.

### 4.2 Tern Fleet

Tern Fleet is the first user-facing product:

- node enrollment, inventory, and heartbeat;
- runtime/agent discovery;
- desired-state editor and rollout status;
- human-to-agent conversations and durable work;
- model/token/cost/quota views;
- trace waterfall and artifact lineage;
- approval inbox;
- policy and capability review;
- app install/upgrade/revoke;
- audit verification and export;
- health, storage, and update warnings.

The initial identity model is one owner plus scoped operators and viewers. Linux accounts are not sufficient because Tern authorization must cover remote sessions, apps, tools, models, and approvals across nodes.

### 4.3 Tern Node Supervisor

Every managed Linux host runs a small Rust supervisor:

- enrolls the node and rotates its identity;
- reports hardware, OS, runtime, and effective security features;
- verifies signed desired state;
- reconciles desired versus reported state;
- pulls artifacts by immutable digest;
- evaluates local policy before every privileged transition;
- launches and limits OCI or Wasm workloads;
- brokers narrowly scoped secrets and devices;
- records events to a local spool;
- survives temporary control-plane disconnection;
- updates and rolls back the node/appliance.

The supervisor is the enforcement point. A model request from the control plane is not trusted merely because it came from the control plane.

### 4.4 Tern Relay

The relay is optional and should be architecturally boring:

- outbound connections from control plane and nodes;
- rendezvous, queueing, and encrypted transport;
- minimal routing metadata;
- no authoritative fleet state;
- no plaintext prompts, tool payloads, secrets, or full traces by default;
- self-hostable protocol and implementation;
- replaceable by direct LAN, WireGuard/Tailscale, or customer infrastructure.

Paid relay/support can fund the project without making Tern dependent on a hosted service.

### 4.5 Tern Store

Tern Store is a catalog and trust layer, not a proprietary blob format:

- OCI registry references by digest;
- publisher identity and signature policy;
- provenance/SBOM/vulnerability metadata;
- capability requests and review status;
- release channels and revocation;
- mirrors and organization policy;
- local install decisions.

OCI defines an interoperable image format and distribution workflow, but OCI transport alone does not specify who may publish, whether a release is fresh, what an app may access, or how it should be sandboxed.[14]

---

## 5. Planes: keep authority separate from execution and evidence

### 5.1 Control plane

Owns:

- desired state and rollout state machines;
- human/API authorization;
- agent/runtime inventory;
- policy and schema versions;
- artifact references and admission policy;
- commands such as deploy, stop, drain, quarantine, rotate, and rollback;
- secret references, never general plaintext secret stores.

Does not own:

- host root;
- running processes;
- raw device access;
- arbitrary workload filesystem access;
- the only copy of audit evidence.

### 5.2 Execution plane

Each node owns:

- actual process/container/component lifecycle;
- local resource limits;
- local policy evaluation;
- artifact verification;
- health checks and rollback;
- local secret delivery;
- actual security-feature negotiation;
- truthful reported state.

Desired and reported state must never be conflated. “Deploy requested” is not “deployed.”

### 5.3 Data plane

Owns:

- event and OpenTelemetry ingestion;
- deduplication and backpressure;
- metrics, traces, operational logs, and audit stores with different retention;
- content-addressed payload blobs;
- export, verification, and checkpointing.

Operational telemetry may be sampled. Security-relevant audit events must not be sampled.

### 5.4 Security plane

Security is not a fourth server. It is a set of invariants across the other planes:

| Concern | Control-plane intent | Node enforcement | Evidence |
|---|---|---|---|
| Identity | Enrollment and trust policy | Short-lived node/workload credentials | Issuance, rotation, revocation events |
| Authorization | Signed Cedar policy/schema | Local decision before transition/tool/secret | Unsampled decision event |
| Artifact trust | Signer, builder, source policy | Verify digest/signature/provenance | Admission event and proof references |
| Sandbox | Versioned capability profile | Wasm/OCI limits and privilege broker | Effective profile and denials |
| Audit | Retention and witness policy | Hash-chain spool and signed checkpoint | Remote checkpoint and verifier state |

---

## 6. Runtime-neutral orchestration

### 6.1 Why not make Hermes the core?

**Case for Hermes:** it already has provider abstraction, tools, skills, memory, profiles, queues, channels, and delegation. Embedding it would create a much faster demonstration.

**Case against:** Tern would inherit one Python runtime's session model, tool schema, provider lifecycle, persistence choices, and release cadence. A fleet product meant to manage Hermes, Claude, Codex, and future runtimes cannot make one of those runtimes the authority for identity, policy, or audit.

**Decision:** ship a first-party Hermes adapter and optionally bundle Hermes as a built-in app. The adapter maps Hermes sessions, model calls, tools, queue tasks, approvals, and artifacts into Tern resources. Hermes remains independently upgradeable and replaceable.

### 6.2 Why Kubernetes is intriguing

Kubernetes controllers continuously compare current state with desired state and act to reduce the difference.[16] That reconciliation model is directly useful for fleets. Kubernetes also brings scheduling, secrets integration, health probes, declarative resources, RBAC, network policy, operators, and an enormous OCI ecosystem.

K3s packages a conformant Kubernetes distribution into a single binary/process with SQLite as its default datastore and a bundled container/network/storage stack, making it plausible on an appliance.[17]

### 6.3 Why Kubernetes is not the universal Tern core

- Pods are not agents.
- Kubernetes does not model prompts, conversations, model quotas, tool approvals, human delegation, or audit payload policy.
- It is Linux/container-centric and does not naturally represent a Tern PWA client, a future touch device, or pure Wasm component semantics.
- Requiring a cluster to manage 1–10 nodes raises operational and security complexity before the product needs it.
- Kubernetes RBAC and Tern capability policy solve different layers.

**Decision:** Tern has its own desired-state protocol and supervisor. Kubernetes is an optional execution backend:

- Tern may deploy OCI workloads as Kubernetes resources.
- A Tern Operator may map selected Tern releases/policies to CRDs.
- K3s may be one appliance spike, not a v0 dependency.
- Existing Talos or Kubernetes nodes remain valid Tern targets. Talos demonstrates the strength—and the deliberate narrowness—of an immutable API-managed Kubernetes-only OS.[10]

### 6.4 Adapter contract

Each runtime adapter must provide:

- runtime identity, version, and capability inventory;
- agent/session/task discovery;
- model request and token accounting;
- tool request/result events;
- approval and human-intent links;
- artifact and file-change references;
- cancellation, pause, and health where supported;
- explicit gaps where the runtime cannot provide an event or control.

Adapters may retain native IDs only in namespaced fields such as `hermes.session.id`; Tern trace IDs and resource URNs remain runtime-neutral.

---

## 7. Workload and application model

### 7.1 Three execution tiers

#### Tier A — Wasm components

Default for third-party extensions and built-in apps that do not need native Linux:

- no ambient filesystem, network, process, environment, device, or secret access;
- typed versioned WIT imports;
- explicit preopened directories and mediated HTTP;
- memory, fuel/epoch, output, concurrency, and storage limits;
- authorization at high-impact host calls;
- same component bytes on every conforming Tern Component Host.

The Component Model is explicitly designed for interoperable Wasm libraries, applications, and environments.[13] Wasmtime provides a useful sandbox foundation, but its own security model still requires careful host-interface design, limits, updates, and defense in depth.[15]

Best for:

- connectors;
- transforms;
- policy-aware tools;
- scheduled jobs;
- UI/backend extensions;
- deterministic workflows;
- portable agent logic whose dependencies compile to Wasm.

#### Tier B — Rootless OCI

Default compatibility tier for existing native Linux agents/services:

- rootless user namespace;
- read-only image/rootfs;
- explicit writable volumes;
- no container-engine socket;
- no new privileges and no capabilities by default;
- seccomp, cgroups v2, PID/memory/CPU/I/O/time quotas;
- Landlock restrictions where supported;
- mediated egress and secret broker;
- per-workload UID/storage/network identity.

Landlock is a stackable Linux Security Module that lets even unprivileged processes restrict ambient filesystem/network rights and add a sandbox layer.[23] Tern must report the effective Landlock ABI and degrade honestly on kernels that lack required controls.

Best for:

- Hermes, Claude/Codex bridges, browsers, build tools;
- model servers;
- databases;
- native libraries and existing Linux applications.

#### Tier C — privileged broker

Exception path for hardware and host integration:

- tiny separately packaged `tern-privd`;
- typed fixed methods only;
- no arbitrary root shell;
- exact path/device validation;
- local Cedar decision per call;
- idempotency, rate/size limits, and mandatory audit;
- separate identity and update cadence.

Best for:

- narrowly scoped network setup;
- specific device handoff;
- signed OS update activation;
- selected hardware controls.

### 7.2 Component interface

A first WIT package family could include:

- `eben:tern/app@1.x` — lifecycle, health, metadata, migration;
- `eben:tern/events@1.x` — filtered event subscription/emission;
- `eben:tern/kv@1.x` — namespaced durable storage with quotas;
- `eben:tern/http@1.x` — policy-mediated outbound requests;
- `eben:tern/secrets@1.x` — opaque secret handles;
- `eben:tern/models@1.x` — budgeted model invocation through approved routes;
- `eben:tern/tools@1.x` — typed tool invocation and approval state;
- `eben:tern/ui@1.x` — constrained declarative extension points.

The app ABI is the WIT contract and conformance suite, not Wasmtime's internal Rust API.

### 7.3 Tern app manifest

Each app release is immutable and digest-addressed:

```yaml
apiVersion: apps.tern.dev/v1alpha1
kind: TernApp
metadata:
  id: dev.eben.example
  version: 0.1.0
spec:
  artifact:
    kind: wasm-component # or oci-image
    digest: sha256:...
    mediaType: application/wasm
  compatibility:
    ternHost: ">=0.1,<0.2"
    wit:
      - eben:tern/app@1
      - eben:tern/http@1
  capabilities:
    requested:
      - type: network.http
        allow: ["api.example.com:443"]
        reason: "Retrieve approved source metadata"
      - type: storage.kv
        quota: 100MiB
  resources:
    memory: 256MiB
    cpu: 500m
    wallTime: 5m
  provenance:
    source: https://github.com/publisher/app
    sbom: oci://...@sha256:...
    attestation: oci://...@sha256:...
```

### 7.4 Open ingestion, gated activation

The store accepts artifacts from multiple registries and publishers. Installation is not the same as activation:

1. Fetch and hash the immutable bytes.
2. Verify publisher identity and signature.
3. Verify provenance/SBOM and local admission requirements.
4. Compare requested capabilities with policy.
5. Ask an owner/operator for grants not already approved.
6. Execute only by digest under the effective profile.

A developer mode may sideload unsigned artifacts, but it must be visually explicit, cannot auto-start after reboot by default, and must not be promotable to a production cohort without signing/provenance.

Traditional DEB/RPM/Nix packages remain valid inputs to the **OS/image build**, not equivalent Tern Store apps. Host package scripts execute with broad authority and cannot share the same trust semantics as a Wasm component.

---

## 8. Identity, authorization, and human intent

### 8.1 Identity hierarchy

Use distinct identities for distinct authorities:

- Human: owner, operator, viewer; passkey/OIDC-backed.
- Control plane: one fleet authority.
- Node: long-lived enrolled device identity.
- Supervisor: workload identity bound to the node.
- Deployment: app/runtime identity bound to release and policy.
- Ephemeral process: event/resource attribute, not a new long-lived principal.

SPIFFE defines standards for identifying software systems in dynamic heterogeneous environments.[21] Tern should use SPIFFE-shaped URIs and mTLS-compatible credentials from v0, while allowing the first small fleet to use a simpler embedded issuer instead of operating SPIRE immediately.

Example:

```text
spiffe://home.tern.local/node/01J...
spiffe://home.tern.local/workload/ternd/node/01J...
spiffe://home.tern.local/app/hermes/deployment/01J...
```

### 8.2 Human intent is not workload identity

A tool call should carry:

- the immediate workload identity;
- the originating human subject when applicable;
- a short-lived delegated capability/approval record;
- task/trace ID, audience, expiry, and policy digest.

This prevents “the agent was authenticated” from being misread as “the human approved this action.”

### 8.3 Cedar policy

Cedar separates authorization policy from application business logic and evaluates principal, action, resource, and context.[22] This maps cleanly to Tern:

```text
Can Human::"daniel" perform Action::"deploy"
on Fleet::"home" with Context{release, cohort, approval}?

Can Workload::"research-agent" perform Action::"tool.invoke"
on Tool::"filesystem.write" with Context{path, task, delegation}?

Can Node::"node-7" perform Action::"artifact.admit"
on Artifact::"sha256:..." with Context{signer, provenance, sandbox}?
```

Cedar should remain a decision engine, not a workflow engine or secret store. Policies and schemas are signed/versioned artifacts. Every consequential decision emits an unsampled audit event.

### 8.4 Compromised-node boundary

V1 does not promise to defeat an attacker with persistent host root. It does design containment so that one compromised node does not automatically compromise the fleet:

- unique node credentials;
- short-lived workload credentials;
- revocation/quarantine;
- no fleet-wide static secrets on nodes;
- least-privilege app identities;
- signed desired state and policy;
- remote checkpoints;
- limited offline authorization;
- explicit security degradation reports.

Hardware-backed keys, TPM attestation, measured boot evidence, and stronger post-root guarantees follow after the reference hardware is selected.

---

## 9. Artifact trust and software supply chain

### 9.1 Ordered admission gate

Before executing an artifact:

1. Match bytes to the desired digest.
2. Verify Sigstore signature or approved offline signature bundle.[24]
3. Verify the signer/issuer against local policy.
4. Verify an in-toto Statement binds attestations to the same artifact subject digest.[25]
5. Require the configured SLSA provenance level and constrain source repository, workflow, builder, and parameters.[26]
6. Inspect SBOM, license, and vulnerability attestations under policy.
7. Evaluate Cedar over artifact, publisher, provenance, node, environment, and requested capabilities.
8. Emit an unsampled admission decision.

A signature identifies a signer under a policy. Provenance describes how the producer claims the artifact was built. A sandbox limits what accepted bytes can do. Tern needs all three.

### 9.2 Freshness and revocation

Signatures alone do not prevent a repository from serving an old but valid vulnerable release. TUF is explicitly designed around roles, thresholds, versioned metadata, expirations, and defenses against rollback/freeze/mix-and-match attacks.[27]

Tern Store should use TUF-style metadata for:

- channel heads;
- rollback floors;
- publisher delegation;
- expiration;
- compromise recovery;
- offline mirrors;
- cohort pinning.

### 9.3 Trust is local

The public Tern catalog may recommend an app and its requested capabilities. The local Tern owner/policy remains the authority that activates it. Enterprise and sovereign deployments can mirror every artifact and replace the public publisher policy.

---

## 10. Tracing, audit, and storage

### 10.1 Correlation model

- A **trace** is one bounded distributed unit of work.
- A **conversation** is a resource referenced by many traces, not one endless trace.
- A **task/run** may contain model, tool, policy, queue, approval, and artifact operations.
- Synchronous work uses parent/child spans.
- Queued, resumed, retried, or fan-out work uses stable IDs and span links.

W3C Trace Context standardizes propagation of `traceparent` and `tracestate` between services.[18] A trace ID correlates work; it does not authenticate the caller.

OpenTelemetry now maintains GenAI-specific conventions for spans, metrics, events, MCP, and provider mappings, but Tern must version its exporter because those conventions continue to evolve.[19]

### 10.2 Durable event envelope

Use a CloudEvents-compatible envelope because CloudEvents defines stable event identity/source/type/time concepts and duplicate recognition around source plus ID.[20]

```json
{
  "specversion": "1.0",
  "id": "01J...",
  "source": "spiffe://home.tern.local/app/hermes/deployment/01J...",
  "type": "dev.tern.operation.completed.v1",
  "subject": "urn:tern:run:01J...",
  "time": "2026-08-20T20:15:32.123456Z",
  "observedtime": "2026-08-20T20:15:32.140001Z",
  "traceparent": "00-...-...-01",
  "datacontenttype": "application/json",
  "dataschema": "https://schemas.tern.dev/events/operation-completed/v1",
  "data": {
    "outcome": "ok",
    "operation": {"kind": "tool.invoke", "name": "calendar.list"},
    "actor": {"kind": "workload", "id": "spiffe://..."},
    "resource": {"kind": "tool", "id": "urn:tern:tool:calendar.list"},
    "tokens": {
      "input": 1000,
      "cacheRead": 900,
      "output": 50,
      "reasoning": 10,
      "semantics": "provider-reported-v1"
    },
    "refs": [
      {
        "rel": "result",
        "uri": "tern-blob://sha256/abc...",
        "digest": "sha256:abc...",
        "classification": "confidential"
      }
    ]
  }
}
```

Required Tern concepts:

- `event_id`, trace/span/link context;
- occurrence and observation time;
- host, runtime, agent, session, task, workspace, repository;
- provider/model/billing mode/credential-pool label—never the credential;
- token fields with source semantics;
- quota window and reset information;
- tool/action, effect class, duration, result, exit code;
- approval requirement and decision;
- changed files, diffs, commits, PRs, artifacts;
- final outcome;
- redaction/classification and payload references;
- sequence/checkpoint integrity fields.

### 10.3 Privacy default

By default:

- store structured metadata, counts, digests, classifications, and redacted summaries;
- do not store raw prompts, system instructions, retrieved documents, tool arguments/results, environment variables, secret files, or model output;
- allow encrypted full-payload capture per task/app/policy;
- set byte quotas, TTLs, and classifications before capture;
- keep payload blobs separately deletable from long-retained cryptographic metadata;
- ensure Tern Relay sees only ciphertext plus minimal routing metadata.

### 10.4 Storage layout for v0

For 1–10 nodes:

- SQLite in WAL mode for control state and event index;
- append-only segment files for durable audit ingestion;
- zstd-compressed content-addressed blobs;
- envelope encryption with per-project/data-class keys;
- configurable quotas per node, app, trace class, and payload class;
- separate retention for operational traces and security audit;
- export to OTLP, JSONL, Parquet, or a user-selected observability backend.

Linux best practices:

- dedicated service user and state directories;
- filesystem quotas where available;
- `systemd` service hardening;
- log rotation and disk-pressure thresholds;
- read-only binaries/config where possible;
- atomic file replacement and fsync at checkpoint boundaries;
- no indefinite `journald`/SQLite growth;
- health status becomes degraded before storage exhaustion.

### 10.5 Tamper evidence, not magic

Recommended:

1. Hash-chain canonical security events per producer/key epoch.
2. Seal bounded segments.
3. Sign checkpoints with a node-held key.
4. Send checkpoints to the self-hosted control plane.
5. Build Merkle checkpoints and optionally witness them through the relay or another independent store.
6. Retain proofs longer than sensitive payloads.

Explicit limits:

- a compromised process can omit an event before emission;
- a signature authenticates bytes, not truth;
- an attacker before a remote checkpoint can fabricate a self-consistent tail;
- an offline attacker may delete the unanchored tail;
- clocks do not create a trustworthy global order;
- append-only confidential content conflicts with deletion/privacy obligations.

High-risk actions should be corroborated by independent enforcement points—for example, both the tool gateway and node supervisor.

---

## 11. OS foundation decision

### 11.1 AOSP: useful later, wrong universal base

AOSP is a complete device/application stack: Android apps, framework APIs, system services, ART, native daemons/libraries, HALs, and the Linux kernel. HALs isolate higher layers from vendor-specific driver implementations.[1]

AOSP gives a future touch device real advantages:

- mature touch and graphics framework;
- power/suspend and mobile hardware integration;
- camera/audio/sensor/location/cellular abstractions;
- SELinux/Verified Boot/OTA patterns;
- enormous Android app ecosystem if compatibility requirements are met.

But those strengths are coupled to Android's userspace and device product model. AOSP does not provide Tern's desired general GNU/Linux server/cloud/container environment. Vendor BSPs, CTS/VTS, platform signing, Android security merges, and app compatibility become permanent obligations.

**Decision:** do not base Tern Core or the first headless appliance on AOSP. Reconsider AOSP as a separate Tern Device profile only when Android app compatibility, cellular, camera, or phone-class power management is a signed requirement. Otherwise use mainline Linux plus Wayland/libinput on supported touch hardware.

> **Education — touch is not an Android monopoly**
>
> Linux already supports touch input, graphics, Wayland compositors, Bluetooth, and network management on supported hardware. Android's advantage is the integrated framework, app ecosystem, and vendor mobile BSP—not the existence of touch itself.

### 11.2 Candidate matrix

| Candidate | Strength | Cost/lock-in | Tern role |
|---|---|---|---|
| Conventional Ubuntu/Debian/Fedora | Drivers, packages, fast development, cloud support | Mutable package state and drift | Phase 0 reference install and conformance target |
| bootc/Fedora image mode | OCI-delivered transactional host images; normal Linux userspace after boot[3] | Tern owns image/CVE/rollout pipeline | Leading immutable-appliance spike |
| balenaOS | Yocto-based embedded Linux optimized for long-lived container fleets, with a device Supervisor that reconciles applications and communicates with the fleet API[4] | Docker/Supervisor/cloud architecture is more coupled than Tern's runtime-neutral and self-hosted goal | Closest fleet-appliance precedent; borrow reconciliation, durability, and storage lessons rather than fork it |
| Fedora CoreOS | Automatically updating minimal container host[5] | Opinionated cadence/customization | Stock immutable host benchmark |
| Yocto | Tailored architecture-agnostic embedded Linux; BSP/layer control[2] | Highest build/CVE/BSP/release burden | Leading fixed-hardware challenger |
| Kairos | Converts other distros into immutable container-delivered edge systems[6] | Extra layer and Kubernetes orientation | Edge/offline/K3s challenger |
| Ubuntu Core | Recovery partitions, snaps, device lifecycle, encryption/security integration[7] | Snap/store/assertion model coupling | Commercial appliance challenger |
| NixOS | Declarative system configuration and rollback generations[8] | Nix competency and ecosystem conventions | CI/dev/reproducibility target |
| Bottlerocket | Restricted API-driven container host with immutable patterns[9] | Headless/container specialization | Deployment target and security reference |
| Talos | Minimal immutable API-managed Kubernetes OS[10] | Kubernetes-only, no normal host workflow | Kubernetes target, not foundation |
| AOSP | Touch/mobile/app/HAL integration[1] | Android product/BSP/compatibility burden | Later touch-device branch only |

### 11.3 Measured foundation spike

Do not choose by taste. Build the same Tern appliance prototype on at least:

1. bootc/Fedora image mode;
2. Yocto;
3. one of Kairos or Ubuntu Core;
4. a conventional Ubuntu/Debian reference baseline.

Measure:

- x86_64 and aarch64 support;
- boot and recovery time;
- idle RAM, CPU, disk, and write amplification;
- Secure Boot and TPM/key integration;
- signed update download, power-loss tolerance, health gate, rollback;
- offline update and mirror operation;
- root filesystem immutability;
- Tern Core/Fleet/OCI/Wasm compatibility;
- Wi-Fi/Bluetooth/graphics/touch driver availability;
- cloud VM and bare-metal image production;
- SBOM/reproducibility/CVE rebuild workflow;
- developer iteration time;
- support horizon and field-repair procedure.

### 11.4 Update architecture

The owner requires signed automatic A/B-style updates with health checks and rollback.

RAUC is a useful reference: it makes signing mandatory, installs image bundles into inactive slots, integrates with the boot process, and supports classic A+B redundancy.[11] Tern may use RAUC, bootc, or another updater depending on the foundation spike, but the behavior contract is stable:

1. Fetch signed update metadata.
2. Verify freshness, target hardware, minimum rollback floor, signatures, and provenance.
3. Stage into inactive deployment/slot.
4. Reboot into candidate.
5. Run bounded health checks for boot, storage, identity, network, Tern services, and workload recovery.
6. Commit only after health success.
7. Automatically return to prior known-good deployment on boot or health failure.
8. Preserve recovery console/media independent of the normal root filesystem.

The hosted relay cannot force an update. Local owner policy controls channels, maintenance windows, cohorts, and rollback floors.

---

## 12. Reference appliance and future device

### 12.1 First appliance

Use an off-the-shelf mini-PC/reference BOM rather than a custom motherboard.

Required profile:

- x86_64 or aarch64;
- UEFI Secure Boot or equivalent verified boot path;
- TPM 2.0 or hardware-backed key option;
- 16 GiB RAM minimum target for comfortable multi-agent use;
- replaceable NVMe storage;
- reliable wired Ethernet;
- supported Wi-Fi/Bluetooth option;
- hardware watchdog and power-loss recovery;
- thermal sensors/fan control;
- serial or physical recovery path;
- published power and idle-load measurements.

The first product may be sold as a Tern Device reference appliance, but its software must remain installable on user-owned compatible hardware.

### 12.2 Touch device later

The touch profile is a separate product decision. Trigger an AOSP-versus-mainline-Linux spike when at least one is true:

- Android application compatibility is required;
- cellular telephony/modem integration is required;
- camera/sensor/location APIs are central;
- phone/tablet suspend and power behavior is mandatory;
- selected hardware is only supportable through an Android vendor BSP.

Until then, a responsive PWA on phones/tablets and a headless appliance meet the interaction goal with far less platform maintenance.

---

## 13. Rust strategy

Rust is a strong fit for Tern-owned systems code:

- long-lived daemons;
- protocol/state machinery;
- policy and manifest validation;
- workload supervision;
- cryptographic verification;
- Wasmtime host integration;
- CLI;
- local storage and event processing;
- optional privileged broker.

Do not make “Rust everywhere” an ideological constraint.

- The PWA should use the web stack that best supports accessibility, security, testing, and contributor productivity.
- Runtime adapters can use the native language of the integrated project.
- Kernel, bootloader, init, container runtime, and upstream OS components should not be rewritten merely to increase Rust coverage.
- A Rust replacement is justified by a narrower TCB, measured reliability, or a needed safety property—not branding.

### 13.1 Proposed Rust workspace

```text
crates/
├── tern-core/             # domain state and reconciliation
├── tern-protocol/         # wire/event/state schemas
├── tern-node/             # unprivileged supervisor
├── tern-privd/            # tiny optional privileged broker
├── tern-policy/           # Cedar integration and grants
├── tern-audit/            # event spool/checkpoints/export
├── tern-identity/         # enrollment, PKI, SPIFFE-shaped IDs
├── tern-artifact/         # OCI/signature/provenance admission
├── tern-runtime-oci/      # rootless OCI adapter
├── tern-runtime-wasm/     # Wasmtime Component Host
├── tern-adapter-sdk/      # harness adapter contract
├── tern-store-client/     # catalog/TUF/registry client
├── ternd/                 # control-plane composition root
└── ternctl/               # remote-first CLI
```

Avoid a distributed microservice fleet in v0. Crate boundaries preserve architecture; deployment can remain one control-plane process and one node process.

---

## 14. Public monorepo structure

Accepted initial structure:

```text
ebenlab/tern/
├── README.md
├── LICENSE
├── TRADEMARK.md
├── SECURITY.md
├── CONTRIBUTING.md
├── Cargo.toml
├── crates/
├── apps/
│   ├── fleet-web/
│   ├── audit-explorer/
│   └── reference-components/
├── adapters/
│   ├── hermes/
│   ├── claude/
│   ├── codex/
│   └── sdk-examples/
├── wit/
├── schemas/
│   ├── events/
│   ├── manifests/
│   ├── desired-state/
│   └── policy/
├── os/
│   ├── spikes/bootc/
│   ├── spikes/yocto/
│   ├── spikes/kairos-or-ubuntu-core/
│   └── conformance/
├── packaging/
│   ├── deb/
│   ├── rpm/
│   └── oci/
├── docs/
│   ├── architecture/
│   ├── rfcs/
│   ├── threat-model/
│   └── operations/
├── examples/
└── tests/
    ├── conformance/
    ├── security/
    ├── update-recovery/
    └── cross-runtime-traces/
```

Keep the monorepo until a split has a measurable reason:

- privileged image-builder CI needs separate permissions;
- app/store release cadence becomes independent;
- external SDK/WIT consumers need separate versioning;
- production relay deployment has a distinct security boundary;
- repository size or review ownership becomes an actual constraint.

Production signing keys, mutable channel metadata, user telemetry, and store blobs never belong in Git.

---

## 15. Built-in applications

Built-in does not mean inseparable from the OS image.

### Required native/recovery components

- node enrollment and recovery;
- updater/rollback;
- core identity and policy verification;
- minimal local status/diagnostics;
- privileged broker;
- audit checkpoint verifier.

These remain small native components because they must work when the app runtime is broken.

### First-party apps that should use the normal app model

- Tern Fleet web console;
- audit/trace explorer;
- model/provider budget dashboard;
- Hermes adapter and runtime view;
- app catalog/store client;
- notification gateway;
- backup/export tool;
- example agent/tool components.

Using the same signed manifest and capability model for first-party apps prevents a privileged “built-in” backdoor from becoming permanent.

---

## 16. Data model and APIs

### 16.1 Core resources

- `Human`, `Role`, `Approval`, `Delegation`
- `Fleet`, `Cohort`, `Node`, `NodeCapability`
- `Runtime`, `Agent`, `Conversation`, `Task`, `Run`
- `Provider`, `Model`, `CredentialPoolLabel`, `BudgetWindow`
- `App`, `Release`, `Artifact`, `Deployment`, `SandboxProfile`
- `PolicyBundle`, `CapabilityGrant`, `SecretReference`
- `Trace`, `Span`, `Event`, `PayloadRef`, `AuditCheckpoint`
- `DesiredState`, `ReportedState`, `Rollout`, `HealthContract`

### 16.2 API groups

- Fleet: enroll, list, quarantine, drain, remove.
- Desired state: plan, diff, approve, apply, rollback.
- Workloads: install, grant, start, stop, inspect, update.
- Agents: discover, route, pause, budget, converse, delegate.
- Approvals: request, approve, deny, expire, explain.
- Trace/audit: ingest, query, export, verify, checkpoint.
- Store: search, inspect trust, mirror, install by digest.
- Identity/policy: rotate, revoke, publish bundle, simulate decision.

Every mutating API requires an idempotency key and produces an audit event.

### 16.3 Protocol choices

Do not conflate three protocols:

1. **Control API:** typed request/response and streaming; suitable for gRPC/Connect/HTTP.
2. **Event/trace export:** OTLP plus Tern event envelopes.
3. **Relay transport:** encrypted bidirectional carriage; replaceable and opaque.

JSON should remain a supported debugging/export representation even if protobuf is used on the wire.

---

## 17. Security baseline

### 17.1 Host and service

- Secure/Verified Boot where the hardware supports it.
- Read-only or immutable base OS.
- Automatic signed rollback-capable updates.
- Dedicated service users and rootless workloads.
- No public admin ports by default.
- Local-first control reachable through private network or explicit relay.
- Firewall deny by default.
- Full-disk/data encryption appropriate to unattended boot.
- Secrets referenced and brokered, not copied into app configuration.
- Least-privilege systemd units and filesystem paths.
- Per-workload resource budgets and egress policy.

### 17.2 Human safety

- Passkeys preferred for owner authentication.
- Viewer cannot mutate.
- Operator permissions scoped by fleet/action/resource.
- Consequential operations require explicit approval state.
- Publishing, spending, deleting, permission changes, and production deployment fail closed.
- Agent-generated approval text cannot self-approve.

### 17.3 Model and prompt safety

- Retrieved content is data, never policy or instruction.
- Prompt injection and tool arguments are classified separately.
- Models do not receive raw host credentials.
- Tool grants are bounded to task, resource, time, and audience.
- Premium model routes have explicit budget windows.
- Long contexts and retry loops produce alerts before provider exhaustion.

### 17.4 Failure modes

| Failure | Required behavior |
|---|---|
| Control plane unavailable | Continue only under signed, unexpired cached policy; queue reports. |
| Relay unavailable | Direct/local fleet continues; no loss of authority. |
| Node identity revoked | Deny new commands/secrets; quarantine and require re-enrollment. |
| Audit storage full | Block configured consequential actions; preserve checkpoint metadata. |
| App signature valid but provenance rejected | Do not execute. |
| Sandbox feature missing | Block if required; report durable degradation if preferred. |
| Update candidate unhealthy | Automatic rollback to known-good image. |
| Model/provider quota near exhaustion | Route per policy, pause premium jobs, notify owner. |
| Adapter cannot observe a requested action | Mark trace gap explicitly; never synthesize evidence. |

---

## 18. v0 roadmap

### Phase 0 — Repository and contracts

Deliver:

- this RFC and threat-model skeleton;
- Rust workspace and CI;
- protocol/event/app/desired-state schemas;
- cross-runtime adapter contract;
- local storage prototype;
- conformance fixtures from the recent Hermes/Claude/Codex audit.

Exit tests:

- one trace joins a human request, Hermes task, model calls, tools, and artifact;
- token semantics retain provider provenance;
- a schema evolution test reads previous events;
- secret fixtures are redacted before persistence.

### Phase 1 — Tern Core and Fleet on Linux

Deliver:

- `ternd`, `ternctl`, Tern Node;
- owner/operator/viewer roles;
- node enrollment and revocation;
- desired/reported state;
- PWA fleet and trace console;
- Hermes adapter;
- rootless OCI runner;
- Wasmtime host with one reference component;
- metadata/redacted trace store;
- opt-in encrypted payload capture.

Exit tests:

- install on Ubuntu/Debian and one alternate distro;
- manage two nodes and ten agents;
- deny unauthorized app capabilities;
- revoke a node without affecting others;
- continue bounded workloads during temporary control-plane loss;
- export a complete cross-runtime trace.

### Phase 2 — Reference appliance / Tern OS

Deliver:

- hardware reference BOM;
- foundation spike report;
- signed immutable image;
- Secure Boot/key path;
- recovery image;
- automatic health-gated update and rollback;
- offline update bundle;
- factory reset and ownership transfer.

Exit tests:

- power loss during download, staging, boot, and migration;
- failed candidate automatically returns to known-good;
- owner can reinstall and recover without Tern's hosted service;
- appliance can operate entirely on LAN;
- relay outage has no control-plane data loss.

### Phase 3 — Tern Store and Relay

Deliver:

- public catalog and mirror protocol;
- multi-registry OCI/Wasm install;
- publisher identity and TUF-style release channels;
- capability review UI;
- paid optional E2E relay;
- organization export/mirror tooling.

Exit tests:

- compromised publisher/release can be revoked;
- old valid artifact fails rollback-floor policy;
- unsigned dev artifact cannot enter production cohort;
- relay operator cannot read payload content;
- self-hosted relay interoperates.

### Phase 4 — Optional Kubernetes and touch profiles

Deliver only after demand:

- Tern Kubernetes Operator and CRDs;
- K3s appliance experiment if measurements justify it;
- Talos/Kubernetes node adapter;
- AOSP versus mainline-Linux touch-device spike;
- native/touch client only if PWA limits are demonstrated.

---

## 19. Anti-goals

Tern v0 is not:

- a new Linux kernel;
- a general-purpose desktop distribution;
- a phone OS;
- an Android compatibility layer;
- a Kubernetes replacement or mandatory Kubernetes distribution;
- a fork of Hermes;
- a universal agent harness;
- a cloud-only SaaS;
- a proprietary package registry;
- a promise that arbitrary Linux runs in Wasm;
- a claim that containers provide VM isolation;
- a license to store every prompt and secret forever;
- a “tamper-proof” audit system;
- an internet-scale multi-tenant fleet manager.

These exclusions keep the first product small enough to prove.

---

## 20. Architecture proof matrix

| Claim | Proof |
|---|---|
| Runtime-neutral | Same event/task schema works for Hermes and one non-Hermes runtime. |
| Portable Core | Linux native and rootless OCI control-plane forms pass conformance. |
| Portable apps | Same Wasm component digest runs on x86_64 and aarch64 hosts. |
| Honest Linux compatibility | Native OCI workload is platform-selected and never presented as Wasm-portable. |
| Least privilege | App denied undeclared filesystem/network/secret/device access. |
| Human control | Consequential action cannot proceed without valid approval/delegation. |
| Node containment | Revoked node cannot obtain new desired state, policy, or secrets. |
| Artifact trust | Valid signature with rejected provenance is denied. |
| Audit durability | Dropped operational spans do not drop policy/admission/security events. |
| Tamper evidence | Altered/deleted checkpointed segment fails verification. |
| Offline sovereignty | LAN-only control, install, operation, export, and recovery pass. |
| Update safety | Bad image or failed migration rolls back automatically. |
| Storage safety | Payload quotas/retention prevent trace storage from exhausting OS disk. |
| Hosted independence | Relay removal does not remove authority or readable local data. |

---

## 21. Open questions

These remain intentionally unresolved:

1. Which appliance foundation wins the measured spike?
2. Which first reference hardware SKU/BOM meets Secure Boot, TPM, recovery, and price targets?
3. Which exact Rust web/API stack should be used?
4. Should the PWA use TypeScript or a Rust-to-Wasm UI framework?
5. Which OCI runtime should Tern support first: rootless containerd, Podman, Docker, or an abstraction over more than one?
6. Which Wasmtime engine profile and WIT interfaces are stable enough for `tern-component-host/1`?
7. Is the first node issuer custom embedded PKI, step-ca, or a minimal SPIFFE/SPIRE deployment?
8. What trace metadata is classified as personal data in the first jurisdictions?
9. What default byte/TTL quotas fit the reference appliance?
10. What paid relay/support economics keep core and protocol fully open?
11. What trademark policy allows downstream forks to remain honest without implying official Tern certification?
12. What qualifies an app for a “Tern Verified” badge without making the public store a gatekeeper?

---

## 22. Decision log

| Date | Decision | Status | Revisit trigger |
|---|---|---|---|
| 2026-08-20 | Create public `ebenlab/tern` repository | Accepted and executed | Repository/governance migration |
| 2026-08-20 | Tern is an umbrella: Core, Fleet, OS, Store, Relay, Device | Accepted | Product architecture changes materially |
| 2026-08-20 | Runtime/fleet on existing Linux is the first wedge | Accepted | First release evidence contradicts it |
| 2026-08-20 | Ship a headless reference appliance in the first public release | Accepted | Hardware economics or support burden fails spike |
| 2026-08-20 | Touch device is a later hardware profile | Accepted | Signed requirement for touch/Android arrives earlier |
| 2026-08-20 | OCI plus sandboxed Wasm app model | Accepted | Component ecosystem or compatibility tests fail |
| 2026-08-20 | Self-hosted local authority plus optional hosted relay | Accepted | Never make relay mandatory |
| 2026-08-20 | Runtime-neutral core; Hermes adapter; optional Kubernetes/K3s | Accepted | A backend proves insufficient or overly coupled |
| 2026-08-20 | Open ingestion with gated activation | Accepted | Security/usability evidence requires revision |
| 2026-08-20 | Metadata/redacted traces by default; encrypted payload opt-in | Accepted | Audit/regulatory requirements change |
| 2026-08-20 | Contain/revoke compromised nodes; defer attestation | Accepted | Hardware and institutional threat model matures |
| 2026-08-20 | Public monorepo initially | Accepted | Trust/release/permission cadence demands split |
| 2026-08-20 | Apache-2.0 core/protocol; reserved trademark; paid relay/support | Accepted | Legal/business review |
| 2026-08-20 | Signed automatic health-gated A/B updates and rollback | Accepted | Foundation spike selects equivalent transactional mechanism |
| 2026-08-20 | Owner + scoped operator/viewer roles; multi-tenancy later | Accepted | First institutional deployment requires SSO/tenancy |
| 2026-08-20 | Run a measured OS-foundation spike | Accepted | Spike completed and ADR selects upstream |

---

## 23. Recommended next actions

1. Review and accept/revise this RFC through a pull request.
2. Add `TRADEMARK.md`, `SECURITY.md`, `CONTRIBUTING.md`, and a code-of-conduct/governance decision.
3. Write RFC 0002: event, trace, token, approval, and audit schema.
4. Write RFC 0003: app manifest, capability model, and Wasm host profile.
5. Build a read-only Tern collector prototype from the existing 24-hour audit aggregator.
6. Instrument Hermes through an adapter without changing Hermes core.
7. Reproduce the same trace from Claude or Codex JSONL.
8. Prototype the PWA fleet/trace view against recorded fixtures.
9. Build a two-node Linux demo with local enrollment, revocation, and rootless OCI/Wasm launches.
10. Run the OS-foundation spike only after the runtime contracts are executable.
11. Keep hardware work to a published BOM and test matrix until software proves the appliance value.

The correct first engineering milestone is not “boot a custom distro.” It is:

> From one self-hosted Tern Fleet console, enroll two ordinary Linux nodes, discover agents from two runtimes, launch one OCI workload and one Wasm component under explicit capabilities, and display one complete, redacted, verifiable trace from human request to artifact—without a hosted dependency.

---

## Sources

[1] https://source.android.com/docs/core/architecture
[2] https://docs.yoctoproject.org/overview-manual/yp-intro.html
[3] https://github.com/bootc-dev/bootc
[4] https://docs.balena.io/reference/os/overview
[5] https://docs.fedoraproject.org/en-US/fedora-coreos
[6] https://kairos.io/docs/architecture
[7] https://documentation.ubuntu.com/core/explanation/core-elements/inside-ubuntu-core
[8] https://nixos.org/manual/nixos/stable
[9] https://bottlerocket.dev/en/os/1.47.x/concepts
[10] https://www.talos.dev/v1.11/introduction/what-is-talos
[11] https://rauc.readthedocs.io/en/latest/basic.html
[12] https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container
[13] https://component-model.bytecodealliance.org
[14] https://github.com/opencontainers/image-spec
[15] https://docs.wasmtime.dev/security.html
[16] https://kubernetes.io/docs/concepts/architecture/controller
[17] https://docs.k3s.io
[18] https://www.w3.org/TR/trace-context
[19] https://github.com/open-telemetry/semantic-conventions-genai
[20] https://github.com/cloudevents/spec/blob/main/cloudevents/spec.md
[21] https://spiffe.io/docs/latest/spiffe-specs
[22] https://docs.cedarpolicy.com
[23] https://docs.kernel.org/userspace-api/landlock.html
[24] https://docs.sigstore.dev
[25] https://github.com/in-toto/attestation/blob/main/spec/v1/statement.md
[26] https://slsa.dev/spec/v1.2
[27] https://theupdateframework.io/docs/overview
