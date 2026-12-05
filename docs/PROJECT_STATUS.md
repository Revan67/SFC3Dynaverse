# Star Trek: Starfleet Command III — Replacement Dynaverse Server

**Development progress report and roadmap**  
**Last updated:** December 4, 2026  
**Development stage:** Functional campaign infrastructure / tactical mission research and development

> [!IMPORTANT]
> The replacement server has a working strategic campaign foundation, including persistent characters, ships, campaign time, and the core campaign facilities. The complete online tactical mission lifecycle has not yet been demonstrated. The project is not ready for public deployment, and no release date has been announced.

## Table of Contents

- [Introduction](#introduction)
- [Current Project Status](#1-current-project-status)
- [Completed Systems](#2-completed-systems)
- [Tactical Missions](#3-current-development-focus--tactical-missions)
- [Recent Research Progress](#4-recent-research-progress)
- [Research Methodology](#5-development-and-research-methodology)
- [Development Roadmap](#6-current-development-roadmap)
- [Client Compatibility](#7-client-compatibility-and-modern-systems)
- [Next Milestone](#8-what-comes-next)
- [Closing Thoughts](#closing-thoughts)
- [Evidence and Scope](#evidence-and-scope)

## Introduction

Over the past several months, I have been working on developing a modern replacement server for *Star Trek: Starfleet Command III*, with the long-term objective of restoring and preserving the game's persistent Dynaverse multiplayer experience.

Rather than simply attempting to keep the original server software operational on modern systems, this project involves reconstructing the server infrastructure, networking protocols, database systems, and campaign mechanics that SFC3 expects.

The objective is to maintain compatibility with the original game client while providing a modern, maintainable, and eventually expandable server platform. Wherever possible, the original game's mechanics and behavior are being preserved through analysis of the original server kit, client executables, scripting documentation, network captures, and controlled gameplay testing.

The project has reached a point where a substantial portion of the campaign infrastructure is operational. However, there is still considerable work ahead before it can be considered a complete replacement for the original Dynaverse server.

## 1. Current Project Status

The replacement server currently supports the fundamental experience of connecting to a server, creating a character, entering the campaign, navigating the strategic map, purchasing and configuring ships, and managing officers and persistent character state.

The primary development objective is now connecting these systems to the tactical mission environment and ensuring that the results of combat are correctly reflected in the persistent campaign.

| System | Status |
| :--- | :--- |
| GameSpy authentication replacement | Operational |
| Account creation and management | Operational — core functionality |
| Server discovery and connection | Operational |
| Network protocol reconstruction | Substantially implemented; ongoing |
| Character creation | Operational |
| Character persistence | Operational |
| Campaign map | Operational |
| Strategic movement | Operational |
| Campaign clock | Operational |
| Ship ownership and persistence | Operational |
| Supply Dock | Operational |
| Ship Refit | Operational |
| Officer management | Operational |
| Shipyard | Operational — single-player transactions |
| Multiplayer auctions | Additional development and validation required |
| News system | Basic implementation operational |
| SQLite database | Operational |
| Mission availability | Partially implemented |
| Tactical mission launch | Under development |
| Tactical result decoding | Implemented for offline analysis |
| Online combat result processing | Not implemented end to end |
| Post-battle ship repair and recovery | Under investigation |
| Officer experience and casualties | Under investigation |
| Random encounters | Planned |
| Dynamic campaign simulation | Planned |
| Territorial conquest | Planned |
| Multiplayer chat | Planned |
| Mod management | Planned |
| Server administration GUI | Planned |
| Public deployment | Not yet ready |

> [!NOTE]
> Operational systems have demonstrated their core functionality. This does not necessarily mean that every multiplayer scenario, failure condition, or edge case has been validated.

## 2. Completed Systems

### Authentication and Networking

One of the earliest challenges was reconstructing the infrastructure originally provided by GameSpy and the associated SFC3 networking services. The replacement server now provides compatible authentication and connection infrastructure, allowing the game client to establish a connection without relying on the original GameSpy services.

The following functionality is operational:

- Account registration and authentication.
- Player profile creation and retrieval.
- Server discovery and campaign connection.
- GameSpy-compatible networking services.
- GT2 and nSwitch connection establishment.
- Dynamic game-port authentication.
- Configurable CD-key verification policies.
- Character login and reconnection.
- Session establishment and character identity management.

The foundation is in place for independently hosted SFC3 campaign servers. Additional work remains regarding concurrent connections, session administration, account recovery, and the security requirements associated with public-facing servers.

### Persistent Database Infrastructure

The replacement server has transitioned from its original prototype persistence system to a relational SQLite database. The campaign is no longer dependent on loosely associated files for storing player and campaign information.

The database currently maintains:

- Player accounts and characters.
- Ship ownership and persistent ship identities.
- Ship configurations and installed equipment.
- Ship stores and consumables.
- Officer records and station assignments.
- Campaign map information.
- Campaign time and progression.
- Shipyard auctions and settlement records.
- News entries.
- Prepared mission records.
- Campaign initialization and asset provenance.

A new campaign can be initialized from a pristine database template generated using original server-kit assets. The database architecture also supports schema migrations, providing a foundation for future development without requiring existing campaigns to be rebuilt whenever new functionality is introduced.

### Character Creation and Persistence

Character creation is functional across all four playable factions:

- United Federation of Planets.
- Klingon Empire.
- Romulan Star Empire.
- Borg Collective.

New characters receive faction-appropriate starting locations, ships, equipment, supplies, and officer assignments. Characters retain their identity, prestige, ship configuration, assigned officers, and strategic position when disconnecting, reconnecting, or restarting the server.

### Campaign Map and Strategic Navigation

The original 51 × 34 campaign map from the released server kit has been incorporated into the replacement server. The client can successfully display the campaign map, identify the player's location, center the map on the player's ship, and navigate between hexes.

Both adjacent-hex and multi-hex movement have been demonstrated. Player movement and location are persistent across server restarts and reconnections.

At present, the map provides the foundation for strategic gameplay. Dynamic territorial changes, AI fleet movements, economic simulation, and combat-driven changes to the campaign map will be introduced in later development stages.

### Campaign Clock

The original campaign clock has been reconstructed, including the relationship between campaign turns, years, stardates, and turn duration. The replacement server maintains a persistent campaign clock rather than relying on provisional values or player activity to advance time.

Validated functionality includes:

- Correct stardate formatting.
- Automatic campaign turn progression.
- Client progress-bar updates.
- Campaign year rollover handling.
- Persistent time across server restarts.
- Turn-based scheduling.
- Auction settlement on configured turn boundaries.

Testing confirmed that the client could remain connected while campaign time progressed through multiple consecutive turns without crashing or disconnecting. This clock will eventually govern mission expiration, AI activity, economic progression, territorial simulation, and other time-dependent campaign systems.

### Persistent Ship Architecture

A significant amount of development has gone into reconstructing how SFC3 represents and exchanges ship information. The replacement server now maintains a canonical persisted ship representation (`tShip`), rather than generating separate and potentially inconsistent ship data for individual facilities.

The Supply Dock, Refit, Officer Management, Shipyard, character login, and strategic map all reference the same underlying ship. Persistent ship information includes its identity, hull configuration, installed equipment, consumables, damage-related data, and officer assignments.

This is particularly important because incomplete or inconsistent ship serialization can cause client-side validation failures, incorrect ship configurations, or problems when transitioning between facilities. The current architecture establishes the foundation required to transfer ships into tactical combat and reconcile their condition when they return.

### Supply Dock

The Supply Dock is operational and has been validated through client testing. Players can purchase and sell supported consumables, including shuttles, marines, and mines, with the server maintaining the corresponding inventory and prestige values.

Implemented functionality includes:

- Purchasing and selling supplies.
- Ship-specific storage capacities.
- Supply pricing and prestige accounting.
- Updating the client's ship information.
- Returning to the Supply Dock interface following a transaction.
- Persistent inventory across reconnections.

Additional research is underway regarding spare parts, particularly how they interact with tactical repairs, engineering officer skills, and post-mission replenishment.

### Ship Refit

The Refit facility is operational. Players can remove and install compatible equipment, save their ship configurations, and retain those configurations across subsequent logins.

An earlier issue involving valid ship configurations being incorrectly rejected as overloaded was traced to incomplete ship serialization. Correcting the underlying ship representation resolved the demonstrated problem.

The current system supports persistent equipment changes and associated prestige accounting while retaining the original client's ship configuration behavior. Further regression testing will cover a wider selection of ship classes, equipment combinations, and invalid configurations.

### Officer Management

The Officer Management facility has been implemented and validated with the game client. Players can review available officers, cancel prospective transfers, replace assigned officers, and maintain persistent assignments across all six officer stations.

Officer transfers are reflected in the ship's actual configuration rather than being maintained as a separate facility-specific roster. The original game's officer progression, combat casualties, recovery, and the transfer of officers between replacement ships are being investigated as part of the tactical gameplay work.

### Shipyard

The Shipyard supports its core purchasing and auction functionality. Players can browse available ships, inspect their configurations, place persistent bids, and receive ships following successful auction settlement.

Implemented functionality includes:

- Ship catalog generation.
- Ship selection and preview.
- Persistent auction bids.
- Turn-based auction closing.
- Single-player auction settlement.
- Ship trade-in calculations.
- Awarding complete, configured ships.
- Maintaining persistent ship identity and officer assignments.

A successfully awarded ship can subsequently be accessed through the other campaign facilities. Additional work is required for contested multiplayer auctions, simultaneous bidding, outbid notifications, accounting during interrupted transactions, and economic edge cases, including same-template bidding.

### Campaign News

A basic campaign news system is operational, with news entries successfully displayed in the game client. This will eventually be expanded to include automatically generated reports concerning battles, territorial changes, political developments, and other campaign events.

## 3. Current Development Focus — Tactical Missions

Tactical missions represent the largest remaining component of the original Dynaverse gameplay loop.

While the strategic campaign infrastructure is functional, a player cannot yet reliably accept a mission on the replacement server, enter tactical combat, complete that mission, and return to the campaign with all resulting changes correctly applied.

This is not simply a matter of sending the client a mission name or a list of enemy ships. SFC3 uses a relatively complex sequence of communications between the campaign server, participating clients, mission-matching infrastructure, and result-validation systems. Substantial progress has nevertheless been made toward reconstructing this process.

### Mission Availability and Selection

The protocol structures responsible for populating the client's mission interface have been identified. Serialization and parsing support has been developed for mission offers and battle-item updates (`tBattleItem`), including regression testing against previously captured reference traffic. The replacement server also contains initial mission-selection handling.

Remaining work includes:

- Generating actual campaign mission offers.
- Publishing those offers to the client.
- Associating offers with authoritative campaign and character state.
- Handling expiration, refresh, rejection, and cancellation.
- Preventing invalid or duplicate mission selections.
- Selecting compatible mission scripts from the original game data.

The distinction between determining that a character is eligible for a mission and actually publishing that mission to the client's interface has now been established.

### Tactical Mission Launch

The structure of the original matched-mission launch request (`tMatchedMission`) has been reconstructed to a substantial degree. A previously captured launch message containing 2,824 bytes has been decoded in its entirety.

The recovered structure includes:

- Mission identification.
- Campaign time and strategic location.
- Tactical map selection.
- Game speed and campaign difficulty.
- Political environment information.
- Tactical host and session information.
- Participating teams.
- Human and AI-controlled ships.
- Ship configurations, equipment, damage, and supplies.

The general sequence used by the original server to prepare and launch a mission, including host acknowledgment and readiness messages, has also been identified.

The next implementation step is constructing valid mission data from the replacement server's own campaign state, transmitting it to the appropriate clients, and correctly coordinating the transition into tactical gameplay.

Although the message structure and much of the associated behavior are understood, a successful tactical launch originating from the replacement server has not yet been demonstrated end to end.

### Mission Completion and Results

Using controlled offline Conquest gameplay, mission completion data has been obtained directly from the game's serialization routines. Captured examples include a player-controlled noncombat mission, a player-controlled combat victory, and an engagement between AI-controlled ships.

These observations have provided valuable information about the structure used by SFC3 to represent battle outcomes (`tMissionCompleteResults`). Research has identified or substantially clarified:

- Participating teams and characters.
- Returned ship identities and configurations.
- Victory and defeat indicators.
- Regular and bonus prestige.
- Signed prestige penalties.
- Ship damage information.
- Supply and consumable counts.
- Subsequent mission information.
- Human and AI participation.

One observed combat victory produced a serialized reward of 150 prestige, consistent with the reported increase in the player's campaign balance following the mission. The offline completion decoder has subsequently been corrected to interpret signed prestige and accommodate the configuration flags observed in the original serialized results.

> [!WARNING]
> Offline Conquest and online Dynaverse gameplay cannot automatically be assumed to follow identical networking and persistence paths. A complete online mission completion capture remains one of the most important outstanding research requirements. The December 4 capture rescan examined 426 framed candidates without locating an online completion message; the known launch stream contains only 5.44 seconds of subsequent traffic.

## 4. Recent Research Progress

November and early December have primarily focused on understanding the less visible mechanics that determine what happens to a player's ship and character during and after combat. The objective is to reproduce these mechanics accurately rather than substitute simplified approximations for the original game's behavior.

### Spare Parts and Tactical Repairs

The fourth supply field in the original ship stores structure has been identified as spare parts. Analysis of the original client has established several important aspects of the tactical repair system:

- Spare parts are maintained as a distinct consumable.
- Engineering officer Repair skill influences their initial availability.
- A recovered initialization routine provides between three and eight parts according to skill level, subject to additional conditions.
- Spare parts are consumed when certain queued repair operations begin, rather than when they are initially queued.
- Duplicate repair targets are rejected.
- Tactical scripting functions can directly modify spare-parts counts.
- Base resupply and general stores replenishment follow different rules.

Further investigation has identified a code path in which constructing a new engineering component can reset the parts counter and trigger skill-based initialization. The remaining challenge is determining exactly when these behaviors occur during normal online gameplay, particularly when entering a mission, replacing engineering officers, interrupting repairs, and returning to the campaign.

### Damage and Weapon State

Research has identified a difference between the 24-entry tactical weapon span and the 25-entry stored weapon-state representation, including a shifted index mapping in one of the original server's update routines. The underlying weapon registration mechanism has also been traced.

The behavior itself is supported by executable analysis, although the intended relationship between every tactical weapon index and its persistent metadata still requires further investigation.

Additional work has clarified that certain configuration and damage flags cannot be interpreted as simple indicators of whether the associated data exists. The original game can serialize populated damage structures even when the corresponding flag is false. These details are essential to preventing equipment loss, incorrect damage restoration, and corrupted ship configurations after combat.

### Ship Destruction and Replacement

Research into the original server's ship replacement process has identified several stages involved in handling a destroyed or replaced ship:

- Calculating ship and equipment valuation.
- Transferring eligible officer information between ships.
- Evaluating officer casualties and recovery.
- Providing replacement officers where necessary.
- Distinguishing ship combat value from officer-related costs.
- Applying repair and supply-related accounting.

The static processing sequence is becoming better understood, but the complete financial and gameplay consequences still require controlled runtime validation.

### Officer Experience and Progression

Analysis has established that the original server evaluates 18 officer skills in a defined order, using skill-specific advancement probabilities and different chances for specialty and non-specialty skills.

The reviewed progression routine stops after the first successful advancement, meaning that a single invocation does not independently award improvements to every eligible skill. The original server configuration also contains separate advancement probabilities for different skill levels.

This provides a stronger basis for accurately reproducing officer progression rather than implementing an arbitrary experience system.

### Mission Security and Transaction Integrity

Recent testing has identified several important issues that need to be resolved before tactical settlement is enabled or the server is made publicly available:

- Stronger validation of accepted mission offers.
- Binding mission results to authenticated participants.
- Verifying host authority and participating ship ownership.
- Preventing duplicate mission rewards.
- Recovering interrupted auction settlements.
- Ensuring campaign and character changes are committed together.
- Recovering expired or interrupted tactical engagements.

Controlled tests using disposable databases have demonstrated that certain interrupted transactions require additional safeguards to prevent repeated financial changes. These issues are documented, and their correction will form part of the next implementation phase. The mission settlement tests involved a prototype helper rather than a live online completion route.

## 5. Development and Research Methodology

A considerable portion of the project involves reverse engineering and evidence gathering rather than conventional software development. The available documentation does not fully describe the original Dynaverse networking protocol or every underlying gameplay mechanic.

The project draws upon several complementary sources:

- The original released SFC3 server kit.
- Original database schemas and configuration files.
- SFC3 client and server executable analysis.
- Ghidra-generated disassembly and decompilation.
- Historical and controlled network captures.
- Original mission scripting documentation.
- Controlled Conquest gameplay observations.
- Automated protocol and persistence tests.
- Historical community documentation and forum discussions.

The investigation has progressed to the point where current client analysis exports contain more than 62,000 function entries. This does not mean every function has been individually understood or audited. Rather, it provides a substantial body of indexed executable information from which specific gameplay and networking behavior can be investigated.

An evidence-management system has been established to track executable versions, verified findings, unresolved questions, and previously rejected hypotheses.

| Evidence classification | Meaning |
| :--- | :--- |
| **Confirmed** | Captured on the wire or reproduced with the retail client. |
| **Static finding** | Supported by matching SFC3 executable code or serializers. |
| **Hypothesis** | Plausible but still requiring a focused test. |

An important principle throughout development is distinguishing between behavior that has been observed directly in the game, behavior established through executable analysis, and behavior that remains a hypothesis.

## 6. Current Development Roadmap

The roadmap is organized around dependencies rather than estimated release dates. Later gameplay systems depend on the reliable operation of earlier infrastructure. Checked items represent completed core functionality, not necessarily exhaustive regression coverage.

| Phase | Focus | Status |
| :--- | :--- | :--- |
| I | Core server infrastructure | Complete |
| II | Strategic campaign foundation | Core functionality complete |
| III | Campaign facilities | Core implementation complete; validation ongoing |
| IV | Tactical mission protocol and gameplay | Current development focus |
| V | Combat outcomes and recovery | Research underway |
| VI | Dynamic Dynaverse simulation | Planned |
| VII | Multiplayer completion | Planned / partially supported |
| VIII | Configuration and mod support | Planned |
| IX | Server administration and deployment | Planned |

### Phase I — Core Server Infrastructure

**Status:** Completed.

- [x] GameSpy authentication replacement.
- [x] Server discovery and connectivity.
- [x] Account and character creation.
- [x] Dynamic network sessions.
- [x] Persistent database architecture.
- [x] Original server-kit asset integration.
- [x] Campaign initialization.

### Phase II — Strategic Campaign Foundation

**Status:** Core functionality completed.

- [x] Original campaign map.
- [x] Faction starting locations.
- [x] Strategic ship movement.
- [x] Persistent character locations.
- [x] Campaign clock and stardates.
- [x] Persistent ship ownership.
- [x] Basic campaign news.

### Phase III — Campaign Facilities

**Status:** Core implementation completed; additional validation ongoing.

- [x] Supply Dock.
- [x] Ship Refit.
- [x] Officer Management.
- [x] Shipyard and ship acquisition.
- [x] Single-player auction settlement.
- [x] Shared ship configuration and persistence.
- [ ] Comprehensive facility regression testing.
- [ ] Contested multiplayer auctions.
- [ ] Economic edge cases and same-template bidding rules.
- [ ] Interrupted transaction recovery.

### Phase IV — Tactical Mission Protocol and Gameplay

**Status:** Current development phase.

This is the most significant outstanding milestone. The initial goal is a single, repeatable human-versus-AI mission that successfully completes the entire cycle.

- [ ] Generate and publish a valid deterministic mission offer.
- [ ] Allow the player to accept an authoritative mission offer.
- [ ] Construct a complete matched-mission request.
- [ ] Generate suitable AI opposition.
- [ ] Establish tactical hosting and participant readiness.
- [ ] Transition the player into a playable tactical mission.
- [ ] Receive and validate online mission completion results.
- [ ] Apply the results to the persistent campaign exactly once.
- [ ] Return the player to a fully functional strategic interface.

Individual protocol structures and prototype selection and settlement helpers already exist. The unchecked tasks represent the remaining end-to-end implementation and validation requirements, rather than an absence of prior work.

Random encounters and more complicated engagements will follow once this foundation is established.

### Phase V — Combat Outcomes and Recovery

**Status:** Research underway; implementation pending.

Once the basic combat loop is functional, development will expand to cover:

- [ ] Victory and defeat.
- [ ] Retreat and forfeiture.
- [ ] Ship damage and destruction.
- [ ] Ship replacement.
- [ ] Supply consumption and replenishment.
- [ ] Tactical and campaign repairs.
- [ ] Officer experience.
- [ ] Officer casualties and recovery.
- [ ] Prestige, promotion, and reward calculations.
- [ ] Tactical disconnections.
- [ ] Host loss.
- [ ] Campaign server restarts during engagements.
- [ ] Multiple human participants.
- [ ] Prevention of duplicate result settlement.

Every terminal mission outcome must return the character to a usable campaign state. Authentication, result ownership, and transaction integrity are also prerequisites for enabling live settlement.

### Phase VI — Dynamic Dynaverse Simulation

**Status:** Planned.

With the complete combat lifecycle operational, development will shift toward reproducing the broader dynamic campaign experience.

- [ ] Random mission generation.
- [ ] Dynamic encounters based on strategic location.
- [ ] AI-controlled campaign populations.
- [ ] AI strategic movement.
- [ ] Faction economies.
- [ ] AI ship generation and replacement.
- [ ] Territorial control and conquest.
- [ ] Strategic defense.
- [ ] Automated campaign events and news.
- [ ] Campaign objectives.
- [ ] Long-running persistent campaign simulation.

The intention is to provide a living campaign environment in which player actions and AI activity can have meaningful consequences beyond individual battles.

### Phase VII — Multiplayer Completion

**Status:** Planned / partially supported by existing infrastructure.

- [ ] Multiplayer campaign concurrency.
- [ ] Contested Shipyard auctions.
- [ ] Multiple human participants in tactical missions.
- [ ] Cross-player campaign notifications.
- [ ] Peerchat-compatible communications.
- [ ] Public and private chat channels.
- [ ] Connected player lists.
- [ ] Private messaging.
- [ ] Reconnection and session recovery across multiplayer scenarios.
- [ ] Rate limiting and public-server safeguards.

Multiplayer testing will become increasingly important as more of the tactical and strategic simulation systems become operational.

### Phase VIII — Configuration and Mod Support

**Status:** Planned.

SFC3 has a long history of community modifications, and supporting that community is an important part of the project's long-term direction.

The planned architecture uses the original server-kit data as an immutable baseline, with separate layers of mod-specific overrides. This will allow server operators to customize their campaigns without permanently modifying the original assets.

Planned configuration options include:

- [ ] Starting ships for each faction.
- [ ] Starting prestige.
- [ ] Ship availability.
- [ ] Campaign turn duration.
- [ ] Auction duration.
- [ ] Idle-disconnection settings.
- [ ] Campaign capacity.
- [ ] Economic parameters.
- [ ] Server networking configuration.
- [ ] Custom ship and equipment specifications.
- [ ] Ordered mod loading.
- [ ] Mod compatibility and conflict detection.

The eventual objective is to make operating a customized campaign considerably more accessible than manually editing numerous original configuration files. Some settings already have underlying server configuration; the remaining work concerns comprehensive operator-facing configuration and mod support.

### Phase IX — Server Administration and Deployment

**Status:** Planned.

The long-term intention is to provide a complete server package with a dedicated graphical administration interface.

Planned capabilities include:

- [ ] Starting and stopping server components.
- [ ] Monitoring server health and uptime.
- [ ] Viewing connected players.
- [ ] Account and session administration.
- [ ] Password resets.
- [ ] CD-key policy management.
- [ ] Campaign configuration.
- [ ] Database backup and restoration.
- [ ] Mod installation and management.
- [ ] Network configuration.
- [ ] Firewall and external connectivity checks.
- [ ] Server logs and diagnostic information.

Windows deployment utilities, service installation, and potential AMP integration are also on the longer-term roadmap.

### Critical Path

```mermaid
flowchart TD
    A[Authentication, database and strategic campaign] --> B[Shipyard, Supply Dock, Refit and Officers]
    B --> C[Mission generation and publication]
    C --> D[Tactical launch and readiness]
    D --> E[Combat completion and persistent settlement]
    E --> F[Combat recovery and multiplayer validation]
    F --> G[Dynamic campaign simulation]
    G --> H[Public server distribution]
    classDef operational fill:#25476b,color:#fff,stroke:#6d9bc7
    classDef current fill:#75491d,color:#fff,stroke:#d7a365
    classDef planned fill:#414752,color:#fff,stroke:#8c96a5
    class A,B operational
    class C,D,E current
    class F,G,H planned
```

**Legend:** Blue — operational core; amber — current critical path; gray — subsequent development. The diagram summarizes dependencies, not a strict prohibition on parallel research or earlier multiplayer testing.

### Outstanding Technical Risks

| Finding | Evidence status | Priority |
| :--- | :--- | :--- |
| Interrupted auction settlement can repeat financial changes | Reproduced in isolated testing | Critical |
| Interrupted prototype mission settlement can repeat rewards | Reproduced in isolated testing; not live settlement | Critical |
| Mission selection requires stronger offer binding | Reproduced in isolated testing | High |
| Complete online combat result routing | Unverified | Critical |
| Engagement timeout recovery | Partially understood | High |
| Weapon-state index discrepancy | Statically confirmed; semantics incomplete | High |
| Spare-parts restoration entering tactical combat | Partially understood | High |
| Officer replacement effects on spare parts | Static pathway identified | Medium |
| Officer progression mechanics | Substantially reconstructed through static analysis | Medium |
| Configuration flag semantics | Partially understood | Medium |
| Mission script runtime compatibility | Requires validation | High |

The principal external research dependency is obtaining a complete online mission capture from a suitable reference server, covering both launch and return to the campaign.

## 7. Client Compatibility and Modern Systems

Alongside the server development, separate research has been conducted into running SFC3 reliably on modern Windows systems.

This investigation identified several compatibility problems involving the current GOG release, including startup failures associated with display initialization and graphics wrappers. A tested compatibility configuration has successfully reached the main menu, entered a campaign, and accessed tactical combat. A reversible patching process has also been developed that works from verified GOG installation files while preserving the original files.

Client compatibility work is intentionally being maintained separately from the replacement server itself. The server's primary responsibility is reproducing the original networking and gameplay infrastructure. Improvements to resolution support, scaling, rendering, and modern operating system compatibility should not become unnecessary dependencies of the server project.

The ultimate objective remains compatibility with the original game client wherever possible.

## 8. What Comes Next?

The next major development milestone is not simply adding more campaign features. It is completing the fundamental gameplay loop that made Dynaverse what it was.

**Connect → Enter the campaign → Accept a mission → Fight a battle → Return to the campaign → Continue progressing.**

The infrastructure on either side of that loop is becoming increasingly well understood. The strategic systems are operational, and substantial portions of the tactical launch and completion protocols have been reconstructed.

The remaining challenge is connecting those systems reliably while preserving the original game's rules concerning combat, damage, rewards, ship ownership, and persistent progression.

Once that milestone has been achieved, development can begin moving toward the broader strategic simulation and multiplayer experience.

## Closing Thoughts

This project has grown considerably beyond its initial objective of getting Starfleet Command III to connect to a replacement server. It now encompasses the reconstruction of a substantial portion of the original Dynaverse infrastructure, with the intention of creating a platform that can be maintained, expanded, and operated independently in the future.

There is still a great deal of work to be done, and I am not prepared to announce a release date or claim that the original Dynaverse experience has been fully restored.

However, the foundation is operational, the major remaining challenges have been identified, and research continues to reveal how the original game handled mechanics that were previously poorly documented.

Ultimately, the goal is to give the Starfleet Command III community the ability to host its own persistent campaigns again, without depending on infrastructure that disappeared years ago, and to ensure that this part of the game's history can continue to be enjoyed for years to come.

## Evidence and Scope

This report summarizes the project documentation available as of December 4, 2026, including:

- `project-status.md` — established working systems and outstanding validation.
- `implementation-roadmap.md` — authoritative 15-milestone technical roadmap.
- `RESEARCH_STATUS.md` — dated research findings and their limitations.
- `INVESTIGATION_BACKLOG.md` — unresolved investigation targets.
- `architecture-plan.md` — architectural direction.
- `combat-mission-investigation.md` and `conquest-results-analysis-20261103.md` — tactical protocol and completion research.
- December 2–4 repair, officer, weapon-state, capture, and transaction validation reports.

The nine phases in this report are a public-facing summary of the original technical roadmap, not a replacement for its detailed milestone ordering or exit criteria. In particular, the technical roadmap places facility regression and two-player auctions before the tactical mission milestones.

Implementation status reflects recorded tests and research findings. The full current server source tree was not included in the reviewed archive, so this report does not claim independent execution or verification of the complete server. No overall completion percentage or release date is assigned.

---

*This document is a development snapshot. Status and roadmap items will evolve as implementation, reference captures, and client validation progress.*
