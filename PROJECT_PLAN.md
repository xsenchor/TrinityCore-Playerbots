# Project Plan – TrinityCore Playerbots

## 1. Vision

Develop an independent, open-source Playerbot system for the current TrinityCore Retail codebase. The bots should eventually behave like useful, autonomous players: navigate the world, cooperate with other players, participate in group content, and interact with the in-game economy.

This project uses an original implementation. Existing projects may be studied for ideas and lessons, but their code will not be copied or reused.

## 2. Project principles

- Keep modifications to the TrinityCore core as small as practical.
- Prefer clearly separated modules with well-defined responsibilities.
- Make the system maintainable, testable, and documented.
- Make installation and configuration straightforward.
- Validate technical assumptions against the checked-out TrinityCore source before committing to an architecture.
- Develop and test locally; do not experiment on a production game server.

## 3. Long-term capabilities

The following are goals, not claims that these features already exist.

### Bot lifecycle and control
- Create, initialize, manage, and safely shut down bot characters.
- Provide a central bot manager and a clear way to issue bot commands.
- Handle player sessions, world updates, threading, and cleanup safely.

### World movement and cooperation
- Navigate the world and handle movement obstacles.
- Follow a player or group leader.
- Join and cooperate in groups.
- React to changing world and group situations.

### Gameplay
- Participate in combat using class-appropriate behavior.
- Support dungeons and other group activities.
- Accept, progress, and complete quests.
- Interact with relevant world objects and NPCs.

### Economy (later development phase)
- Gather resources and use professions.
- Craft and trade items.
- Interact with the auction house.
- Buy useful materials and equipment and make sensible economic decisions.

## 4. Initial technical findings

The TrinityCore source has been inspected at a preliminary level. The following points need to guide further investigation:

- TrinityCore provides script hooks, including PlayerScript, and supports static and dynamic script modules.
- PlayerScript does not appear to provide a general per-tick update loop for arbitrary autonomous player bots.
- The existing PlayerAI / SimpleCharmedPlayerAI path is associated with charmed or controlled players; it is not, by itself, a general autonomous Playerbot system.
- Normal Player construction and database loading rely on a valid WorldSession in several places. A sessionless bot cannot be assumed to work by simply constructing a Player directly.
- The existence of APIs for movement, groups, quests, and auction houses does not yet prove that a complete bot workflow can use them safely.
- Whether an independently built external module can integrate cleanly, and whether core changes are unavoidable, remain open questions.

These are preliminary source-inspection findings. They must be verified against the exact TrinityCore revision used for development.

## 5. Development roadmap

### Phase 0 – Foundation and feasibility
- [x] Create the independent Playerbots GitHub repository.
- [x] Write the initial project README.
- [x] Clone the TrinityCore source separately for local inspection.
- [ ] Record the exact TrinityCore commit and determine the target client/build compatibility.
- [ ] Map the player login, session, initialization, update, and logout lifecycle.
- [ ] Determine a safe lifecycle and regular update mechanism for autonomous bots.
- [ ] Verify the dynamic script module build, loading, and ABI requirements.
- [ ] Decide whether the project can remain external or needs a small, isolated Core integration.

**Exit criterion:** a documented, source-backed technical approach for creating, updating, and removing bots safely.

### Phase 1 – Minimal technical prototype
- [ ] Establish a reproducible local TrinityCore development/test environment.
- [ ] Implement the smallest possible bot lifecycle prototype.
- [ ] Demonstrate safe initialization, world presence, periodic updates, and cleanup.
- [ ] Add basic logging and diagnostics.
- [ ] Document any required TrinityCore changes.

**Exit criterion:** one test bot can be brought into and removed from the world reliably without destabilizing the server.

### Phase 2 – Basic autonomous behavior
- [ ] Add a bot controller and command interface.
- [ ] Implement basic follow behavior.
- [ ] Implement basic movement and navigation.
- [ ] Add simple state handling and recovery from common failures.

### Phase 3 – Group and combat behavior
- [ ] Add group participation and leader/follow coordination.
- [ ] Implement basic combat behavior.
- [ ] Expand behavior for different classes and roles.
- [ ] Test cooperation in controlled group scenarios.

### Phase 4 – Quests and world interaction
- [ ] Add quest selection and progression.
- [ ] Interact with NPCs and relevant world objects.
- [ ] Improve navigation and handling of world events.

### Phase 5 – Economy
- [ ] Add gathering and profession workflows.
- [ ] Add crafting and inventory decisions.
- [ ] Add trading and auction house interaction.
- [ ] Add purchasing and equipment upgrade logic.

### Phase 6 – Packaging and community readiness
- [ ] Provide simple installation and configuration.
- [ ] Add automated tests where practical.
- [ ] Write setup, administration, and troubleshooting documentation.
- [ ] Define and add an open-source license.

## 6. Architecture direction (provisional)

The intended design is modular. Candidate responsibilities include:

- **Core integration:** the smallest necessary bridge to TrinityCore lifecycle and world systems.
- **Bot manager:** owns bot registration, lifecycle, and coordination.
- **Bot controller:** makes decisions for an individual bot.
- **Movement module:** navigation, movement, and follow behavior.
- **Combat module:** combat decisions and role behavior.
- **Group/social module:** group coordination and player interaction.
- **Quest/world module:** quests, NPCs, and world objects.
- **Economy module:** professions, gathering, crafting, trading, and auction house behavior.
- **Configuration and diagnostics:** settings, logging, and operational tools.

This is a direction for investigation, not a finalized class layout or commitment to a particular plugin mechanism.

## 7. Open technical questions

1. What exact TrinityCore revision and client build will be supported first?
2. What is the safest supported way to create and own bot Player objects?
3. How can bots receive regular updates on the correct server thread?
4. Which operations require a real WorldSession, and can a controlled bot session provide them safely?
5. Can the system be built and loaded as an external dynamic module, or is a small Core-side bridge required?
6. What is the smallest reliable prototype that proves the lifecycle design?

## 8. Working method

- Inspect first; make changes only after the relevant design is understood.
- Keep tasks small and verify each step before moving on.
- Use Codex in VS Code for local source inspection and implementation assistance.
- Use this repository for shared plans, architecture notes, decisions, and progress.
- Record important architectural decisions in DECISIONS.md before they become difficult to reverse.
- Do not copy third-party Playerbot source code.

## 9. Current status

**Status: early planning and feasibility investigation.**

The Playerbots repository currently contains the initial README and this project plan. The separate TrinityCore checkout is being inspected. No Playerbot implementation has been written yet.
