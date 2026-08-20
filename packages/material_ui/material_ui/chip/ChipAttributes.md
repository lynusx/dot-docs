---
title: ChipAttributes
slug: ChipAttributes-class
---

An interface defining the base attributes for a Material Design chip.

Chips are compact elements that represent an attribute, text, entity, or action.

The defaults mentioned in the documentation for each attribute are what the implementing classes typically use for defaults (but this class doesn't provide or enforce them).

See also:

- [Chip], a chip that displays information and can be deleted.
- [InputChip], a chip that represents a complex piece of information, such as an entity (person, place, or thing) or conversational text, in a compact form.
- [ChoiceChip], allows a single selection from a set of options. Choice chips contain related descriptive text or categories.
- [FilterChip], uses tags or descriptive words as a way to filter content.
- [ActionChip], represents an action related to primary content.
- <https://material.io/design/components/chips.html>

## 实例属性

### autofocus

no setter
{@macro flutter.widgets.Focus.autofocus}

### avatar

no setter
A widget to display prior to the chip's label.

Typically a [CircleAvatar] widget.

### avatarBoxConstraints

no setter
Optional size constraints for the avatar.

When unspecified, defaults to a minimum size of chip height or label height (whichever is greater) and a padding of 8.0 pixels on all sides.

The default constraints ensure that the avatar is accessible. Specifying this parameter enables creation of avatar smaller than the minimum size, but it is not recommended.

<callout-box>

This sample shows how to use [avatarBoxConstraints] to adjust avatar size constraints

{@macro material_ui.dartpad_guide}

{@example /example/lib/chip/chip_attributes.avatar_box_constraints.0.dart#body}

</callout-box>

### backgroundColor

no setter
Color to be used for the unselected, enabled chip's background.

The default is light grey.

### chipAnimationStyle

no setter
Used to override the default chip animations durations.

If [ChipAnimationStyle.enableAnimation] with duration or reverse duration is provided, it will be used to override the chip enable and disable animation durations. If it is null, then default duration will be 75ms.

If [ChipAnimationStyle.selectAnimation] with duration or reverse duration is provided, it will be used to override the chip select and unselect animation durations. If it is null, then default duration will be 195ms.

If [ChipAnimationStyle.avatarDrawerAnimation] with duration or reverse duration is provided, it will be used to override the chip checkmark animation duration. If it is null, then default duration will be 150ms.

If [ChipAnimationStyle.deleteDrawerAnimation] with duration or reverse duration is provided, it will be used to override the chip delete icon animation duration. If it is null, then default duration will be 150ms.

<callout-box>

This sample showcases how to override the chip animations durations using [ChipAnimationStyle].

{@macro material_ui.dartpad_guide}

{@example /example/lib/chip/chip_attributes.chip_animation_style.0.dart#body}

</callout-box>

### clipBehavior

no setter
{@macro cupertino_ui.Material.clipBehavior}

Defaults to [Clip.none].

### color

no setter
The color that fills the chip, in all [WidgetState]s.

Defaults to null.

Resolves in the following states:

- [WidgetState.selected].
- [WidgetState.disabled].

### elevation

no setter
Elevation to be applied on the chip relative to its parent.

This controls the size of the shadow below the chip.

Defaults to 0. The value is always non-negative.

### focusNode

no setter
{@macro flutter.widgets.Focus.focusNode}

### iconTheme

no setter
Theme used for all icons in the chip.

If this is null and [ThemeData.useMaterial3] is true, then [IconThemeData] with a [ColorScheme.primary] color and a size of 18.0 is used when the chip is enabled, and [IconThemeData] with a [ColorScheme.onSurface] color and a size of 18.0 is used when the chip is disabled. Otherwise, it defaults to null.

### label

no setter
The primary content of the chip.

Typically a [Text] widget.

### labelPadding

no setter
The padding around the [label] widget.

By default, this is 4 logical pixels at the beginning and the end of the label, and zero on top and bottom.

### labelStyle

no setter
The style to be applied to the chip's label.

If this is null and [ThemeData.useMaterial3] is true, then [TextTheme.labelLarge] is used. Otherwise, [TextTheme.bodyLarge] is used. This only has an effect on widgets that respect the [DefaultTextStyle], such as [Text].

If [TextStyle.color] is a [WidgetStateProperty<Color>], [WidgetStateProperty.resolve] is used for the following [WidgetState]s:

- [WidgetState.disabled].
- [WidgetState.selected].
- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.pressed].

### materialTapTargetSize

no setter
Configures the minimum size of the tap target.

Defaults to [ThemeData.materialTapTargetSize].

See also:

- [MaterialTapTargetSize], for a description of how this affects tap targets.

### mouseCursor

no setter
The cursor for a mouse pointer when it enters or is hovering over the widget.

If [mouseCursor] is a [WidgetStateMouseCursor], [WidgetStateProperty.resolve] is used for the following [WidgetState]s:

- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.disabled].

If this property is null, [WidgetStateMouseCursor.adaptiveClickable] will be used.

### padding

no setter
The padding between the contents of the chip and the outside [shape].

If this is null and [ThemeData.useMaterial3] is true, then a padding of 8.0 logical pixels on all sides is used. Otherwise, it defaults to a padding of 4.0 logical pixels on all sides.

### shadowColor

no setter
Color of the chip's shadow when the elevation is greater than 0.

If this is null and [ThemeData.useMaterial3] is true, then [Colors.transparent] color is used. Otherwise, it defaults to null.

### shape

no setter
The [OutlinedBorder] to draw around the chip.

Defaults to the shape in the ambient [ChipThemeData]. If the theme shape resolves to null and [ThemeData.useMaterial3] is true, then [RoundedRectangleBorder] with a circular border radius of 8.0 is used. Otherwise, [StadiumBorder] is used.

This shape is combined with [side] to create a shape decorated with an outline. If [side] is not null or side of [shape] is [BorderSide.none], side of [shape] is ignored. To omit the outline entirely, pass [BorderSide.none] to [side].

If it is a [WidgetStateOutlinedBorder], [WidgetStateProperty.resolve] is used for the following [WidgetState]s:

- [WidgetState.disabled].
- [WidgetState.selected].
- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.pressed].

### side

no setter
The color and weight of the chip's outline.

Defaults to the border side in the ambient [ChipThemeData]. If the theme border side resolves to null and [ThemeData.useMaterial3] is true, then [BorderSide] with a [ColorScheme.outline] color is used when the chip is enabled, and [BorderSide] with a [ColorScheme.onSurface] color with an opacity of 0.12 is used when the chip is disabled. Otherwise, it defaults to null.

This value is combined with [shape] to create a shape decorated with an outline. To omit the outline entirely, pass [BorderSide.none] to [side].

If it is a [WidgetStateBorderSide], [WidgetStateProperty.resolve] is used for the following [WidgetState]s:

- [WidgetState.disabled].
- [WidgetState.selected].
- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.pressed].

### surfaceTintColor

no setter
Color of the chip's surface tint overlay when its elevation is greater than 0.

This is not recommended for use. [Material 3 spec](https://m3.material.io/styles/color/the-color-system/color-roles) introduced a set of tone-based surfaces and surface containers in its [ColorScheme], which provide more flexibility. The intention is to eventually remove surface tint color from the framework.

If this is null, defaults to [Colors.transparent].

### visualDensity

no setter
Defines how compact the chip's layout will be.

Chips are unaffected by horizontal density changes.

{@macro material_ui.themedata.visualDensity}

See also:

- [ThemeData.visualDensity], which specifies the [visualDensity] for all widgets within a [Theme].
