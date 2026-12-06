# Codex Execution Plan — Starfleet Command Preservation Platform

**Planning baseline:** December 5, 2026  
**Companion:** [MASTER_ROADMAP.md](MASTER_ROADMAP.md)  
**Mode:** Research-first; implementation currently deferred unless explicitly authorized.

> [!IMPORTANT]
> Read this document as an execution policy and work queue, not permission to execute all future phases. SFC3 takes priority. Orion Pirates Phase 1 is comparative only. Independent OP static analysis, new game code, native networking and replacement clients remain deferred. Preserve the existing `AGENTS.md` and research protocol. Do not commit or push unless requested.

## 1. Kickoff and authority

At the start of an authorized session:

1. Inspect the actual repository root, current branch, HEAD, `git status --short`, and local worktree layout. Preserve all existing changes; do not reset, stash, clean, checkout over, or overwrite unrelated work. Do not assume a branch named in this plan exists.
2. Read `AGENTS.md`, `docs/RESEARCH_PROTOCOL.md`, `docs/TOOLCHAIN.md`, `docs/RESEARCH_STATUS.md`, `docs/implementation-roadmap.md`, `docs/project-status.md`, `docs/INVESTIGATION_BACKLOG.md`, `research/open-questions.json`, the most recent relevant dated notes and reviewed research-store records. Resolve actual file paths rather than guessing from the flattened documentation snapshot.
3. Reconcile the documented status with current source and evidence. Record baseline revision, branch, work authorization, changed paths, missing inputs and relevant claim IDs. Do not retroactively treat old reports as current execution results.
4. Review `C:\Utilities\TOOLS.md` and existing local tools before adding anything. Existing host is Windows; project root documented as `D:\Dev\SFC3Dynaverse`. Ghidra is documented at `C:\Utilities\ghidra_12.1.3_PUBLIC`; x32dbg at `C:\Utilities\x32dbg`. Verify architecture, version, actual paths and dependencies. Use copies when migrating Ghidra projects. Do not install duplicate tools or modify shared utilities as housekeeping.
5. Confirm whether the owner has authorized ordinary research, a persistent goal, or a specific implementation slice. The last known backlog explicitly paused goal mode and deferred coding. This plan does not restart that goal. A single request to investigate does not grant permission to code, deploy, run live captures, or enable settlement.
6. Write or update sanitized research reports, reviewed claims and backlog entries only within authorized scope. New tooling, parser changes, production changes and other code changes require a separate explicit go-ahead. Use existing deterministic sidecars first.

### Scope and priority rules

| Priority | Work class | Present status |
|---|---|---|
| P0 | SFC3 current tactical research and critical integrity findings | Active research; coding deferred |
| P1 | OP Phase 1 comparison specifically targeting unresolved SFC3 questions | Authorized research scope |
| P2 | SFC3 graphics-wrapper investigation and planning | Secondary; isolated; code/patch changes need explicit approval |
| P3 | Independent OP baseline, code and OP wrapper | Deferred pending owner gate |
| P4 | Native networking, replacement clients, shared extraction and manager | Deferred pending relevant gates |

A blocked high-priority task may yield to another authorized SFC3 research task. It must not promote a deferred workstream. Retain unresolved questions with explicit blockers rather than marking them complete or retrying the same exhausted search.

## 2. Evidence, provenance and research method

Use the existing evidence-first, sidecar-first model. Original SFC3 runtime and packet observations define observed wire/behavior in their tested scope. Matching executable analysis establishes static code behavior, not automatic runtime reachability. Distributed server-kit data governs supplied configuration; documented scripting APIs establish their stated contract, not undocumented semantics. Community implementations and cross-title analogies generate hypotheses only. Do not collapse these sources into a single truth ranking when their scope differs.

### Evidence classifications

| Label | Meaning |
|---|---|
| Runtime confirmed | Reproduced in a specified original/official client or server, with recorded conditions |
| Wire confirmed | Captured message or sequence with exact endpoint/build/provenance where known |
| Static confirmed | Supported by matching executable disassembly, producers/consumers and reachable scope as established |
| Documented contract | Original kit or SDK states the behavior in a defined scope |
| Comparative lead | OP community code or other cross-title reference; not authority for SFC3 |
| Custom implementation | Behavior of a community server/script/patch, not established retail behavior |
| Hypothesis | Testable but unconfirmed interpretation |
| Contradicted / rejected | Evidence conflicts with a prior proposal; retain the history |
| Blocked / unavailable | Requires external input, tester, artifact or authorization |

