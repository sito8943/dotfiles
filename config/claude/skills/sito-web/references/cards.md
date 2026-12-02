# Cards, tiles and lists (UI rules)

Learned from a video on card design (2026-12-02), applied first in the deck web (0.73.0–0.74.0). Use them whenever you add or change a card, tile, panel, list or grid of them. The repo's own CLAUDE.md still wins.

1. **No box around a flat list.** A card groups something with hierarchy or actions. A plain list of items (no actions, no levels) goes without a border or background.
2. **The strongest card for the most interactive thing.** Fill, border and shadow mark what people click or change. Static info gets the quieter style (or none).
3. **Padding ≥ radius, and nested radii are concentric.** Inner radius = outer radius − gap, never bigger than the outer one; with a big gap, floor it at 12px (`max(.75rem, …)`). Put it in a shared utility in the tokens file, not one-off values.
4. **A line under the main button says what happens next.** Short microcopy under a CTA ("No card needed", "Cancel anytime"). In pricing, mark one recommended plan (filled button, coloured border, lighter tone) and align prices and buttons across plans (`subgrid`).
5. **Tiles show only what decides the click.** Remove data people don't choose by. Icons and badges over a thumbnail stay legible in light and dark (dark fill + white border). Action buttons sit above the card, never inside its link. A tile without a thumbnail gets a placeholder, not an empty box.
6. **Without data, tell the truth.** No "0 stars" or "0 uses" on something new: say "New" while it really is new (e.g. created in the last 14 days); after that, state the fact ("In no deck").
7. **Pick the layout by the task.** Comparing numbers or reading names across items → a table or rows. Choosing by picture → cards.

Grids: row gap = 2× column gap. Use `text-box-trim` once browsers support it.
