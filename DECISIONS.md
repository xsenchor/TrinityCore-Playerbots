# Decision Log – TrinityCore Playerbots

This file records decisions that affect the project's architecture or long-term direction.

Use the following format for each decision:

- **Status:** proposed, accepted, rejected, or superseded
- **Date:** YYYY-MM-DD
- **Context:** what question needs a decision?
- **Decision:** what are we choosing?
- **Reasoning:** what evidence supports it?
- **Consequences:** what becomes easier or harder?
- **Revisit when:** what new evidence could change this decision?

---

## D-001 – Independent implementation

- **Status:** accepted
- **Date:** 2026-12-19
- **Context:** The project may examine existing Playerbot projects for ideas and lessons.
- **Decision:** All implementation code for this project will be original. Third-party Playerbot source code will not be copied or reused.
- **Reasoning:** This is a core project requirement and supports independent maintenance and licensing clarity.
- **Consequences:** Research notes may describe concepts and gaps, but implementation must be designed and written independently.
- **Revisit when:** Not applicable; this is a project principle.

## D-002 – Minimize TrinityCore modifications

- **Status:** accepted as a design goal
- **Date:** 2026-12-19
- **Context:** The system should remain maintainable across TrinityCore updates.
- **Decision:** Prefer an external module or narrow Core-side integration over broad changes throughout TrinityCore.
- **Reasoning:** Smaller integration surfaces should be easier to review, maintain, and port.
- **Consequences:** We must verify whether the existing module and lifecycle APIs are sufficient. This decision does not claim that a fully external implementation is currently possible.
- **Revisit when:** Source investigation demonstrates what integration points are actually required.

## D-003 – Validate bot lifecycle before implementing behavior

- **Status:** accepted
- **Date:** 2026-12-19
- **Context:** Autonomous bots need safe creation, world registration, regular updates, and cleanup.
- **Decision:** The first technical milestone will prove a minimal bot lifecycle before movement, combat, quests, or economy are implemented.
- **Reasoning:** Every higher-level feature depends on a stable lifecycle and update mechanism.
- **Consequences:** Early progress focuses on source investigation and a small prototype rather than visible gameplay features.
- **Revisit when:** The lifecycle prototype is demonstrated reliably.
