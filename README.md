# LoA Pandaria Playerbots – Gold Shop Extension

An independent extension project based on **[1LineAtaTime/LoA-Pandaria-Playerbots](https://github.com/1LineAtaTime/LoA-Pandaria-Playerbots)**.

## New project direction

We are moving away from building a new Playerbot framework for current TrinityCore Retail. The new technical base is the LoA Pandaria Playerbots project, which targets **Mists of Pandaria 5.4.8 (client build 18414)**.

The immediate goal is to understand and improve the existing project, starting with its shop system.

## First feature: an in-game shop paid with gold

The first planned change is to make shop items purchasable directly in-game using the character's normal in-game gold.

The intended player experience:

- Players open an in-game shop through an appropriate NPC, gossip menu, command, or existing project interface (to be determined after source inspection).
- The shop displays a curated catalogue of available items and their gold prices.
- A player can purchase an item using their character's carried gold.
- The system checks eligibility, stock/limits if configured, and sufficient funds before completing a purchase.
- Gold is deducted safely and the purchased item is delivered reliably.
- Failed purchases must not charge the player or create duplicate items.

**No real-money payment, external checkout, or cash-shop currency is part of this first feature.** The payment currency is ordinary in-game gold.

## Development principles

- Build on the selected LoA Pandaria Playerbots codebase rather than recreating its existing bot functionality.
- Preserve upstream attribution, license obligations, and relevant contributor notices.
- Do not copy code from unrelated third-party Playerbot projects.
- Keep changes focused, modular, and maintainable.
- Inspect the existing shop implementation before designing its replacement or extension.
- Test on a separate local development server, never on a production server.
- Document configuration, item catalogue management, and administrator controls.

## Repository roles

- **Upstream reference/base:** [1LineAtaTime/LoA-Pandaria-Playerbots](https://github.com/1LineAtaTime/LoA-Pandaria-Playerbots), default branch `playerbot`.
- **Our project planning and extension repository:** this repository, `xsenchor/TrinityCore-Playerbots`.

The upstream repository is owned by another GitHub user. We currently have read-only access to it; changes must be developed in our own fork or working clone, not pushed to the upstream repository.

## Development status

**Planning and codebase assessment.** The upstream README identifies the target as MoP 5.4.8 build 18414 and describes a mature Playerbot implementation. The existing shop-related code and its exact behavior still need to be inspected before implementation begins.

## First milestone

Document how the current shop works, where its catalogue and prices are stored, how players access it, and how purchases are processed. Then design the smallest safe change that makes purchases use normal in-game gold.

## License and attribution

The upstream README states GPL-2.0. Before distributing modified code, retain required copyright and attribution notices and verify the applicable license files and obligations.