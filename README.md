# playff

Playff Display -- condensed display serif, SemiBold 600.

Derived from Playfair Display (OFL 1.1):
- instanced at wght 636.5
- condensed horizontally (0.741), scaled vertically (0.887)
- advance widths harmonized to target rhythm
- i/j stroke correction (per-contour dilation)

## files

- `fonts/` -- static TTF + WOFF2
- `playfair-src/` -- upstream variable font + OFL.txt

## use

```css
@font-face {
  font-family: "Playff Display";
  src: url("fonts/PlayffDisplay-SemiBold.woff2") format("woff2");
  font-weight: 600;
  font-display: swap;
}
```

## license

OFL 1.1. Original Playfair Display copyright retained in the font
notices; renamed per the reserved font name terms.
