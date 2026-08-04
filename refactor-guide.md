# Product refactor guide

Last reviewed: 2026-08-04

CMDC, Ledger, SpikeChat, SpikeStat, Budget, and Design share tokens, typography,
navigation patterns, motion, cards, forms, and icon style. Their color, imagery,
copy, and data remain product-specific.

## Required foundation

- Playfair Display for headings and Inter for interface text.
- Desktop navigation uses a left sidebar; mobile navigation uses a bottom bar.
- Motion lasts 150–200ms with ease-out timing and explains state change rather
  than decorating it.
- Cards use soft elevation; forms use restrained, soft surfaces.
- Icons use a consistent thin-outline style.
- White space is a deliberate structural feature.

## Refactor sequence

1. Inventory existing workflows and preserve the data contract.
2. Map existing values to shared tokens before changing components.
3. Build navigation and layout shells before detailed visual styling.
4. Replace one component family at a time and verify behavior continuously.
5. Validate keyboard, pointer, touch, narrow viewport, reduced-motion, and
   production data flows.

Wonky Zipper follows its own brief and visual system.
