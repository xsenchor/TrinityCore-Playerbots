# Codex Instructions – LoA Pandaria Playerbots Gold Shop

## Project context

This project extends the existing open-source codebase:

https://github.com/1LineAtaTime/LoA-Pandaria-Playerbots

The upstream README identifies it as **Mists of Pandaria 5.4.8, client build 18414**, on the `playerbot` branch.

Our planning repository is:
https://github.com/xsenchor/TrinityCore-Playerbots

The upstream repository belongs to another GitHub user. We currently have read-only access. Never attempt to push changes to the upstream repository. Work only in our own fork or local working clone.

The project's first feature is a player-facing in-game shop where configured items are purchased with ordinary in-game character gold. Real-money payments and external checkout are out of scope.

## Non-negotiable rules

1. Preserve upstream copyright notices, contributor attribution, and license requirements. The upstream README states GPL-2.0; inspect the actual license files before redistribution.
2. Do not copy code from unrelated third-party Playerbot projects.
3. Inspect the current shop implementation before proposing or changing it.
4. Do not assume what “shop system” means. Determine whether it is player-facing, bot-facing, vendor-related, website-related, or another subsystem from the source.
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

1. Locate shop-related code, commands, NPC/gossip interactions, configuration, SQL tables, and documentation.
2. Determine who uses the shop: real players, bots, or both.
3. Trace the existing purchase flow and identify the current payment/currency mechanism.
4. Identify item catalogue and price sources.
5. Find the supported APIs for checking/deducting player gold and adding items.
6. Identify relevant inventory-full, invalid-item, insufficient-funds, quantity, and duplicate-request handling.
7. Report whether the current system can be adapted to ordinary gold purchases or needs a new player-facing flow.

Do not change any files during this investigation.

## Expected report format

1. **Repository state** – path, branch, commit
2. **What I checked** – folders, files, symbols, SQL/config
3. **Current shop behavior** – who uses it and how it works
4. **Payment and delivery path** – exact functions and validation
5. **Risks and gaps** – what is missing or unsafe
6. **Recommended smallest next step**

Do not implement anything during the first investigation.
