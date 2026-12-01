# Assignment 13.2 - Developer Usability Review

## Purpose
Review the merchant experience when building a homepage through the Shopify Theme Editor.

## Review method
Developer-led inspection and manual Theme Editor verification.

## Review checklist

| ID | Review item | Status | Evidence |
|---|---|---|---|
| D01 | Trail Stats preset renders | Verified | Theme Editor screenshot |
| D02 | Select Trail Light scheme | Verified | Light scheme displayed |
| D03 | Select Night Camp scheme | Verified | Dark scheme displayed |
| D04 | Edit heading | Verified | Updated heading visible |
| D05 | Nested stat blocks render | Verified | Three statistics displayed |
| D06 | Gear Pick product displays | Verified | Daypack 25 L and R899.00 visible |
| D07 | Test empty states | Not tested | |
| D08 | Check desktop layout | Verified | Desktop Theme Editor screenshots |
| D09 | Check mobile layout | Verified | Mobile screenshots; statistics responsive fix |

## Findings

- Both color schemes render correctly in the Theme Editor.
- Stacked and split layouts were visually inspected.
- Trail Stats and Image and Story presets render.
- Gear Pick displays its selected product, image, title and price.
- Mobile statistics were initially wrapping. A mobile-only font-size adjustment was implemented in blocks/stat.liquid.
- The updated mobile statistics display 1.6 kg, 50 L and 100 km on single lines.
- Image and Story content stacks vertically on mobile.

## Limitations

- Partner usability testing was not conducted.
- Empty-state behaviour was not fully tested.
- Gear Pick product selection was not independently changed and tested.
- This review is developer-led and does not replace independent user testing.
