# Architecture – LoA Pandaria Playerbots Gold Shop

## Status

This is a provisional design for extending the existing LoA Pandaria Playerbots codebase. It is not a claim about the current implementation. Inspect the upstream source before choosing classes, hooks, database tables, or UI.

## Base platform

- Upstream: https://github.com/1LineAtaTime/LoA-Pandaria-Playerbots
- Branch: `playerbot`
- Target: Mists of Pandaria 5.4.8, client build 18414 (upstream README).
- Our changes must be made in our own fork/clone, not the read-only upstream repository.

## Primary design goal

Add a player-facing in-game shop in which configured items can be purchased with ordinary in-game gold. There is no real-money checkout or external payment system in scope.

## Shop flow to investigate and implement

1. **Entry point:** player opens the shop using the existing project's appropriate NPC, gossip, command, or other interaction.
2. **Catalogue:** server loads the available item entries and their gold prices from the selected configuration/data source.
3. **Selection:** player requests an item and quantity.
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

- Exact shop entry point and UI.
- Catalogue storage format.
- Price and quantity limits.
- Whether purchase history is stored in the database or only logs.
- Exact transaction/rollback implementation.
- Whether existing shop code can be adapted or should be replaced.
