# Starfleet Command Preservation Platform — Master Roadmap

**Planning baseline:** December 5, 2026  
**Status:** Proposed program roadmap; SFC3 remains the primary project.  
**Scope:** Starfleet Command III (SFC3), Starfleet Command II: Orion Pirates (SFC2OP), client modernization, native networking, and optional unified server administration.

> [!IMPORTANT]
> This document expands the long-term product scope. It does not replace the existing 15-milestone SFC3 technical roadmap, relax its evidence requirements, authorize deferred coding, or start independent Orion Pirates development. The owner authorizes phase transitions explicitly. See [CODEX_EXECUTION_PLAN.md](CODEX_EXECUTION_PLAN.md) for the research and execution policy.

## Contents

- [1. Mission and product boundaries](#1-mission-and-product-boundaries)
- [2. Baseline and current priorities](#2-baseline-and-current-priorities)
- [3. Target architecture](#3-target-architecture)
- [4. Track A — SFC3 server](#4-track-a--sfc3-server)
- [5. Track B — SFC2OP server](#5-track-b--sfc2op-server)
- [6. Track C — Client compatibility](#6-track-c--client-compatibility)
- [7. Track D — Native networking](#7-track-d--native-networking)
- [8. Track E — Replacement game clients](#8-track-e--replacement-game-clients)
- [9. Track F — Shared platform and manager](#9-track-f--shared-platform-and-manager)
- [10. Dependencies and authorization gates](#10-dependencies-and-authorization-gates)
- [11. Testing, release and security](#11-testing-release-and-security)
- [12. Risk register](#12-risk-register)
- [13. Governance and sources](#13-governance-and-sources)

## 1. Mission and product boundaries

Preserve the original Starfleet Command multiplayer and single-player experience while removing reliance on discontinued online services, fragile legacy software and outdated display technology. Build maintainable software that community operators and players can use independently of a central vendor.

The program consists of three independent product families (working names, not final branding):

| Product | Responsibility | Deployment |
|---|---|---|
| SFC Server | Game-specific persistent Dynaverse campaign engines and legacy-compatible network services | Standalone or managed |
| SFC Client | Reversible display wrappers, optional targeted patches and ultimately replacement executables | Optional per title; original installations remain supported |
| SFC Manager | AMP-inspired instance provisioning, monitoring, administration and campaign tools | Optional; not required to run a server |

### Non-negotiable principles

- SFC3 first. SFC2OP research must not consume the SFC3 critical path.
- Original clients, original server behavior and verified game assets are the compatibility baseline. Modernization is additive; intentional deviations must be identified and configurable where practical.
- No cross-title protocol or gameplay assumption becomes authoritative without validation against the relevant title and build.
- Each title owns its campaign mechanics, wire adapters, tactical simulation, schemas and compatibility policy.
- Standalone, headless, scripted and third-party-managed deployment must remain possible. The management interface is optional.
- Proprietary files, raw captures, credentials, original executables and private databases remain outside public distribution. Local inputs and third-party dependencies require provenance and license review.
- No release dates or aggregate completion percentages without measured evidence and owner approval.

## 2. Baseline and current priorities

The December 4 archive documents working core SFC3 authentication, discovery, persistent accounts and characters, GT2/nSwitch bootstrap, strategic map and movement, canonical ship data, campaign clock, SQLite persistence, Supply Dock, Refit, Officer Management, single-client Shipyard settlement and basic news. Facility regression and multiplayer coverage remain incomplete. A complete online tactical launch/return loop is not demonstrated.

Current research includes `tBattleItem` publication, `tMatchedMission` launch, completion routing, signed prestige, configuration flags, spare parts, weapon registration, repair behavior and officer recovery. The December 3–4 reports document offer binding and interrupted settlement weaknesses; these are release blockers, not assertions of production exploitation.

The existing GOG compatibility work has a private tester build with verified input/output hashes, two EXE patch groups (`StartupDimensions`, `DisplayModeTransition`), a component DLL patch, dgVoodoo and direct-process launch. This is a verified combination for the tested path to menu, campaign and combat, not proof of a universal wrapper-only fix. Clean GOG fullscreen and windowed startup failures are distinct. Preserve the D/E client baselines, exact hashes and the rejected `DisplayGate` experiment. Resolution/scaling remains a dedicated effort.

The existing `INVESTIGATION_BACKLOG.md` (December 4) states that goal mode is paused and coding is deferred. This roadmap does not override that instruction. Research tasks below are eligible for normal requested work; modifications to gameplay, decoders, tools or production settlement require renewed authorization under the existing rules.

| Track | State at planning baseline | Immediate disposition |
|---|---|---|
| A — SFC3 server | Core foundation operational; tactical research open | Primary priority; continue authorized investigation |
| B1 — SFC2OP comparative research | Authorized | Research leads for SFC3 only |
| B2/B3 — SFC2OP retail investigation and server code | Deferred | Explicit SFC3 gate and owner approval |
| C1 — SFC3 wrapper | Existing experimental baseline | Isolated research/planning; coding only when authorized |
| C2 — SFC2OP wrapper | Deferred | After C1 maturity and SFC3 expansion gate |
| D — native networking | Proposed | No implementation now |
| E — replacement clients | Long-term | Research feasibility after server/client baseline maturity |
| F — shared platform/manager | Long-term | Preserve standalone boundaries now; extract later |

## 3. Target architecture

The goal is one ecosystem, not one executable or one shared simulation. Keep title-specific campaign workers independently runnable, with optional management and optional shared services. The diagram is a target, not current implementation.

```mermaid
flowchart TD
    L3[Original SFC3 client] --> G3[SFC3 legacy gateway]
    LO[Original SFC2OP client] --> GO[SFC2OP legacy gateway]
    N3[Modern SFC3 client] --> NG[Native gateway or per-title listener]
    NO[Modern SFC2OP client] --> NG
    G3 --> S3[SFC3 campaign worker]
    GO --> SO[SFC2OP campaign worker]
    NG --> S3
    NG --> SO
    S3 --> D3[(SFC3 instance database)]
    SO --> DO[(SFC2OP instance database)]
    M[Optional SFC Manager] -. lifecycle and admin API .-> S3
    M -. lifecycle and admin API .-> SO
    M -. configure and monitor .-> NG
    S3 -. optional common libraries .-> C[Shared infrastructure]
    SO -. optional common libraries .-> C
```

The gateway boxes are logical boundaries; their process layout is a future architecture decision. Shared authentication/directory/chat can be consolidated only after compatibility, namespace and port requirements are demonstrated. A campaign may use its own standalone services if needed. Tactical multiplayer has a separate transport and synchronization feasibility gate; the diagram does not promise mixed-client combat.

### Candidate shared boundaries

| Share when proven | Keep title-specific |
|---|---|
| Logging, metrics, config schema primitives, secrets handling | Wire opcodes, serialization, version negotiation |
| SQLite access, migration runner, backup primitives | Schema, campaign state and migration contents |
| Transport abstractions, framing utilities where identical | Match launch, result interpretation, client refresh rules |
| Scheduling primitives, testing/fixture tools | Time semantics, AI, economics, faction and conquest rules |
| Asset provenance, override resolution and validation framework | Asset formats, scripts, loadouts, ship systems and officers |
| Instance lifecycle API, deployment and admin framework | Tactical engine, game rules and mod compatibility |

Prefer a modular monorepo only if the eventual build/toolchain and license review support it. Independent repositories with versioned common packages remain acceptable. Do not move stable SFC3 files now to fit a hypothetical folder layout.

## 4. Track A — SFC3 server

**Authority:** existing `docs/implementation-roadmap.md` and dated research findings. The mapping below retains its numbering and dependency order; it is not a replacement technical specification.

| Original milestone | Scope | Documented state / remaining gate |
|---|---|---|
| M1 | Canonical campaign clock | Implemented and client validated; preserve rollover/restart/auction tests |
| M2 | Canonical `tShip` model | Implemented and client validated; preserve all mutable state across facilities |
| M3 | Supply Dock transaction | Implemented and client validated; failure breadth remains |
| M4 | Refit | Implemented and client validated; cross-class regression |
| M5 | Officer transfer | Implemented and client validated; preserve six stations and identity |
| M6 | Facility regression | Single-client core paths passed; all factions, failures and concurrency remain |
| M7 | Two-player auctions | Pending; may move after M10 if second tester unavailable |
| M8 | Battle-item publication | Partial; real offer, selection, refresh, expiry, duplicate binding |
| M9 | Tactical launch | Pending end-to-end; retail handshake, host/port, ready-to-play, recovery |
| M10 | Result ingestion and return | Offline decoding/research; online result and later lifecycle notification unproven |
| M11 | Outcomes/recovery | Research; implement all terminal paths and multiplayer reports |
| M12 | Dynamic campaign | Planned; AI, encounters, economy, territorial control and persistent simulation |
| M13 | Multiplayer/chat | Planned; concurrency, Peerchat/IRC, player list and private messages |
| M14 | Configuration, mods, admin | Planned; account/key binding, safe migrations and overrides |
| M15 | GUI/deployment | Planned; packaging, firewall diagnostics, service install, optional AMP |

### A1 — Research closure and mission readiness

Work the existing backlog, starting with launch word/consumer semantics, trusted completion route, participant/report authority, offer binding, interruption recovery, and missing runtime evidence. Do not repeat exhausted capture scans without new evidence. Maintain separate findings for offline Conquest and online Dynaverse. Document current testable hypotheses and exact live test requirements. Comparative research from B1 may contribute leads only.

Exit: the next implementation slices have explicit evidence, expected wire sequence, state transitions, tests, unresolved fields and safe handling of unknowns. Missing evidence is a blocker, not permission to invent values.

### A2 — Deterministic mission loop (M8–M10)

After coding authorization, generate a deterministic human-versus-AI offer from original kit data, publish `tBattleItem`, bind acceptance to the authoritative offer and session, construct `tMatchedMission`, process response and ready-to-play handshake, receive actual online completion, reconcile returned ship/character/hex state and return the client to strategic UI. Keep MissionMatcher lifecycle notification distinct from DataValidator results. Resolve dynamic ports and any secondary tactical transport by evidence.

Transactional requirements: decode and validate before mutation; authenticate the reporter; bind mission/participant/ship identity; apply result and terminal state once in a single durable transaction; reject stale or duplicate results; preserve restart recovery. Test failed writes at each boundary, without using real player accounts.

Exit: repeatable original-client mission from offer to playable battle to campaign return, recorded pre/post state, correct relog/restart, no duplicate awards or stranded active state. The earlier clock/facility invariants still pass. M7 may be scheduled after M10 only per the original roadmap.

### A3 — Outcomes and multiplayer integrity (M6/M7/M11/M13)

Handle victory, defeat, retreat, forfeit, destruction, replacement ship, officer recovery/advancement, stores consumption, repairs, AI survivors, host loss, disconnect, restart, delayed and duplicate reports. Validate host versus non-host scope rather than trusting client claims. Complete contested auctions, trade-in rule, concurrent movement, facilities, notifications, chat and session lifecycle. Preserve exact retail behavior where established; document explicit protective deviations rather than presenting them as recovered rules.

Exit: test matrix covers each terminal path, two or more human clients where required, atomic rewards/auction accounting, no permanent UI or state deadlock, and restart-stable campaign.

### A4 — Dynamic Dynaverse (M12)

Implement encounters only on the proven deterministic loop. Add persistent AI entities, strategic movement, population/replacement, territory and defense, economy, repairs, news and events from validated kit/runtime rules. Make simulations reproducible via controlled seeds or replayable events. Use bounded scheduling and preserve campaign-clock invariants.

Exit: encounters arise from strategic state, resolve into campaign consequences, and a documented multi-turn/long-running scenario remains consistent through restart and multiple players.

### A5 — Stabilization, configuration and standalone releases (M14–M15)

Complete operator configuration schemas, immutable `assets/server-kit` plus ordered override layers, data validation and effective asset provenance. Provide safe account administration, CD-key HMAC binding/revocation as documented, session invalidation, reset-only password tooling, backup/restore, migration and audit logs. Package independent Windows service/CLI deployment, port diagnostics and optional external-manager integration. A basic UI may follow; the multi-game manager is not required for SFC3 completion.

Exit: a new operator can install, configure, run, back up and recover a campaign from documented instructions. Public exposure requires a separate security/release decision. No known critical persistence, settlement or security defect may be accepted as a normal release condition.

## 5. Track B — SFC2OP server

### B1 — Comparative research (authorized now)

Reference: [D4v1ks/SfcOpServer_Public](https://github.com/D4v1ks/SfcOpServer_Public), GPL-3.0. The inspected public snapshot uses C#/.NET 5 and targets the 2.5.6.4 client. The historical code release is from 2021; the repository is archived. Treat this as a community implementation, not a retail specification.

Priority work: inspect `Draft.cs`, `Process.cs` (`Q_5_2`), `Ship.cs` and related models, custom mission archive, `Campaign.cs`, `Data.cs`, and `ManInTheMiddle.cs`. Cross-reference each relevant observation with SFC3 runtime, static exports, captures and scripting API. Investigate the custom `NextMissionTitle` ship-ID usage without assuming SFC3 uses it. Separate community script requirements, protocol conventions and original behavior. Do not import GPL code, build a new OP server, or create a dedicated OP retail-analysis branch in B1.

Exit: report candidate similarities/differences, provenance, applicability, falsifiers, and concrete SFC3 validation plans. Update SFC3 research backlog only with relevant leads; B1 is not a prerequisite for completing unrelated SFC3 work.

### B2 — Independent retail baseline (deferred)

After gate G-OP, create a dedicated investigation branch from a recorded stable checkpoint (proposed `research/sfc2op`). Inventory legitimately obtained retail and official patch client/server binaries, original server kits, scripts, config, maps, database schemas, asset manifests and dependencies. Preserve unmodified originals and distinguish official builds from community 2.5.6.4 and modified installs by hash. Analyze client and server with Ghidra; use x32dbg only in authorized controlled tests. Produce function/export inventories, wire framing and service maps, protocol schemas, lifecycle traces, gameplay and persistence contracts, and an independent evidence database or strictly isolated title namespace.

Baseline work includes login/discovery, campaign entry, map/clock/movement, fleet/ship systems, supply and damage, auctions, empire/cartel mechanics, tactical launch/return, scripting ABI, AI/economy/conquest, chat and hosting. Capture original runtime where available. If original services cannot run, document the limitation; do not substitute custom behavior as proof. Compare D4v1ks after establishing independent evidence; record gaps and compatible ideas.

Exit: versioned retail/official baseline, reproducible findings and fixtures, critical unknowns classified, compatibility target decision, licensing decision, and an owner-approved implementation roadmap. Do not begin B3 automatically.

### B3 — Orion Pirates implementation (deferred)

Evaluate independent implementation versus GPL-compatible adaptation versus hybrid. The choice must consider retail fidelity, code quality, dependencies, provenance, custom scripts and existing SFC3 architecture. Retain OP-specific fleet management, shiplist, drone/fighter stores, race/cartel state and tactical behavior. Build and validate in ordered slices: core services, persistence, campaign, facilities, deterministic tactical loop, recovery, dynamic campaign, multiplayer, configuration and release. Each original-client contract must pass; a modern replacement client is not required.

Exit: standalone, repeatable OP campaign with validated original-client connection, strategic gameplay, tactical launch/results, recovery, multiplayer, persistence and deployment. Define deviations and unsupported versions publicly. Only then consider extracting common gameplay-independent infrastructure with regression coverage for both titles.

## 6. Track C — Client compatibility

### C1 — SFC3 display and compatibility wrapper (first client priority)

Work in an isolated client-compatibility branch from a stable server checkpoint. Preserve clean GOG, existing modified D/E clients, hashes, known working patch outputs and rollback files. Maintain a repeatable launch diagnostic before attempting changes. Do not require the compatibility client for server-side validation.

| Work package | Scope and acceptance |
|---|---|
| C1.1 Baseline | Fingerprint EXE, renderer DLLs, registry inputs, assets, wrapper versions and OS/GPU/driver; reproduce working and failing launch paths independently |
| C1.2 Rendering pipeline | Trace DirectDraw/Direct3D calls, surfaces, display-mode transitions, logical vs physical resolution, viewport and presentation; select existing supported wrapper where possible |
| C1.3 Resolution | Test native resolutions, windowed and fullscreen modes, widescreen aspect, camera projection and clipping; avoid stretching or cropping tactical content |
| C1.4 UI scaling | Separate logical layout from output pixels; test menus, campaign map, facility panels, tactical HUD, fonts, tooltips, dialogs and edge anchoring |
| C1.5 Input | Validate mouse hit-testing, cursor visibility, keyboard, capture/release, drag, scrolling, map panning, targeting, high-DPI and window resize coordinate transforms |
| C1.6 Window management | Borderless fullscreen, Alt-Tab, focus changes, monitor selection, DPI changes, minimization and device-loss/reset behavior |
| C1.7 Performance | Measure frame pacing, stability, GPU/CPU use; investigate rendering vs simulation timing and avoid changing game speed |
| C1.8 Packaging | Versioned reversible installer, input hash allowlist, dry run, atomic backups, restore, conflict detection, config schema and clear diagnostics |

Start with wrapper-only solutions and configuration, then use minimal hash-gated patches where native client assumptions cannot be resolved outside the executable. Do not describe the result as wrapper-only if executable or component patching remains necessary. Avoid replacing original assets and verify third-party redistribution rights separately.

Proposed validation matrix: clean supported GOG build, existing compatibility test build, representative current Windows installations and available GPU vendors, 1024x768 control plus 1080p/1440p/4K and ultrawide where hardware is available, 100/125/150/200% DPI, fullscreen/windowed/borderless, menu/campaign/facilities/tactical mission, reconnect, focus loss and restore. Test screenshots and cursor-to-control alignment; record measured performance and reproducible faults. Unsupported hardware/modes remain explicitly untested.

Exit: repeatable startup and usable strategic/tactical UI at documented modes; accurate input; original gameplay unaffected within tested scenarios; installation and restoration reproduce expected hashes. A verified test package is not automatically a public release. C1 work is secondary to A and must not alter the campaign protocol or mutate the protected E baseline.

### C2 — SFC2OP display and compatibility wrapper (deferred)

After G-OP and a mature C1 baseline, inventory OP retail/official/community graphics paths and existing compatibility options. Reuse only validated generic window, input, configuration and presentation infrastructure. Establish independent test fixtures for OP-specific interface assumptions, map and tactical rendering. Deliver a reversible per-version installer and compatibility matrix. A shared wrapper binary is optional; prefer correctness over reuse.

## 7. Track D — Native networking

The intent is to remove GameSpy from the **modern** client-to-server path and reduce required public listeners, without breaking existing clients. This is not a promise that all communications can use one socket or that the same tactical transport works for both generations.

### D1 — Network inventory and feasibility (later research)

Inventory every client/server listener, inbound and outbound direction, protocol, bootstrap dependency, port advertisement, dynamic binding, session boundary, peer connection and NAT requirement for each title. Distinguish campaign authentication, discovery, chat, matchmaking, gameplay, tactical peer traffic and operator API. Measure the actual baseline exposed ports for a known deployment; do not count outgoing connections as inbound exposure. Determine whether a targeted client networking patch or replacement component can bypass legacy services without replacing the entire executable. If not, carry this into E rather than forcing invasive patches.

### D2 — Native protocol and connection design

Design a versioned protocol with direct hostname/IP connection, configurable public port, secure authenticated transport, certificate validation, session lifecycle, account authentication, reconnect/resume, bounded frame sizes, rate limits, explicit errors and capability negotiation. Chat and discovery may be multiplexed or optional. Design a native client gateway or per-title listener around existing campaign domain services, not a second copy of campaign rules. Choose transport after benchmarks and compatibility research; TLS-based streams and UDP/QUIC-style transports are candidates, not locked choices. Keep management endpoints private by default.

Document message schemas, versioning policy, failure semantics, connection limits, server identity, token expiry, replay/idempotency, NAT behavior and threat model. Avoid inventing cryptography. Authentication and transport protection must not be confused with authoritative tactical simulation.

### D3 — SFC3 native connection prototype and integration

Begin only after the owner approves architecture and A's campaign boundary is stable. Prototype connection/authentication using test accounts, then campaign snapshots, movement/facility actions, chat and mission coordination. Use the same validated server state and mutation contracts as legacy clients. Test protocol downgrade rejection, reconnect, packet loss, malformed messages, session revocation, and independent legacy-mode operation. Native-only mode must start without GameSpy listeners when no legacy client needs them.

### D4 — Tactical transport and coexistence

Evaluate original peer-hosted simulation, relay-based hosting and server-authoritative alternatives. Prove synchronization, ownership, timing, determinism and settlement behavior before enabling mixed-client tactical play. If mixed combat cannot be made faithful, support legacy-only and native-only tactical pools or campaigns with clear capability negotiation. Shared strategic state is a design goal, not a proven mixed-play guarantee.

Exit: measured reduction in public listeners for a native-only deployment; secure direct connection without GameSpy; complete native campaign loop and a documented tactical transport strategy. Legacy support remains optional but independently testable. Repeat for SFC2OP only after its baseline and server are ready.

## 8. Track E — Replacement game clients

Full executable replacement means a new game implementation, not merely a launcher or patched network stack. The scope may substantially exceed server development. Start with SFC3 and preserve the wrapper as a supported alternative. Do not commit to an engine, language, scripting solution or exact fidelity target before feasibility work.

### E1 — SFC3 client feasibility and retail contract

Create a dedicated research branch after approval. Inventory original file formats, model/texture formats, animation, effects, audio, UI layouts, settings, ship/loadout data, scripts, save formats, input, rendering conventions and tactical simulation. Document which assets can be read from the user's legitimate install, which require independent loaders and which cannot be redistributed. Investigate compiled mission ABI, mission lifecycle, tactical AI, timing and multiplayer determinism. Capture controlled reference gameplay and derive testable behavior without reusing proprietary implementation code.

### E2 — Vertical-slice executable

Choose technology via a written decision record comparing rendering/input/audio/platform support, asset parsing, scripting compatibility, networking, maintainability and licensing. Build original-install detection, read-only asset loading, a menu, one tactical scene, one ship, movement/camera/input, basic combat loop, and a native server connection against an isolated test campaign. Use independently authored code and test assets; do not distribute proprietary content.

Exit: repeatable reference-aligned scenario, measurable behavior and performance, clear asset/script blockers, and an approved scope for production implementation.

### E3 — Full SFC3 game reconstruction

Implement original-data loading, ship systems, impulse/warp movement as applicable, weapons, arcs, shields, damage, power allocation, repair, officers, targeting, tactical AI, mission objectives, effects/audio, campaign UI, facilities and native multiplayer integration. Build or adapt scripting support only after ABI and legal review; if compiled original scripts are not supported, make the compatibility gap explicit and define an independent replacement path. Include single-player/skirmish and campaign-save compatibility as planned investigation areas, with release scope decided by evidence and owner approval rather than silently dropping them.

Validation: scenario fixtures compare original and replacement behavior for movement, combat timing, damage, loadouts, AI, rewards, script outcomes and saves. Test frame rate independently from simulation, accessibility/scaling, long sessions, deterministic replay where feasible, network latency and mixed-client feasibility. Preserve the server's authoritative settlement boundary. A native client cannot be treated as trusted simply because we authored it.

Exit: a new executable launches with legally obtained assets, exposes the agreed compatibility surface, completes playable reference scenarios, connects natively, and meets documented release criteria. Feature parity is measured per subsystem; no blanket claim of original behavior without evidence.

### E4 — SFC2OP replacement client (deferred)

Repeat independent title-specific baseline and vertical slice once SFC3 replacement architecture is validated and OP server research is mature. Reuse generic engine services only when proven. Keep OP-specific tactical rules, power allocation, fleet controls, drones/fighters, shiplist behavior, AI, and mission scripts separate. Support original assets through versioned adapters; do not turn the two tactical engines into a forced common model.

## 9. Track F — Shared platform and manager

### F1 — Contracts and extraction (later)

Once two real server implementations expose comparable needs, document common interfaces and extract proven title-neutral pieces incrementally. Preserve per-title tests and independently runnable worker executables. Prefer common transport, persistence tooling, logging, config, mod/provenance and instance lifecycle contracts over common game models. Version APIs and migration paths. Run both title test suites before accepting shared changes.

### F2 — Instance manager minimum viable product

Optional headless manager and API, then web UI. Create, configure, start, stop, restart and monitor independent instances; choose game/version, config, data path, mods and port allocation. Each instance has its own process, campaign database, asset layers, logs, secrets and backup schedule. Detect port conflicts and distinguish bind/advertised/public addresses. Provide health, uptime, player counts, safe log access, backup/restore, update and rollback. Support service installation, CLI and API automation. Prove crash isolation by terminating one worker while another continues.

### F3 — Dynaverse-specific administration

Read-only strategic map, campaign clock, AI and faction state, player/character/ship inspection, active mission status and audit history. Add mutation operations only as validated domain commands: pause/resume, account resets, safe character recovery, economy correction, mod changes, campaign resets and backups. Do not edit live databases directly from the UI. Require role-based access, explicit confirmations for destructive operations, sanitized logs, and transactional audit records. Support import/export, external reachability diagnostics and optional AMP module compatibility. Remote administration must be separately authenticated and not exposed publicly by default.

Exit: operators can run multiple independent campaigns across supported games, independently update/recover them, and use native or legacy modes according to compatibility policy. Standalone operation remains a tested first-class deployment path.

## 10. Dependencies and authorization gates

| Gate | Required evidence | Authorization consequence |
|---|---|---|
| G-CODE | Explicit owner instruction lifting the current coding deferral for a defined scope | Allows only that implementation slice |
| G-MISSION | A deterministic original-client offer → combat → online result → campaign return with restart/idempotency | Permits expansion to random encounters and broader outcomes |
| G-OP | SFC3 meaningfully complete: reliable tactical loop, terminal recovery, persistent state, dynamic campaign, multiplayer, repeatable deployment, no known critical corruption | Owner may authorize B2; manager, full mod tooling and replacement client need not be finished |
| G-OP-CODE | B2 independent baseline accepted, known unknowns and target builds recorded, code-reuse/licensing decision and implementation plan approved | Permits B3 only |
| G-WRAP | Stable C1 compatibility package and G-OP | Owner may authorize C2 |
| G-NATIVE | Stable campaign boundary, network inventory and protocol/security decision approved | Permits native networking prototype/implementation |
| G-CLIENT | Owner-approved feasibility plan, asset/script licensing policy, original baseline and resource allocation | Permits E1/E2 in order; production E3 requires vertical-slice review |
| G-SHARE | Two independently validated title implementations and measured reuse case | Permits shared extraction; manager prototyping can be separately approved earlier |
| G-PUBLIC | Tested deployment, backup/recovery, security review, supported versions and known limitations published | Permits a defined public release |

G-OP is a proposed definition of meaningful completion, subject to owner review. It is not a calendar deadline or automatic branch trigger. If a dependency is blocked, advance other authorized independent SFC3 research rather than silently broadening scope. Do not advance any deferred phase because an agent believes the gate is satisfied.

```mermaid
flowchart LR
    A[A: SFC3 server] --> GM{Deterministic loop}
    GM --> AS[Outcomes, simulation, multiplayer and deployment]
    AS --> GO{Owner-approved G-OP}
    B1[B1: OP comparative research] -. validated leads .-> A
    GO --> B2[B2: OP retail investigation]
    B2 --> GC{Approved baseline and code gate}
    GC --> B3[B3: OP implementation]
    C1[C1: SFC3 wrapper] --> C2[C2: OP wrapper]
    GO --> C2
    AS --> D[Native networking feasibility and design]
    D --> E1[SFC3 replacement client feasibility and prototype]
    E1 --> E3[SFC3 replacement client]
    E3 --> E4[OP replacement client]
    B3 --> E4
    B3 --> F[Shared platform and optional manager]
    AS --> F
```

## 11. Testing, release and security

Use a layered test system: byte fixtures and parser bounds; serialization equality and stable identity; domain invariants; migration and rollback; interruption/fault injection; controlled original-client integration; multi-client concurrency; scenario replay; long-run simulation; compatibility matrix; package install/restore; security and network exposure checks. Tests distinguish original retail, official patch, community patch, instrumented client, offline and online behavior. Record build hashes, server revision, test data, runtime environment, expected/observed results and artifacts. Do not turn an untested path into a pass because a related path works.

Release channels may include internal research snapshots, private compatibility testers, closed server alpha, community beta and stable packages. Each package states supported clients, prerequisites, known defects, backup/migration procedure, rollback, data provenance and license notices. Avoid distributing research dumps or proprietary executable/asset material. Public-facing authentication must not store raw CD keys, log secrets or allow recovery of original passwords. Protect legacy endpoints according to their constraints, restrict administration, enforce parser and session limits, and keep compatibility mode explicitly configurable. Test native-only listener isolation before advertising reduced port exposure.

## 12. Risk register

| Risk | Mitigation / trigger |
|---|---|
| SFC3 scope dilution | B1 only now; owner-controlled G-OP; client work independently bounded |
| Incomplete online reference captures | Document exact missing sequence; request controlled local/reference run; never equate Conquest with online |
| Interrupted settlement corrupts economy | Atomic settlement and unique durable result identities; fault injection; no live test accounts |
| OP custom behavior mistaken for retail | Independent B2 baseline and provenance labels; verify each cross-title claim |
| Client wrapper changes gameplay or input | Baseline control, reversible patches, per-mode UI and simulation timing tests |
| Full client rewrite exceeds resources | Feasibility and vertical-slice gates; retain wrappers and original clients |
| Script ABI or asset formats unavailable | Identify gaps early; decide compatibility strategy explicitly; do not redistribute proprietary code |
| Legacy/native mixed combat diverges | Validate separately; allow segregated pools/campaigns; no premature compatibility claims |
| GPL or third-party binary redistribution issues | Preserve source/license provenance and notices; review each dependency separately; legal advice as needed |
| Premature shared abstractions | Extract only after two implementations and regressions; version interfaces |
| Manager compromises worker isolation | Separate processes/databases/secrets; private admin API and constrained permissions |
| New tooling destabilizes existing projects | Follow shared utility registry and versioning; do not overwrite working tools or modify without permission |

## 13. Governance and sources

This is a proposed program-level roadmap derived from owner decisions in the current planning discussion and the uploaded December 4 investigation archive. Preserve the existing technical authorities: `AGENTS.md`, `docs/RESEARCH_PROTOCOL.md`, `docs/TOOLCHAIN.md`, `docs/RESEARCH_STATUS.md`, `docs/implementation-roadmap.md`, `docs/project-status.md`, `docs/INVESTIGATION_BACKLOG.md`, `research/open-questions.json` and current reviewed research-store records. Exact paths must be reconciled against the live repository at kickoff; the uploaded archive is a flattened documentation snapshot, not the current source tree.

Client baseline references: `gog-wrapper-investigation.md`, `PATCH-MANIFEST.md`, `TESTER-README.md`. Cross-title reference: D4v1ks repository linked in B1; source inspection established implementation paths but did not verify runtime behavior. Licensing: the supplied SFC3 `LICENSE.MD` states GPL-3.0-or-later; the OP repository is GPL-3.0. This is encouraging for future reuse, but license compatibility, attribution, source obligations and third-party dependency terms must be assessed before incorporation. No code has been imported by this roadmap.

Maintain dated decision records, explicit phase status and dependencies. Update this roadmap when the owner changes scope or approves a gate; never rewrite historical findings to match a desired outcome. No source-tree changes, commits or pushes are implied by adopting these planning documents.
