---
title: DisabledChipAttributes
slug: DisabledChipAttributes-class
---

An interface for Material Design chips that can be enabled and disabled.

The defaults mentioned in the documentation for each attribute are what the implementing classes typically use for defaults (but this class doesn't provide or enforce them).

See also:

- [InputChip], a chip that represents a complex piece of information, such as an entity (person, place, or thing) or conversational text, in a compact form.
- [ChoiceChip], allows a single selection from a set of options. Choice chips contain related descriptive text or categories.
- [FilterChip], uses tags or descriptive words as a way to filter content.
- <https://material.io/design/components/chips.html>

## 实例属性

### disabledColor

no setter
The color used for the chip's background to indicate that it is not enabled.

The chip is disabled when [isEnabled] is false, or all three of [SelectableChipAttributes.onSelected], [TappableChipAttributes.onPressed], and [DeletableChipAttributes.onDeleted] are null.

It defaults to [Colors.black38].

### isEnabled

no setter
Whether or not this chip is enabled for input.

If this is true, but all of the user action callbacks are null (i.e. [SelectableChipAttributes.onSelected], [TappableChipAttributes.onPressed], and [DeletableChipAttributes.onDeleted]), then the control will still be shown as disabled.

This is typically used if you want the chip to be disabled, but also show a delete button.

For classes which don't have this as a constructor argument, [isEnabled] returns true if their user action callback is set.

Defaults to true.
