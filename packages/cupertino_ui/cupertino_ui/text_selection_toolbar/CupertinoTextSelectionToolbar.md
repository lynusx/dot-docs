---
title: CupertinoTextSelectionToolbar
slug: CupertinoTextSelectionToolbar-class
---

An iOS-style text selection toolbar.

Typically displays buttons for text manipulation, e.g. copying and pasting text.

Tries to position itself above [anchorAbove], but if it doesn't fit, then it positions itself below [anchorBelow].

If any children don't fit in the menu, an overflow menu will automatically be created.

See also:

- [AdaptiveTextSelectionToolbar], which builds the toolbar for the current platform.
- [TextSelectionToolbar], which is similar, but builds an Android-style toolbar.

## 构造函数

### new

```dart
const CupertinoTextSelectionToolbar({
  super.key,
  required Offset anchorAbove,
  required Offset anchorBelow,
  required List<Widget> children,
  CupertinoToolbarBuilder toolbarBuilder = _defaultToolbarBuilder,
})
```

Creates an instance of CupertinoTextSelectionToolbar.

## 静态属性

### kToolbarScreenPadding

Minimal padding from all edges of the selection toolbar to all edges of the viewport.

See also:

- [SpellCheckSuggestionsToolbar], which uses this same value for its padding from the edges of the viewport.
- [TextSelectionToolbar], which uses this same value as well.

## 实例属性

### anchorAbove

{@template cupertino_ui.TextSelectionToolbar.anchorAbove}
The focal point above which the toolbar attempts to position itself.

If there is not enough room above before reaching the top of the screen, then the toolbar will position itself below [anchorBelow].
{@endtemplate}

### anchorBelow

{@template cupertino_ui.TextSelectionToolbar.anchorBelow}
The focal point below which the toolbar attempts to position itself, if it doesn't fit above [anchorAbove].
{@endtemplate}

### children

{@template cupertino_ui.TextSelectionToolbar.children}
The children that will be displayed in the text selection toolbar.

Typically these are buttons.

Must not be empty.
{@endtemplate}

See also:

- [CupertinoTextSelectionToolbarButton], which builds a default Cupertino-style text selection toolbar text button.

### toolbarBuilder

{@template cupertino_ui.TextSelectionToolbar.toolbarBuilder}
Builds the toolbar container.

Useful for customizing the high-level background of the toolbar. The given child Widget will contain all of the [children].
{@endtemplate}

The given anchor and isAbove can be used to position an arrow, as in the default Cupertino toolbar.
