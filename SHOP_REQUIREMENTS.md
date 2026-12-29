# Gold Shop – Initial Requirements

## Purpose

Add a player-facing in-game shop to the LoA Pandaria Playerbots codebase. Players purchase configured items with ordinary in-game character gold.

## In scope

- In-game access through an appropriate existing NPC, gossip menu, command, or interface.
- Server-maintained catalogue of item IDs, prices, and optional purchase limits.
- Gold balance validation and payment using the core's supported APIs.
- Inventory-capacity and item-validity checks.
- Reliable item delivery and clear success/failure messages.
- Purchase/failure logging and administrator-maintainable catalogue data.

## Out of scope for the first version

- Real-money payments or external checkout.
- Premium/shop-specific currency.
- Website store integration.
- Player-to-player trading or auction house replacement.
- Complex discounts, bundles, loyalty points, or subscriptions.

## Required safety properties

1. Never trust client-provided prices or item IDs without server-side catalogue validation.
2. Reject invalid quantities, negative prices, and total-cost overflow.
3. Check funds and inventory capacity before charging.
4. Do not charge on a failed purchase.
5. Prevent duplicate processing and double delivery.
6. Keep all world/player state changes on the correct server thread.
7. Log completed purchases and useful failure details.

## Open design questions

- What is the existing shop system and who uses it?
- Which existing in-game interaction should open the shop?
- Where should the catalogue live: existing configuration, existing database data, or a new table?
- Does the core provide a transaction-safe way to combine gold deduction and item delivery?
- Should purchases be limited by quantity, character, account, or time period?

These questions must be answered by source inspection before implementation.
