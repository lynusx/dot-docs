---
title: MenuAcceleratorLabel
slug: MenuAcceleratorLabel-class
---

A widget that draws the label text for a menu item (typically a [MenuItemButton] or [SubmenuButton]) and renders its child with information about the currently active keyboard accelerator.

On platforms other than macOS and iOS, this widget listens for the Alt key to be pressed, and when it is down, will update the label by calling the builder again with the position of the accelerator in the label string. While the Alt key is pressed, it registers a shortcut with the [ShortcutRegistry] mapped to a [VoidCallbackIntent] containing the callback defined by the nearest [MenuAcceleratorCallbackBinding].

Because the accelerators are registered with the [ShortcutRegistry], any other shortcuts in the widget tree between the [primaryFocus] and the [ShortcutRegistry] that define Alt-based shortcuts using the same keys will take precedence over the accelerators.

Because accelerators aren't used on macOS and iOS, the label ignores the Alt key on those platforms, and the [builder] is always given -1 as an accelerator index. Accelerator labels are still stripped of their accelerator markers.

The built-in menu items [MenuItemButton] and [SubmenuButton] already provide the appropriate [MenuAcceleratorCallbackBinding], so unless you are creating your own custom menu item type that takes a [MenuAcceleratorLabel], it is not necessary to provide one.

{@template flutter.material.MenuAcceleratorLabel.accelerator_sample}
{@tool dartpad} This example shows a [MenuBar] that handles keyboard accelerators using [MenuAcceleratorLabel]. To use the accelerators, press the Alt key to see which letters are underlined in the menu bar, and then press the appropriate letter. Accelerators are not supported on macOS or iOS since those platforms don't support them natively, so this demo will only show a regular Material menu bar on those platforms.

** See code in examples/api/lib/material/menu_anchor/menu_accelerator_label.0.dart **
{@end-tool}
{@endtemplate}

## 构造函数

### new

```dart
const MenuAcceleratorLabel(
  String label, {
  Key? key,
  MenuAcceleratorChildBuilder builder = defaultLabelBuilder,
})
```

Creates a const [MenuAcceleratorLabel].

The [label] parameter is required.

## 静态方法

### defaultLabelBuilder

```dart
Widget defaultLabelBuilder(
  BuildContext context,
  String label,
  int index,
)
```

Serves as the default value for [builder], rendering the label as a [RichText] widget with appropriate [TextSpan]s for rendering the label with an underscore under the selected accelerator for the label when the [index] is non-negative, and a [Text] widget when the [index] is negative.

{@macro flutter.material.menu_anchor.menu_accelerator_child_builder.args}

### stripAcceleratorMarkers

```dart
String stripAcceleratorMarkers(
  String label, {
  void Function(int index)? setIndex,
})
```

Strips out any accelerator markers from the given [label], and unescapes any escaped ampersands.

If [setIndex] is supplied, it will be called before this function returns with the index in the returned string of the accelerator character.

{@macro flutter.material.menu_anchor.menu_accelerator_label.label}

## 实例属性

### builder

The optional [MenuAcceleratorChildBuilder] which is used to build the widget that displays the label itself.

The [defaultLabelBuilder] function serves as the default value for [builder], rendering the label as a [RichText] widget with appropriate [TextSpan]s for rendering the label with an underscore under the selected accelerator for the label when accelerators have been activated.

{@macro flutter.material.menu_anchor.menu_accelerator_child_builder.args}

When writing the builder function, it's not necessary to take the current platform into account. On platforms which don't support accelerators (e.g. macOS and iOS), the passed accelerator index will always be -1, and the accelerator markers will already be stripped.

### displayLabel

no setter
Returns the [label] with any accelerator markers removed.

This getter just calls [stripAcceleratorMarkers] with the [label].

### hasAccelerator

no setter
Whether [label] contains an accelerator definition.

{@macro flutter.material.menu_anchor.menu_accelerator_label.label}

### label

The label string that should be displayed.

The label string provides the label text, as well as the possible characters which could be used as accelerators in the menu system.

{@template flutter.material.menu_anchor.menu_accelerator_label.label}
To indicate which letters in the label are to be used as accelerators, add an "&" character before the character in the string. If more than one character has an "&" in front of it, then the characters appearing earlier in the string are preferred. To represent a literal "&", insert "&&" into the string. All other ampersands will be removed from the string before calling [MenuAcceleratorLabel.builder]. Bare ampersands at the end of the string or before whitespace are stripped and ignored.
{@endtemplate}

See also:

- [displayLabel], which returns the [label] with all of the ampersands stripped out of it, and double ampersands converted to ampersands.
- [stripAcceleratorMarkers], which returns the supplied string with all of the ampersands stripped out of it, and double ampersands converted to ampersands, and optionally calls a callback with the index of the accelerator character found.