Retain original build identity and exact artifact hash for each record. Do not describe an unknown or modified binary as retail. Offline Conquest observations do not establish online Dynaverse routing. Do not transfer field meanings by similar offsets, names or decompiled function shapes alone. Track contradictions; do not silently replace earlier conclusions.

Use `research/database/research.local.sqlite3` via `tools/research_store.py` as documented; inspect current CLI/help and schema before invoking. The research store is not the campaign database. Imports are staged; acceptance needs explicit reason and evidence. Use bounded deterministic sidecars for extraction, indexing, byte comparison and inventory. Escalate to reasoning agents only for meaningful interpretation; primary orchestrator adjudicates conflicts. No automatic import of external conclusions into accepted SFC3 claims.

### Required research record

```yaml
id: <existing or proposed stable research ID>
title: <single falsifiable question>
workstream: A | B1 | C1
status: proposed | in_progress | confirmed | partial | blocked | rejected
scope:
  title: SFC3 | SFC2OP
  mode: retail | official_patch | community_modified | offline | online | unknown
  build_sha256: <hash or unknown>
  server_revision: <revision or not applicable>
source:
  artifact_id: <local evidence reference>
  source_commit: <external repository commit if applicable>
  file_function_lines: <location>
method:
  tool_version: <verified version>
  command_or_procedure: <reproducible procedure>
  inputs: <hashes and config>
observation: <what was actually seen>
interpretation: <bounded inference>
contradictions: <references or none known>
validation: <test or static discriminator>
result: <expected and observed, separately>
limitations: <remaining uncertainty>
next_action: <one useful next step or blocker>
```

Use the live store's existing fields and IDs; this YAML is a report convention, not a request to change its schema.

## 3. Immediate work order — Orion Pirates comparative research (B1)

### B1-00 — Reference intake

