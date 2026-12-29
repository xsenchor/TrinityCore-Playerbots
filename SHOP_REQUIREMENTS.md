# Existing Player Shop – Initial Requirements

## Purpose

Modify the existing player-facing shop opened from the shop button on the in-game bottom action bar (beside the pet-management button). The current button reportedly redirects players to the Blizzard shop. First inspect and verify this exact flow in the source and client integration. The goal is to let the server owner configure offered articles and prices, with purchases paid using ordinary in-game character gold.

## In scope

- Preserve the existing action-bar shop button and its player-facing purpose if the current architecture allows it; verify whether its behavior is implemented in the client, server, or both.
- A server-owner-maintained catalogue of offered articles and their gold prices; determine whether a configuration file is sufficient after inspecting existing mechanisms.
- Gold balance validation and payment using the core's supported APIs.
- Inventory-capacity and item-validity checks.
- Reliable item delivery and clear success/failure messages.
- Purchase/failure logging and administrator-maintainable catalogue data.

## Out of scope for the first version

- Real-money payments or external checkout.
- Premium/shop-specific currency.
- Replacing the action-bar button with an NPC, gossip menu, or unrelated access path unless inspection proves that necessary.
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

- What exact client/server code handles the action-bar shop button and its Blizzard-shop redirect?
- Can the existing button open a server-controlled shop, or is a client-side change required?
- Where should the catalogue live: existing configuration, existing database data, or a new table?
- Does the core provide a transaction-safe way to combine gold deduction and item delivery?
- Should purchases be limited by quantity, character, account, or time period?

These questions must be answered by source inspection before implementation.
