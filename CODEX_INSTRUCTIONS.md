# Codex Instructions – TrinityCore Playerbots

## Project context

This repository contains an independent, original Playerbot system for TrinityCore Retail. The separate TrinityCore source checkout is located at:

`~/Projekte/TrinityCore`

The Playerbots project checkout is located at:

`~/Projekte/TrinityCore-Playerbots`

The project is at an early planning and feasibility stage. Do not assume that a working bot implementation exists.

## Non-negotiable project rules

1. Do not copy or reuse code from third-party Playerbot projects. They may be inspected for high-level ideas, design comparisons, and lessons only.
2. Prefer minimal, isolated TrinityCore core modifications.
3. Do not make broad changes to the TrinityCore checkout.
4. Do not modify files, run destructive commands, commit, push, or change server configuration unless the user explicitly asks for that specific action.
5. Do not run experiments against the user's production/online server. Use a separate local development environment.
6. Do not claim a technical approach is supported until the relevant source code and behavior have been verified.
7. Explain findings in beginner-friendly language and separate facts, assumptions, and open questions.

## Working method

- Start with read-only inspection.
- Before implementation, report the files and code paths relevant to the task.
- Keep tasks small and focused.
- Prefer evidence with file paths, symbol names, and line references.
- When reporting a finding, state what was checked and what remains unchecked.
- Do not silently resolve contradictory evidence; report the conflict.
- After an approved change, summarize exactly what changed and how it was verified.
- Avoid unnecessary dependencies and keep interfaces narrow.

## Technical areas to investigate first

- Exact TrinityCore commit and client/build compatibility.
- Player construction, database loading, session ownership, login, and logout lifecycle.
- Player/map/world registration and removal.
- Player update flow and safe periodic update scheduling.
- Threading and world-object lifetime rules.
- Static and dynamic script module build/loading behavior and ABI constraints.
- Whether an external module can manage arbitrary autonomous players or a narrow Core-side bridge is necessary.

## Current architectural caution

Preliminary inspection suggests:
- PlayerScript hooks do not establish a general per-tick update loop for arbitrary autonomous player bots.
- PlayerAI / SimpleCharmedPlayerAI is associated with charmed or controlled players, not a complete autonomous Playerbot framework.
- Normal Player construction and loading use WorldSession in multiple places.
- The existence of APIs for movement, groups, quests, or auction houses does not prove a complete bot workflow is safe or supported.

Treat these as preliminary findings. Verify them against the current local TrinityCore source before relying on them.

## Expected response format for investigation tasks

1. **What I checked**
2. **Findings** – include file paths and relevant symbols
3. **What this means**
4. **Open questions / risks**
5. **Recommended next small step**

Do not implement anything when the task asks only for analysis or inspection.