Read [D4v1ks/SfcOpServer_Public](https://github.com/D4v1ks/SfcOpServer_Public) as a pinned external reference. Record repository URL, branch, commit, license, project version and target client. The prior inspection observed `master` HEAD `b1e776740741a3f15d5ba6505a6f4d0527798c38` (README update, 2026-04-07) and code snapshot `64d284edf7159af3a57380548a4eafac06dd416c` (1.0.0.10, 2021-02-08), C#/.NET 5, client 2.5.6.4. Revalidate before relying on these identifiers. Keep reference read-only, outside tracked implementation paths. Do not run bundled binaries or scripts. Inventory archive entries and hashes before safe extraction of relevant research materials; no automatic execution, proprietary redistribution or code import.

Deliverable: `research/comparative/sfc2op/reference-inventory.md` (proposed path; adapt to existing layout).

### B1-01 — Draft and launch lifecycle (highest relevance)

Inspect `SfcOpServer/Servers/_GameServer/Draft.cs`: `TryGetMission`, `TryCreateMission`, `ProcessDrafts`, `AddTeam`, `PrepareMission`, `R_SendConfig`, `R_SendMission`, `R_StartMission`, `TryLeaveMission`. Trace entry conditions, draft identities, expected/accepted/forfeited/received/started/reported participant states, host selection and transfer, team construction, config versus payload delivery, acknowledgment, start, timeout and cleanup. Follow callers in `Process.cs`, `Campaign.cs` and port handlers. Identify custom configuration and script assumptions.

Cross-check against SFC3 `tBattleItem`, `tMatchedMission`, `tPushMatchedMission::tResponse`, ready-to-play, dynamic host endpoint, trailing launch words and existing static producer/consumer findings (R03, R05, R09). For each proposed correspondence, record SFC3 evidence and what would disprove it. No OP opcode, field size, relay, port or timer may be imported as an SFC3 constant without independent validation.

Deliverable: `mission-lifecycle.md` with separate OP sequence, SFC3 observed sequence, comparison table and unanswered transitions.

### B1-02 — Tactical completion and trust boundary (highest relevance)

Inspect `Process.cs::Q_5_2`, including dispatch, buffer parsing, reporter identity, host flag, coordinates, reported teams, ownership, returned ships, damage/stores/officers, victory, signed prestige/bonus, next-mission fields, medals/events, fleet reconstruction and cleanup. Record what is actually enforced versus asserted or assumed. Examine when state is modified and duplicate/interruption behavior; do not copy the handler into SFC3.

Compare against SFC3 offline completion decoder, `tMissionCompleteResults`, `tReadyToPlayRequest::tResponse`, DataValidator and MissionMatcher route findings, completion trust boundaries, and R04/R10/R11/R12. Trace field similarities without asserting online compatibility. Identify new capture search terms or static entry points only if they materially differ from exhausted R11 scans. Propose safe settlement contract: decode, authenticate, bind, validate, apply once atomically and notify. Implementation waits for G-CODE.

Deliverable: `completion-comparison.md` with field-level comparison (type/order/width/endianness only where verified), authority matrix, and recommended SFC3 discriminating tests.

### B1-03 — Custom mission script and `NextMissionTitle`

Inventory `SfcOpServer/Dependencies/Mission script.zip` safely. Establish whether available materials are source, compiled binaries, configs or a mixture; record missing dependencies. Static inspection only within authorization. Compare mission script identity and how the OP replacement expects ship IDs encoded as hexadecimal text in `NextMissionTitle`. Determine where those values are produced, their role in destroyed/captured ships, and whether this is an extension rather than an original OP requirement. Do not infer script production from server consumption alone.

Compare to original SFC3 scripting inventory, D/E script hashes, kit assets, R09 and observed completion fields. Identify original SFC3 APIs, their documented semantics and actual callers. Custom workaround is not a recovered native rule. A future optional custom script path would require separate compatibility, licensing and owner approval.

Deliverable: `script-comparison.md`, with native/custom/unknown classification and a safe controlled validation plan.

### B1-04 — Ship state and combat recovery

Inspect `Ship.cs`, `ShipDamage.cs`, `ShipStores.cs`, `ShipOfficers.cs`, `ShipData.cs` and relevant routines in `Data.cs`, including damage/stores/officer updates, automatic repair/resupply, ship cost and temporary replacement. Compare to SFC3 `tShip`/`tTNGShip` canonical model, spare-parts initialization and repair queue, weapon-state indexing, config flags, ship replacement and officer progression. Focus on R01/R02/R06/R07/R08/R10. Identify only testable semantic analogies; OP weapon, drone/fighter, fleet and officer rules are not SFC3 rules.

Deliverable: `ship-state-comparison.md`, identifying evidence-supported leads, conflicts, title-specific fields and follow-up actions.

### B1-05 — Campaign services and strategic simulation

Inspect `Campaign.cs`, `Data.cs` (population, CPU movement, pressure, ownership, economics and auctions), `ManInTheMiddle.cs`, directory, GameSpy and IRC service implementations. Identify useful ordered scheduling patterns, lifecycle isolation, persistent AI design, and reference-server observation approaches. Map to existing SFC3 milestones M7, M11–M15. Defer comprehensive OP mechanics reconstruction: document high-value leads for SFC3 and future reference only. OP empire/cartel pressure, economy formulas and custom timing are not SFC3 authority.

Deliverable: `strategic-and-service-leads.md`, ranked by current SFC3 relevance.

### B1-06 — Reconciliation and closure

Consolidate B1 deliverables into a short `comparative-summary.md` and a machine-readable cross-reference index if existing tools support it. For each lead specify source, SFC3 claim/backlog ID, classification, current confidence, exact validation test, priority, and whether it changes current work. Add only actionable SFC3 tasks to the existing backlog. Mark non-applicable and rejected leads with reasons. Report uninspected inputs or unavailable runtime separately.

B1 is complete when the scoped questions are reviewed, findings are attributable, and relevant leads are dispositioned. It does not require implementing the leads or exhaustively reverse engineering OP. Do not start B2, create the OP investigation branch, or resume deferred coding on completion.

## 4. SFC3 critical-path work packages (A)

Maintain original M1–M15 order and the documented M7 tester exception. These packages organize work; the detailed original milestones and current backlog remain authoritative.

| ID | Current research deliverable | Later implementation and acceptance (G-CODE required) |
|---|---|---|
| A-R1 | Map R03/R05/R09 to exact launch fields, state, timing and script identity; identify missing runtime discriminator | M8/M9: valid offer, binding, match, readiness, playable deterministic battle, rollback on failure |
| A-R2 | Map completion serializer/receiver/dispatch route; separate DataValidator results from MissionMatcher lifecycle; obtain complete online capture if available | M10: validated result, correct ship/character/hex state, usable return, restart-stable exactly-once application |
| A-R3 | Document R04 interrupted auction/mission writes and offer binding; design fault scenarios without changing production | Atomic transactions, idempotent unique result/auction settlement keys, rejection and recovery tests |
| A-R4 | Maintain R01/R02/R06/R07/R08/R10 scope and discriminators | M11: correct damage/stores/spare parts/weapon indices, replacement, officers, rewards and terminal cleanup |
| A-R5 | Record second-client/tester prerequisites and safe baseline | M6/M7/M13: contested auctions, all factions, concurrency, multiplayer participation and chat |
| A-R6 | Derive original strategic behavior from kit, static/runtime evidence; do not invent simulation rules | M12: reproducible encounters, AI, economy, territory, long-run/restart tests after G-MISSION |
| A-R7 | Document settings, mod provenance, security/deployment requirements | M14/M15: validated config, account/key security, backup/restore, standalone packaging and optional management |

### Implementation slice contract (only after authorization)

Every slice must include: target evidence and explicit assumptions, current contract, design/change list, touched files, tests, migration/backward compatibility, rollback strategy, and exit criteria. Prefer small changes that can be tested without enabling public functionality. Do not hide a protocol failure by forcing a UI state or fabricating a success response. Before state mutation parse complete message with bounded lengths, verify identity and ownership, and enforce lifecycle invariants. Settlement must be transactional and replay-safe. Use disposable database copies, never the real E-baseline account set. Run unit/fixture and restart/fault tests before manual client validation. Record actual test results, not expected passes.

If live capture is required, produce a short tester instruction sheet: exact build/hash, server revision, test accounts, initial state, expected actions and observables, capture start/end, relevant logs, redaction and restoration. Wait for the tester result while proceeding with other authorized static questions. Do not claim live debugger access or execute interactive tests without it.

## 5. Client compatibility work packages (C1 now only when assigned)

Review `gog-wrapper-investigation.md`, `PATCH-MANIFEST.md`, `TESTER-README.md` and related logs before proposing modifications. The confirmed GOG input EXE SHA-256 is `1717552A3033356BB3BAE095F9CBD358658BEE8839FA94895EE06B4A33A274ED`; supported tester build 1.01 build 534. Verify current input and component hashes from manifest. Do not patch the original installation or D/E controls directly.

| Task | Investigation | Exit evidence |
|---|---|---|
| C1-00 | Reconcile existing launch scripts, wrapper and patch manifest; inventory clean GOG versus modified baselines | Hashes, rollback, tested launch chain and unresolved faults |
| C1-01 | Trace DirectDraw/D3D initialization, mode transitions, present and logical surface sizes | Render path diagram; known crash sites and independent discriminators |
| C1-02 | Locate resolution, aspect, viewport and camera dependencies | Native resolution/mode test plan; distinguish wrapper-only and EXE-bound behavior |
| C1-03 | Trace UI layout, fonts and input coordinate mapping | Screenshots, expected logical/display coordinates, scaling/hit-test fixtures |
| C1-04 | Investigate high DPI, window state, Alt-Tab, multiple displays, frame pacing | Repeatable compatibility matrix and measured stability/performance |
| C1-05 | Design reversible installer and versioned configuration | Hash-gated dry run, restore plan, dependency/redistribution review |

Propose an isolated branch such as `client/sfc3-compat` only when authorized; reuse an existing branch if it exists. Code authorization must specify wrapper/config/patch scope. Never change server gameplay to accommodate a display patch. Any new patch group must identify exact supported builds, original bytes, replacement bytes, reason, behavior, validation and restore procedure in the local manifest. Do not ship originals, replacement proprietary binaries or third-party DLLs without rights. Wrapper test results must not be represented as original-client protocol validation unless the client modifications are proven irrelevant to that specific test.

## 6. Deferred work briefs — do not execute now

| Work package | Required start gate | Future deliverables |
|---|---|---|
| B2 independent OP research | G-OP and explicit approval | Branch from recorded checkpoint; retail/official hashes and kit inventory; Ghidra client/server exports; evidence store namespace; wire/service maps; tactical/strategic/gameplay contracts; runtime tests; separate community 2.5.6.4 comparison; approved implementation roadmap |
| B3 OP server implementation | G-OP-CODE and G-CODE | Licensing/adaptation ADR; independent workers and DB; original-client milestones analogous to A; deployment and release validation |
| C2 OP wrapper | G-WRAP and explicit approval | Title-specific graphics baseline, comparative wrapper feasibility, independent test package and matrix |
| D1/D2 native network design | Explicit architecture research approval | Per-title listener/transport inventory, port budget, threat model, protocol ADR, patch-vs-rewrite decision, legacy/native compatibility matrix |
| D3/D4 native implementation | G-NATIVE and G-CODE | Test gateway, direct login/session, campaign APIs, capability negotiation, chat, reconnect, measured native-only listeners; tactical transport and mixed-client proof or segregation |
| E1/E2 SFC3 new EXE | G-CLIENT and scoped approval | Asset/script/simulation inventory, licensing review, technology ADR, vertical-slice executable, behavior fixtures, feasibility decision |
| E3 full SFC3 client | Accepted E2 plus separate coding approval | Data loaders, rendering/UI/input/audio, tactical systems, AI, mission runtime, single-player/skirmish, campaign integration, native multiplayer, reference scenario matrix |
| E4 OP new EXE | Validated SFC3 client architecture, OP baseline and approval | OP-specific compatibility slice and reconstruction; reuse only proven generic services |
| F shared platform/manager | G-SHARE for extraction; separate approval for manager prototype | Common boundary ADR, tests across titles, independent workers, lifecycle/admin API, port allocation, backups, mod/asset config, optional web manager, crash isolation |

No deferred brief is an active backlog item. Use the master roadmap for full phase scopes and exit gates. A future approved phase must be decomposed into bounded tasks after inspecting its actual inputs rather than executing placeholder implementation steps.

## 7. Branching and repository policy

Proposed names, not existing branches or instructions to create them now:

| Branch or workspace | Purpose | Timing |
|---|---|---|
| Current SFC3 development/research branch | Primary server investigation, B1 comparative notes, authorized fixes | Now |
| `client/sfc3-compat` | Isolated wrapper and display compatibility | Existing branch or explicit authorization |
| `research/sfc2op` | Independent original retail and official OP baseline | After G-OP |
| `feature/sfc2op-server` | OP implementation based on accepted baseline | After G-OP-CODE |
| `client/sfc2op-compat` | OP display fixes | After G-WRAP |
| `research/native-networking` / `feature/native-networking` | Protocol design and later implementation | Separately approved |
| `research/client-sfc3` / `feature/client-sfc3` | New client feasibility and later code | After G-CLIENT |
| `research/client-sfc2op` / `feature/client-sfc2op` | New OP client | Deferred |
| `feature/platform-manager` | Shared management layer | Deferred |

Use worktrees only when appropriate and authorized. Research branches must not merge experiments or raw data into production accidentally. Preserve ignored raw assets, Ghidra projects, captures, private logs, DBs and credentials. Pin external source references by commit. Store sanitized notes and independently authored code only. The current supplied license is GPL-3.0-or-later; the OP project is GPL-3.0. Do not infer blanket permission to distribute original game assets or all bundled dependencies. If code reuse is approved later, maintain license text, source/attribution obligations and explicit origin records.

## 8. Session execution loop and stopping rules

For any authorized sustained investigation, repeat bounded cycles:

1. Recover current state and choose the highest-priority actionable open item with a real discriminator.
2. Write a brief hypothesis/test plan, budget scope and stop condition. Run deterministic sidecars first; inspect only necessary outputs.
3. Interpret evidence, cross-check contrary findings and update the research record/store through its review workflow.
4. Produce a checkpoint with claims changed, tasks completed, blockers, test evidence, next discriminating action and modified paths. Preserve history across compaction.
5. If another task remains within the active authorized scope, continue rather than requesting routine confirmation after every subtask. Do not claim to continue outside the actual session, bypass tool permissions, or automatically restart paused goal mode.
6. Stop when requested, when the authorized objective is satisfied, when all remaining authorized routes are blocked/exhausted, or before an authorization boundary, destructive operation or required unavailable runtime test. A blocked lane alone is not a global blocker. Report exact missing prerequisites.

Do not endlessly re-run the same search, scan or decompilation. Record a negative result and a reason to reopen. No arbitrary task-count target and no artificial completion percentage. A finished comparative task does not complete SFC3.

### Checkpoint template

```markdown
## Checkpoint — <date/time UTC>
- Branch / HEAD / working tree status:
- Authorized scope and phase:
- Question(s) addressed:
- Evidence inputs / hashes / tools:
- New confirmed findings (with scope):
- Static findings / comparative leads / hypotheses:
- Contradictions and rejected approaches:
- Tests actually run and results:
- Files changed (including pre-existing changes preserved):
- Blockers and prerequisites:
- Next discriminating action:
- Deferred phases untouched:
```

## 9. Suggested documentation placement

Place the two planning documents together, preferably under `docs/roadmap/` after confirming live paths and owner approval. Retain `docs/implementation-roadmap.md` as the authoritative SFC3 implementation order. The public `PROJECT_STATUS.md` remains a status report rather than an agent directive. Add links to these documents from README or AGENTS only if explicitly requested; do not overwrite those files or current roadmap.

Proposed new comparative notes belong under `research/comparative/sfc2op/` or the existing research documentation convention. Store only sanitized reports and indexes; raw snapshots stay local. Update existing `RESEARCH_STATUS.md`, `INVESTIGATION_BACKLOG.md`, `research/open-questions.json` and reviewed claim records where supported, without duplicating IDs or inventing a second canonical backlog. When a new file/format conflicts with existing conventions, preserve the existing convention and explain the adaptation.

## 10. Immediate Codex kickoff prompt

Copy the following into Codex after placing both planning documents in the repository:

> Read `AGENTS.md`, the existing research protocol/toolchain/status/backlog, the original SFC3 implementation roadmap, and the new `MASTER_ROADMAP.md` and `CODEX_EXECUTION_PLAN.md`. Reconcile the current branch, evidence and worktree with the December 4 baseline without overwriting anything. SFC3 remains the sole primary development project. Execute only authorized research: begin B1 comparative SFC2OP investigation, first B1-00, then B1-01 through B1-06 in dependency order where applicable, while prioritizing active SFC3 research questions and avoiding repeated exhausted scans. Treat D4v1ks's implementation as non-authoritative for SFC3; independently validate every proposed correspondence against original SFC3 evidence. Keep findings scoped, versioned, reproducible and linked to existing backlog/claim IDs. Use existing deterministic tools; do not write new tooling or change server/client gameplay, decoders, production settlement, baseline installs, databases or shared utilities under this research-only instruction. Derived research reports and reviewed research-store updates are permitted under existing policy. Do not create the independent OP branch, start OP implementation, begin client wrapper coding, native networking, new executables or manager work. Do not resume a paused persistent goal automatically, commit, push, deploy, install new tools or redistribute proprietary files. Continue through actionable authorized research within the session rather than pausing for routine confirmation. Stop at actual blockers or authorization boundaries; produce a final checkpoint and precise proposed next actions. Keep the existing SFC3 technical roadmap intact.

## 11. Definition of completion for this assignment

- Reference is pinned and safely inventoried.
- Scoped OP launch/completion/script/ship/strategic leads are documented and classified.
- SFC3 evidence is cross-referenced and independently evaluated; unsupported claims remain hypotheses.
- Current SFC3 research records and actionable backlog reflect relevant discoveries without inventing new authority.
- Unavailable captures, script sources, runtime access or other prerequisites are explicitly reported.
- No unauthorized implementation, phase transition, branch creation, deployment, source import, commit or push has occurred.

This completes the B1 assignment only. It does not satisfy G-OP, G-CODE or any later gate. The owner decides when SFC3 is meaningfully complete and when to authorize the next phase.
