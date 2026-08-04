---
title: OptionsViewOpenDirection
slug: OptionsViewOpenDirection-enum
---

A direction in which to open the options-view overlay.

See also:

- [RawAutocomplete.optionsViewOpenDirection], which is of this type.
- [RawAutocomplete.optionsViewBuilder] to specify how to build the selectable-options widget.
- [RawAutocomplete.fieldViewBuilder] to optionally specify how to build the corresponding field widget.

## 枚举值

### up
Open upward.

The bottom edge of the options view will align with the top edge of the text field built by [RawAutocomplete.fieldViewBuilder].

### down
Open downward.

The top edge of the options view will align with the bottom edge of the text field built by [RawAutocomplete.fieldViewBuilder].

### mostSpace
Open in the direction with the most available space within the overlay.

The available space is calculated as the distance from the field's top edge to the overlay's top edge (for upward opening) or from the field's bottom edge to the overlay's bottom edge (for downward opening).

If both directions have the same available space, the options view opens downward.

