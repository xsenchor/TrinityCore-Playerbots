# Codex Instructions – Existing Player Shop

## Project context

This project extends the existing open-source codebase:

https://github.com/1LineAtaTime/LoA-Pandaria-Playerbots

The upstream README identifies it as **Mists of Pandaria 5.4.8, client build 18414**, on the `playerbot` branch.

Our planning repository is:
https://github.com/xsenchor/TrinityCore-Playerbots

The upstream repository belongs to another GitHub user. We currently have read-only access. Never attempt to push changes to the upstream repository. Work only in our own fork or local working clone.

The requested feature is specifically the existing player-facing shop opened by the shop button on the bottom action bar beside pet management. The user reports that it currently redirects to the Blizzard shop. The goal is to inspect this exact client/server flow, then determine how the server owner can configure offered articles and prices and have players pay ordinary in-game gold. Do not confuse this with NPC vendors, bot errands, or Playerbot shop behavior.

## Non-negotiable rules

1. Preserve upstream copyright notices, contributor attribution, and license requirements. The upstream README states GPL-2.0; inspect the actual license files before redistribution.
2. Do not copy code from unrelated third-party Playerbot projects.
3. Inspect the current shop implementation before proposing or changing it.
4. The user has identified the target as the player-facing action-bar shop button beside pet management. Trace that exact button and redirect; do not investigate NPC vendors or bot errands as substitutes.
5. Do not modify the upstream owner's repository.
6. Do not modify files, run destructive commands, commit, push, change databases, or alter server configuration unless the user explicitly authorizes that specific action.
7. Do not run experiments against the user's production/online server. Use a separate local development/test server.
8. Keep changes small, focused, maintainable, and consistent with existing project conventions.
9. Do not claim compatibility or correctness until verified against the exact upstream commit and MoP 5.4.8 environment.
10. Explain findings in beginner-friendly language and separate verified facts, assumptions, and open questions.

## Gold shop requirements

- Ordinary in-game character gold is the only payment currency for the first milestone.
- No real-money payment, external payment provider, premium currency, or web checkout.
- The server is authoritative for item IDs, prices, quantities, eligibility, and limits.
- Never trust a price or item definition supplied by the client.
- Validate item existence, allowed status, quantity bounds, total-cost overflow, sufficient funds, and inventory capacity.
- Avoid double charging, duplicate delivery, and partial purchases.
- A failed purchase must not consume gold or leave a partial purchase behind.
- Use the exact core's supported money and inventory APIs; verify money units and semantics in source.
- Follow the correct server-thread and concurrency rules.
- Add useful purchase/failure logging and clear player feedback.
- Follow existing configuration, SQL migration, logging, and code-style conventions.

## Working method

- Start with read-only inspection.
- Confirm the exact repository path, branch, and commit before investigating or editing.
- Report relevant file paths, symbols, and line references.
- Trace the full shop flow from player interaction to validation, payment, item delivery, and feedback.
- Identify existing configuration and database structures before proposing new ones.
- Do not add a new database table or UI path until existing mechanisms are understood.
- Keep each task small; explain the proposed change before implementation.
- After an explicitly approved change, summarize exactly what changed and how it was tested.
- Do not implement when the user requested analysis only.

## First technical task

Perform a read-only investigation of the current shop system in the local LoA-Pandaria-Playerbots source:

1. Trace the action-bar shop button beside pet management from client UI definitions/handlers through any server packet, opcode, session handler, or external URL redirect.
2. Confirm the current behavior and identify precisely where the Blizzard shop URL or redirect is defined.
3. Locate any existing server-side shop catalogue, article definitions, price data, configuration, database tables, and purchase handlers; distinguish these from NPC vendor and bot errands.
4. Determine whether the current shop supports server-defined items/prices or whether it is only a client-side redirect.
5. Find the supported APIs for checking/deducting player gold and adding items.
6. Identify relevant inventory-full, invalid-item, insufficient-funds, quantity, and duplicate-request handling.
7. Assess whether a server-configured catalogue and gold purchase flow can use the existing button, and whether client-side UI work is unavoidable.

Do not change any files during this investigation.

## Expected report format

1. **Repository state** – path, branch, commit
2. **What I checked** – folders, files, symbols, SQL/config
3. **Current shop behavior** – who uses it and how it works
4. **Payment and delivery path** – exact functions and validation
5. **Risks and gaps** – what is missing or unsafe
6. **Recommended smallest next step**

Do not implement anything during the first investigation.
