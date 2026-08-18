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
  Key? key,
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

{@macro flutter.material.TextSelectionToolbar.anchorAbove}

### anchorBelow

{@macro flutter.material.TextSelectionToolbar.anchorBelow}

### children

{@macro flutter.material.TextSelectionToolbar.children}

See also:

- [CupertinoTextSelectionToolbarButton], which builds a default Cupertino-style text selection toolbar text button.

### toolbarBuilder

{@macro flutter.material.TextSelectionToolbar.toolbarBuilder}

The given anchor and isAbove can be used to position an arrow, as in the default Cupertino toolbar.
