# Project Plan – Existing Player Shop Gold Conversion

## 1. Vision and scope

Develop and maintain our own extension/fork based on **1LineAtaTime/LoA-Pandaria-Playerbots**, targeting **Mists of Pandaria 5.4.8 (client build 18414)**.

We are no longer planning to create a new Playerbot framework for current TrinityCore Retail. The selected upstream already contains a substantial Playerbot implementation. Our goal is to understand that codebase, preserve its existing capabilities, and add our own improvements.

The first feature is to convert the **existing player-facing action-bar shop** (the button beside pet management, reportedly redirecting to Blizzard's shop) into a server-controlled catalogue whose articles and prices are configurable by the server owner and whose purchases use ordinary character gold. This is not an NPC/vendor or Playerbot errand feature.

## 2. Source repository and ownership

- Upstream base: https://github.com/1LineAtaTime/LoA-Pandaria-Playerbots
- Upstream default branch: `playerbot`
- Target client: Mists of Pandaria 5.4.8, build 18414 (as stated in upstream README).
- Our planning repository: https://github.com/xsenchor/TrinityCore-Playerbots
- Upstream is owned by another user; our current access is read-only. Do not attempt to push to upstream. Development changes belong in our own fork/clone.

Before code work, record the exact upstream commit used as the base and inspect its license, notices, submodules, and build instructions.

## 3. First feature – in-game gold shop

### Intended player experience

1. Player opens the shop in-game through the access method supported by the existing codebase (NPC gossip, command, or another existing interface; decide after inspection).
2. The shop should present a server-owner-configured list of articles and their prices in normal in-game gold, if the existing client/server architecture supports it.
3. Player selects an item and quantity, subject to configured limits.
4. Server validates the item, price, player eligibility, inventory capacity, and sufficient funds.
5. The purchase is completed safely: gold is deducted and the item is delivered.
6. The player receives clear success or failure feedback.

### Functional requirements

- Prices are denominated in normal in-game gold, represented using the core's correct money units and APIs.
- The server, not the client, is authoritative for item IDs, prices, quantities, and eligibility.
- Reject invalid, unavailable, disallowed, or over-limit purchases.
- Check funds and inventory capacity before charging.
- Prevent negative prices, integer overflow, duplicate delivery, and double charging.
- A failed purchase must not consume gold or leave a partial purchase behind.
- Use the existing project's item creation, inventory, and money APIs where appropriate.
- Log purchases and failures sufficiently for administrators to investigate abuse and bugs.
- Make the catalogue and prices configurable or data-driven where the existing architecture permits.
- Do not introduce real-money payment, external payment providers, premium currency, or cash-shop dependencies in this milestone.

### Questions to answer before implementation

- Which client UI element and server/client handler implement the existing action-bar shop button and Blizzard redirect?
- Where is the current shop code located?
- How are catalogue entries, prices, currencies, and purchase limits represented?
- Can the existing button display a server-provided catalogue, or does it only launch an external Blizzard URL?
- Which client-side files or patches, if any, are required to replace the redirect with an in-game shop window?
- Which core APIs safely remove money and add items?
- What transaction or rollback strategy is appropriate if item delivery fails after payment validation?

Do not assume the current system's purpose from its name. Inspect it first.

## 4. Existing Playerbot capabilities to preserve

The upstream README describes an existing MoP Playerbot system with world roaming, questing, gathering, travel, groups, dungeon finder, battlegrounds, arenas, class rotations, chat, town errands, diagnostics, and performance work.

These are upstream-described capabilities, not independently verified by this project yet. Avoid unnecessary changes to them while implementing the shop.

## 5. Development roadmap

### Phase 0 – Base and shop-system assessment
- [x] Select LoA-Pandaria-Playerbots as the new technical base.
- [x] Identify the target client as MoP 5.4.8 build 18414 from the upstream README.
- [ ] Fork the upstream repository into our GitHub account or otherwise establish an owned writable working repository.
- [ ] Clone the selected upstream branch locally and record the exact commit hash.
- [ ] Review upstream license, copyright notices, and contribution requirements.
- [ ] Locate all code, database tables, configuration, commands, and UI/NPC interactions related to the current shop.
- [ ] Document the current shop flow from player interaction through purchase completion.
- [ ] Identify the existing currency/payment model and determine exactly what needs to change.

**Exit criterion:** a source-backed description of the current shop and a safe, minimal implementation design for gold purchases.

### Phase 1 – Gold shop prototype
- [ ] Implement or adapt a small shop catalogue using server-controlled item IDs and gold prices.
- [ ] Expose the shop through the chosen in-game interaction.
- [ ] Validate funds, inventory space, item validity, and purchase limits.
- [ ] Deduct gold and deliver items safely without double charging or partial purchases.
- [ ] Add purchase logging and clear player feedback.
- [ ] Test successful purchases and all important failure cases on a local test server.

**Exit criterion:** players can buy configured items with ordinary in-game gold, and failed/invalid purchases cannot exploit or lose currency.

### Phase 2 – Shop administration and quality
- [ ] Add documented configuration or database-driven catalogue management.
- [ ] Add administrator controls for enabling/disabling entries and adjusting prices.
- [ ] Add configurable quantity and per-player limits if needed.
- [ ] Add tests and diagnostics for edge cases.
- [ ] Document installation, configuration, and shop maintenance.

### Phase 3 – Further improvements
- [ ] Review user feedback and identify the next high-value changes.
- [ ] Improve existing Playerbot or world features only after documenting the current behavior and risks.
- [ ] Keep changes modular and avoid regressions in existing bot functionality.

## 6. Working principles

- Inspect the selected upstream source before proposing implementation details.
- Work in our own fork/clone, never directly against the upstream owner's repository.
- Preserve original copyright and license notices.
- Do not copy code from unrelated Playerbot projects.
- Keep tasks small and test each change locally.
- Never test against the production/online server.
- Separate verified facts, assumptions, and open questions in every technical report.
- Ask before destructive operations, broad refactors, commits, pushes, or production changes.

## 7. Current status

**Status: project direction changed; shop investigation not yet started.**

The upstream README has been reviewed. It identifies the codebase as MoP 5.4.8 build 18414 and describes a substantial Playerbot implementation. The exact upstream commit and the current shop implementation still need to be inspected. No shop code has been changed yet.