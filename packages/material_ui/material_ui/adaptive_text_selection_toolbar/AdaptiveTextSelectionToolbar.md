---
title: AdaptiveTextSelectionToolbar
slug: AdaptiveTextSelectionToolbar-class
---

The default context menu for text selection for the current platform.

{@template material_ui.AdaptiveTextSelectionToolbar.contextMenuBuilders}
Typically, this widget would be passed to `contextMenuBuilder` in a supported parent widget, such as:

- [EditableText.contextMenuBuilder]
- [TextField.contextMenuBuilder]
- [CupertinoTextField.contextMenuBuilder]
- [SelectionArea.contextMenuBuilder]
- [SelectableText.contextMenuBuilder]
  {@endtemplate}

See also:

- [EditableText.getEditableButtonItems], which returns the default [ContextMenuButtonItem]s for [EditableText] on the platform.
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons], which builds the button Widgets for the current platform given [ContextMenuButtonItem]s.
- [CupertinoAdaptiveTextSelectionToolbar], which does the same thing as this widget but only for Cupertino context menus.
- [TextSelectionToolbar], the default toolbar for Android.
- [DesktopTextSelectionToolbar], the default toolbar for desktop platforms other than MacOS.
- [CupertinoTextSelectionToolbar], the default toolbar for iOS.
- [CupertinoDesktopTextSelectionToolbar], the default toolbar for MacOS.

## 构造函数

### new

```dart
const AdaptiveTextSelectionToolbar({
  super.key,
  required List<Widget>? children,
  required TextSelectionToolbarAnchors anchors,
})
```

Create an instance of [AdaptiveTextSelectionToolbar] with the given [children].

See also:

{@template material_ui.AdaptiveTextSelectionToolbar.buttonItems}

- [AdaptiveTextSelectionToolbar.buttonItems], which takes a list of [ContextMenuButtonItem]s instead of [children] widgets.
  {@endtemplate}
  {@template material_ui.AdaptiveTextSelectionToolbar.editable}
- [AdaptiveTextSelectionToolbar.editable], which builds the default children for an editable field.
  {@endtemplate}
  {@template material_ui.AdaptiveTextSelectionToolbar.editableText}
- [AdaptiveTextSelectionToolbar.editableText], which builds the default children for an [EditableText].
  {@endtemplate}
  {@template material_ui.AdaptiveTextSelectionToolbar.selectable}
- [AdaptiveTextSelectionToolbar.selectable], which builds the default children for content that is selectable but not editable.
  {@endtemplate}

### buttonItems

```dart
const AdaptiveTextSelectionToolbar.buttonItems({
  super.key,
  required List<ContextMenuButtonItem>? buttonItems,
  required TextSelectionToolbarAnchors anchors,
})
```

Create an instance of [AdaptiveTextSelectionToolbar] whose children will be built from the given [buttonItems].

See also:

{@template material_ui.AdaptiveTextSelectionToolbar.new}

- [AdaptiveTextSelectionToolbar.new], which takes the children directly as a list of widgets.
  {@endtemplate}
  {@macro material_ui.AdaptiveTextSelectionToolbar.editable}
  {@macro material_ui.AdaptiveTextSelectionToolbar.editableText}
  {@macro material_ui.AdaptiveTextSelectionToolbar.selectable}

### editable

```dart
AdaptiveTextSelectionToolbar.editable({
  super.key,
  required ClipboardStatus clipboardStatus,
  required VoidCallback? onCopy,
  required VoidCallback? onCut,
  required VoidCallback? onPaste,
  required VoidCallback? onSelectAll,
  required VoidCallback? onLookUp,
  required VoidCallback? onSearchWeb,
  required VoidCallback? onShare,
  required VoidCallback? onLiveTextInput,
  required TextSelectionToolbarAnchors anchors,
})
```

Create an instance of [AdaptiveTextSelectionToolbar] with the default children for an editable field.

If an on* callback parameter is null, then its corresponding button will not be built.

