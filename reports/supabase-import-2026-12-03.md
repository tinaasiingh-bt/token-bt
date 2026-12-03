# Supabase import report · 2026-12-03

Source: `supabase`

## New in Supabase with no rule: add a rule line for each (not imported until then) (7)

| set | supabase token | value |
|---|---|---|
| supabase-only/semantic | color-icon-interactive-active-primary.dark | "{Sky-blue.300}" |
| supabase-only/semantic | color-icon-interactive-active-primary.light | "{Blue.300}" |
| supabase-only/semantic | color-text-interactive-active-primary.dark | "{Sky-blue.300}" |
| supabase-only/semantic | color-text-interactive-active-primary.light | "{Blue.300}" |
| supabase-only/semantic | elevation-overlay-popover.light | {"x": "{X.0}", "y": "{Y.8}", "blur": "{blur.400}", "spread": "{spread.0}", "color": "{Black.400}", "type": "dropShadow"} |
| supabase-only/component | button-text-danger-background-active.dark | "{Rose.275}" |
| supabase-only/component | button-text-danger-background-active.light | "{Rose.35}" |

## Blocking errors (0)

None.

## New tokens added (mapped by a rule) (0)

None.

## Problems inside quarantined sets (not blocking, never pushed; exporter to fix) (0)

None.

## Value changes to existing tokens (2)

| set | token | before | after |
|---|---|---|---|
| semantic/elevation | elevation.overlay.popover | {"x": "{X.0}", "y": "{Y.8}", "blur": "{blur.400}", "spread": "{spread.0}", "color": "{Black.400}", "type": "dropShadow"} | {"x": "{X.0}", "y": "{Y.8}", "blur": "{blur.400}", "spread": "{spread.0}", "color": "{Black.800}", "type": "dropShadow"} |
| component/color-mode/dark | button.text.secondary.text.active | "{Light-blue.200}" | "{Light-blue.400}" |

## Type changes to existing tokens (0)

None.

## Light/dark parity problems introduced by this import (0)

None.

## Light/dark parity problems already in tokens/ (not blocking) (1)

| set | token | issue |
|---|---|---|
| component/color-mode/dark | data-grid.text.color.color | dark only |

## Quarantined tokens present in one mode only (not blocking, never pushed) (0)

None.

## Quarantined to `supabase/` (not in tokens/, not in any theme) (0)

None.

## Tokens in tokens/ missing from export (kept as-is) (2)

| set | token | value |
|---|---|---|
| semantic/color-mode/light | text.status.error | "{Red.100}" |
| semantic/color-mode/dark | text.status.error | "{Red.50}" |

## Exporter notes stripped from descriptions (0)

None.

## Metadata the export dropped but tokens/ kept (0)

None.

## Export sets with no counterpart in tokens/ (quarantined whole) (3)

| set |
|---|
| supabase-only/primitive |
| supabase-only/semantic |
| supabase-only/component |

## Sets not present in export (unchanged) (0)

None.

