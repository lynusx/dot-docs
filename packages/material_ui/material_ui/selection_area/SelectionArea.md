---
title: SelectionArea
slug: SelectionArea-class
---

A widget that introduces an area for user selections with adaptive selection controls.

This widget creates a [SelectableRegion] with platform-adaptive selection controls.

Flutter widgets are not selectable by default. To enable selection for a specific screen, consider wrapping the body of the [Route] with a [SelectionArea].

The [SelectionArea] widget must have a [Localizations] ancestor that contains a [MaterialLocalizations] delegate; using the [MaterialApp] widget ensures that such an ancestor is present.

<callout-box>

This example shows how to make a screen selectable.

{@macro material_ui.dartpad_guide}

{@example /example/lib/selection_area/selection_area.0.dart#body}

</callout-box>

See also:

- [SelectableRegion], which provides an overview of the selection system.
- [SelectableText], which enables selection on a single run of text.
- [SelectionListener], which enables accessing the [SelectionDetails] of the selectable subtree it wraps.

## 构造函数

### new

```dart
const SelectionArea({
  super.key,
  FocusNode? focusNode,
  TextSelectionControls? selectionControls,
  SelectableRegionContextMenuBuilder? contextMenuBuilder =
      _defaultContextMenuBuilder,
  TextMagnifierConfiguration? magnifierConfiguration,
  ValueChanged<SelectedContent?>? onSelectionChanged,
  required Widget child,
})
```

Creates a [SelectionArea].

If [selectionControls] is null, a platform specific one is used.

## 实例属性

### child

The child widget this selection area applies to.

{@macro flutter.widgets.ProxyWidget.child}

### contextMenuBuilder

{@macro flutter.widgets.EditableText.contextMenuBuilder}

If not provided, will build a default menu based on the ambient [ThemeData.platform].

<callout-box>

This example shows how to build a custom context menu for any selected content in a SelectionArea.

{@macro material_ui.dartpad_guide}

{@example /example/lib/context_menu/selectable_region_toolbar_builder.0.dart#body}

</callout-box>

See also:

- [AdaptiveTextSelectionToolbar], which is built by default.

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### magnifierConfiguration

The configuration for the magnifier in the selection region.

By default, builds a [CupertinoTextMagnifier] on iOS and [TextMagnifier] on Android, and builds nothing on all other platforms. To suppress the magnifier, consider passing [TextMagnifierConfiguration.disabled].

{@macro flutter.widgets.magnifier.intro}

### onSelectionChanged

Called when the selected content changes.

### selectionControls

The delegate to build the selection handles and toolbar.

If it is null, the platform specific selection control is used.
