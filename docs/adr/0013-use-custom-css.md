# ADR-0013: Use Custom CSS Instead of Pico CSS

## Status

Accepted

Supersedes ADR-0002

## Context

ADR-0002 chose Pico CSS as the base framework,
with custom CSS overrides on top.

In practice, Pico's defaults for spacing and type sizes are hard to change.
Its rules set sizes and margins through many internal variables and selectors,
so `style.css` has grown into a set of overrides that fight Pico
rather than a description of the design.

Pico also owns most of the site's colors.
Only the accent color goes through our own semantic tokens in `colors.css`;
background, text, muted text, borders and code backgrounds come from Pico.

The site's HTML is small and semantic:
a header with navigation, headings, paragraphs, links, lists, code blocks and the occasional blockquote.
There are no forms or tables, which were a large part of what Pico offered.

## Decision

Remove Pico CSS and write the site's styles as plain CSS.

- All colors go through a two-layer system in `colors.css`:
  primitives hold the raw values, semantic tokens assign them to roles,
  and only semantic tokens appear in other stylesheets.
  Existing colors stay the same.
- Font sizes, spacing and measure follow a reference site
  and are defined as custom properties.
- Fonts are set through custom properties,
  so self-hosted custom fonts can replace the system font stacks later.
- Spacing uses logical properties.
- No preprocessor or build step for CSS.

The change is done in small steps that each leave the site looking right:
first route Pico's colors through our tokens,
then remove Pico together with a replacement base stylesheet,
then adjust typography and spacing one concern at a time.

## Consequences

- No third-party CSS request; the page no longer depends on jsDelivr.
- Every style on the page is written in this repository and can be changed directly.
- Dark mode is handled by redefining semantic color tokens under `prefers-color-scheme`.
- Styles for elements Pico handled implicitly (code, blockquotes, lists, focus rings)
  must be written and maintained by us.
- Adding forms, tables or other new elements later means styling them ourselves.
