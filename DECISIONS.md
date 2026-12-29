# Decision Log – LoA Pandaria Playerbots Gold Shop

Record decisions that affect the project's scope, architecture, or long-term direction.

For each decision use:
- **Status:** proposed, accepted, rejected, or superseded
- **Date:** YYYY-MM-DD
- **Context:** what question needs a decision?
- **Decision:** what are we choosing?
- **Reasoning:** what evidence supports it?
- **Consequences:** what becomes easier or harder?
- **Revisit when:** what new evidence could change this decision?

---

## D-001 – Original work with upstream attribution

- **Status:** accepted
- **Date:** 2026-12-29
- **Context:** We are now extending an existing open-source Playerbot codebase.
- **Decision:** Use LoA-Pandaria-Playerbots as the selected technical base, while preserving its license, copyright notices, and contributor attribution. Do not copy code from unrelated third-party Playerbot projects.
- **Reasoning:** The selected upstream already provides a substantial MoP Playerbot implementation; rebuilding it from scratch is no longer the project goal.
- **Consequences:** Maintain a clear record of upstream commits and our own changes. Review GPL-2.0 obligations before redistribution.
- **Revisit when:** The upstream base or licensing situation changes.

## D-002 – Target platform is MoP 5.4.8

- **Status:** accepted as the current target
- **Date:** 2026-12-29
- **Context:** The selected upstream repository identifies itself as Mists of Pandaria 5.4.8, build 18414.
- **Decision:** Target MoP 5.4.8 build 18414 rather than current TrinityCore Retail.
- **Reasoning:** This matches the selected upstream project's stated compatibility.
- **Consequences:** The previously cloned current TrinityCore Retail source is no longer the implementation base for this project. Use the selected upstream source and its matching build instructions.
- **Revisit when:** We deliberately select another upstream or expansion.

## D-003 – First feature is a gold-funded in-game shop

- **Status:** accepted
- **Date:** 2026-12-29
- **Context:** The first requested modification is to change the shop so players can purchase shop items with in-game gold.
- **Decision:** The first feature will be a player-facing in-game shop paid with ordinary character gold. Real-money payments and external checkout are out of scope.
- **Reasoning:** This is the user's explicit first development priority.
- **Consequences:** The first implementation milestone focuses on catalogue, interaction, server-side validation, safe gold deduction, item delivery, and transaction logging.
- **Revisit when:** The user changes the shop requirements.

## D-004 – Inspect the existing shop before changing it

- **Status:** accepted
- **Date:** 2026-12-29
- **Context:** The exact meaning and implementation of the current shop system have not yet been verified.
- **Decision:** First map the current shop code and purchase flow. Do not assume it is a website store, bot errand, vendor system, or cash shop based on naming alone.
- **Reasoning:** A source-backed understanding avoids replacing the wrong subsystem or breaking existing functionality.
- **Consequences:** The next task is read-only repository inspection; implementation follows only after a design review.
- **Revisit when:** The current shop implementation is documented.
