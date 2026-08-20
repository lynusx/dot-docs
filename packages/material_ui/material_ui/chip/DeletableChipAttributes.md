---
title: DeletableChipAttributes
slug: DeletableChipAttributes-class
---

An interface for Material Design chips that can be deleted.

The defaults mentioned in the documentation for each attribute are what the implementing classes typically use for defaults (but this class doesn't provide or enforce them).

See also:

- [Chip], a chip that displays information and can be deleted.
- [InputChip], a chip that represents a complex piece of information, such as an entity (person, place, or thing) or conversational text, in a compact form.
- <https://material.io/design/components/chips.html>

## 实例属性

### deleteButtonTooltipMessage

no setter
The message to be used for the chip's delete button tooltip.

If provided with an empty string, the tooltip of the delete button will be disabled.

If null, the default [MaterialLocalizations.deleteButtonTooltip] will be used.

If the chip is disabled, the delete button tooltip will not be shown.

### deleteIcon

no setter
The icon displayed when [onDeleted] is set.

If [deleteIconColor] is provided, it will be used as the color of the delete icon. If [deleteIconColor] is null, then the icon will use the color specified in the chip [IconTheme]. If the [IconTheme] is null, then the icon will use the color specified in the [ThemeData.iconTheme].

If a size is specified in the chip [IconTheme], then the delete icon will use that size. Otherwise, defaults to 18 pixels.

Defaults to an [Icon] widget set to use [Icons.clear]. If [ThemeData.useMaterial3] is false, then defaults to an [Icon] widget set to use [Icons.cancel].

### deleteIconBoxConstraints

no setter
Optional size constraints for the delete icon.

When unspecified, defaults to a minimum size of chip height or label height (whichever is greater) and a padding of 8.0 pixels on all sides.

The default constraints ensure that the delete icon is accessible. Specifying this parameter enables creation of delete icon smaller than the minimum size, but it is not recommended.

<callout-box>

This sample shows how to use [deleteIconBoxConstraints] to adjust delete icon size constraints.

{@macro material_ui.dartpad_guide}

{@example /example/lib/chip/deletable_chip_attributes.delete_icon_box_constraints.0.dart#body}

</callout-box>

### deleteIconColor

no setter
Used to define the delete icon's color with an [IconTheme] that contains the icon.

The default is `Color(0xde000000)` (slightly transparent black) for light themes, and `Color(0xdeffffff)` (slightly transparent white) for dark themes.

The delete icon appears if [DeletableChipAttributes.onDeleted] is non-null.

### onDeleted

no setter
Called when the user taps the [deleteIcon] to delete the chip.

If null, the delete button will not appear on the chip.

The chip will not automatically remove itself: this just tells the app that the user tapped the delete button. In order to delete the chip, you have to do something similar to the following sample:

<callout-box>

This sample shows how to use [onDeleted] to remove an entry when the delete button is tapped.

{@macro material_ui.dartpad_guide}

{@example /example/lib/chip/deletable_chip_attributes.on_deleted.0.dart#body}

</callout-box>
