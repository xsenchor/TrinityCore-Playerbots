# Architecture – Existing Player Shop Gold Conversion

## Status

This is a provisional design for extending the existing LoA Pandaria Playerbots codebase. It is not a claim about the current implementation. Inspect the upstream source before choosing classes, hooks, database tables, or UI.

## Base platform

- Upstream: https://github.com/1LineAtaTime/LoA-Pandaria-Playerbots
- Branch: `playerbot`
- Target: Mists of Pandaria 5.4.8, client build 18414 (upstream README).
- Our changes must be made in our own fork/clone, not the read-only upstream repository.

## Primary design goal

Convert the existing player-facing shop button on the bottom action bar (beside pet management), which reportedly redirects to Blizzard's shop, into a server-controlled shop with owner-configured articles and gold prices. Do not assume a server-side shop UI exists; inspect client and server responsibilities first.

## Shop flow to investigate and implement

1. **Entry point:** player clicks the existing action-bar shop button beside pet management; trace its client handler and server interaction.
2. **Catalogue:** determine whether the server can provide configured articles/prices to an in-game UI, or whether the current button only launches an external URL.
3. **Selection:** if supported, the player selects an article/quantity in the shop UI; exact UI mechanism remains undecided pending inspection.
4. **Validation:** server validates the item template, price, quantity, eligibility, limits, and inventory capacity.
5. **Payment and delivery:** use the core's supported money and inventory APIs to complete the transaction safely.
6. **Feedback and audit:** report success/failure to the player and record the transaction for diagnostics.

## Suggested logical responsibilities

These are conceptual boundaries. Reuse existing project patterns where suitable rather than introducing unnecessary new layers.

- **Shop entry point:** exposes the shop to players using the existing interaction system.
- **Catalogue provider:** supplies valid item entries, prices, and optional limits.
- **Purchase service:** validates and coordinates a purchase.
- **Payment/inventory adapter:** uses supported core APIs for gold deduction and item delivery.
- **Configuration/data layer:** allows administrators to maintain the catalogue.
- **Logging/diagnostics:** records completed purchases and actionable failure reasons.

## Transaction safety requirements

- The server is authoritative for all prices and item definitions. Never trust a client-supplied price.
- Use the core's canonical money representation and APIs; confirm units and maximum values in this exact codebase.
- Validate item existence and allowed status before charging.
- Validate quantity bounds and check multiplication/overflow when computing total cost.
- Check sufficient funds and inventory capacity.
- Prevent duplicate purchase processing and double charging.
- If item delivery fails, ensure the player is not charged. Investigate whether the core offers a transaction-safe sequence or whether explicit rollback is required.
- Ensure all checks and mutations happen on the correct server thread and under the project's established concurrency rules.
- Log buyer identity, item, quantity, price, result, and failure reason without exposing sensitive account data.

## Data/configuration questions

Determine from source inspection whether the shop should use:
- existing configuration files,
- a dedicated database table,
- existing vendor/item data,
- or an existing shop catalogue mechanism.

Do not create a new schema until the existing system is understood. Document database migration and rollback requirements if schema changes are necessary.

## Compatibility and regression boundaries

- Preserve existing Playerbot features and avoid unrelated refactors.
- Do not alter bot AI behavior to implement a player shop unless source inspection shows a real dependency.
- Keep shop code modular and follow local naming, logging, configuration, and SQL conventions.
- Test on a separate local MoP 5.4.8 server.

## Decisions deferred

- Whether the existing button can open a server-driven UI or requires client-side modification.
- Catalogue storage format.
- Price and quantity limits.
- Whether purchase history is stored in the database or only logs.
- Exact transaction/rollback implementation.
- Whether existing shop code can be adapted or should be replaced.
