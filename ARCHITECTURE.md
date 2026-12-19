# Architecture – TrinityCore Playerbots

## Status

This document describes a provisional architecture for investigation. It is not a finalized implementation design. Technical choices must be checked against the exact TrinityCore revision we support.

## Design goals

- Keep TrinityCore core changes as small and isolated as practical.
- Keep bot behavior independent from low-level lifecycle and server integration details.
- Separate decision-making into understandable modules.
- Make components testable and observable through logs and diagnostics.
- Avoid assumptions about thread safety, sessions, or module loading until verified.

## Proposed logical components

### 1. Core integration layer

A narrow boundary between this project and TrinityCore. Its responsibilities may include lifecycle callbacks, safe access to world objects, scheduling bot updates on the correct server thread, and exposing only the APIs the bot system needs.

This layer may need a small Core-side bridge. Whether a fully external module is viable remains unproven.

### 2. Bot manager

Owns the collection of active bots and coordinates their creation, registration, updates, and shutdown. It should prevent duplicate registration and ensure cleanup occurs exactly once.

### 3. Bot controller

Represents the decision-making coordinator for one bot. It reads the bot's current state and delegates behavior to the relevant modules.

### 4. Behavior modules

- **Movement:** navigation, movement requests, following, and recovery.
- **Combat:** target selection, abilities, positioning, and role behavior.
- **Group/social:** group coordination, leader following, and player interaction.
- **Quest/world:** quest progression, NPC interaction, and world objects.
- **Economy:** gathering, professions, crafting, trading, auction house use, and equipment decisions.

The economy module is a later milestone and should not complicate the initial lifecycle prototype.

### 5. Configuration and diagnostics

Provides validated configuration, useful logging, status information, and troubleshooting support.

## Important boundaries

- Bot logic should not directly own or manipulate TrinityCore internals unless an explicit integration interface permits it.
- World-object access and mutation must follow TrinityCore's threading and lifetime rules.
- A bot's lifecycle must account for session ownership, map/world registration, database state, and shutdown.
- Modules should communicate through narrow interfaces rather than depending on each other's implementation details.

## Lifecycle to investigate

The exact sequence is not decided yet. We must map and validate:

1. Request bot creation.
2. Allocate and initialize the bot and any required session/context.
3. Load or create character data.
4. Register the bot with the world and relevant managers.
5. Schedule regular decision/update work safely.
6. Handle disconnect, removal, errors, and server shutdown.
7. Release all resources and registrations.

Do not implement this lifecycle from assumptions. First document the normal player lifecycle in TrinityCore and identify which steps can safely be reused.

## Update model

A regular update mechanism is required for autonomous behavior. PlayerScript hooks alone have not yet been shown to provide a general per-tick update loop for arbitrary bots.

Investigate server-thread scheduling, update ordering, map ownership, and safe access to player state before selecting an approach.

## Decisions intentionally deferred

- External dynamic module versus a small Core-side bridge.
- Bot session strategy.
- Bot persistence and character identity model.
- Update scheduling mechanism and frequency.
- Public command/API surface.
- Exact module interfaces and class layout.

These decisions belong in DECISIONS.md only after evidence has been gathered.