These callbacks are called when their corresponding button is activated and only then. For example, `onPaste` is called when the user taps the "Paste" button in the context menu and not when the user pastes with the keyboard.

See also:

{@macro material_ui.AdaptiveTextSelectionToolbar.new}
{@macro material_ui.AdaptiveTextSelectionToolbar.editableText}
{@macro material_ui.AdaptiveTextSelectionToolbar.buttonItems}
{@macro material_ui.AdaptiveTextSelectionToolbar.selectable}

### editableText

```dart
AdaptiveTextSelectionToolbar.editableText({
  super.key,
  required EditableTextState editableTextState,
})
```

Create an instance of [AdaptiveTextSelectionToolbar] with the default children for an [EditableText].

See also:

{@macro material_ui.AdaptiveTextSelectionToolbar.new}
{@macro material_ui.AdaptiveTextSelectionToolbar.editable}
{@macro material_ui.AdaptiveTextSelectionToolbar.buttonItems}
{@macro material_ui.AdaptiveTextSelectionToolbar.selectable}

### selectable

```dart
AdaptiveTextSelectionToolbar.selectable({
  super.key,
  required VoidCallback onCopy,
  required VoidCallback onSelectAll,
  required VoidCallback? onShare,
  required SelectionGeometry selectionGeometry,
  required TextSelectionToolbarAnchors anchors,
})
```

Create an instance of [AdaptiveTextSelectionToolbar] with the default children for selectable, but not editable, content.

See also:

{@macro material_ui.AdaptiveTextSelectionToolbar.new}
{@macro material_ui.AdaptiveTextSelectionToolbar.buttonItems}
{@macro material_ui.AdaptiveTextSelectionToolbar.editable}
{@macro material_ui.AdaptiveTextSelectionToolbar.editableText}

### selectableRegion

```dart
AdaptiveTextSelectionToolbar.selectableRegion({
  super.key,
  required SelectableRegionState selectableRegionState,
})
```

Create an instance of [AdaptiveTextSelectionToolbar] with the default children for a [SelectableRegion].

See also:

{@macro material_ui.AdaptiveTextSelectionToolbar.new}
{@macro material_ui.AdaptiveTextSelectionToolbar.buttonItems}
{@macro material_ui.AdaptiveTextSelectionToolbar.editable}
{@macro material_ui.AdaptiveTextSelectionToolbar.editableText}
{@macro material_ui.AdaptiveTextSelectionToolbar.selectable}

## 静态方法

### getAdaptiveButtons

```dart
Iterable<Widget> getAdaptiveButtons(
  BuildContext context,
  List<ContextMenuButtonItem> buttonItems,
)
```

Returns a List of Widgets generated by turning [buttonItems] into the default context menu buttons for the current platform.

This is useful when building a text selection toolbar with the default button appearance for the given platform, but where the toolbar and/or the button actions and labels may be custom.

<callout-box>

This sample demonstrates how to use `getAdaptiveButtons` to generate default button widgets in a custom toolbar.

{@macro material_ui.dartpad_guide}

{@example /example/lib/context_menu/editable_text_toolbar_builder.2.dart#body}

</callout-box>

See also:

- [CupertinoAdaptiveTextSelectionToolbar.getAdaptiveButtons], which is the Cupertino equivalent of this class and builds only the Cupertino buttons.

### getButtonLabel

```dart
String getButtonLabel(
  BuildContext context,
  ContextMenuButtonItem buttonItem,
)
```

Returns the default button label String for the button of the given [ContextMenuButtonType] on any platform.

## 实例属性

### anchors

{@macro cupertino_ui.AdaptiveTextSelectionToolbar.anchors}

### buttonItems

{@template material_ui.AdaptiveTextSelectionToolbar.buttonItems}
The [ContextMenuButtonItem]s that will be turned into the correct button widgets for the current platform.
{@endtemplate}

### children

The children of the toolbar, typically buttons.
