---
title: TextSelectionToolbar
slug: TextSelectionToolbar-class
---

A fully-functional Material-style text selection toolbar.

Tries to position itself above [anchorAbove], but if it doesn't fit, then it positions itself below [anchorBelow].

If any children don't fit in the menu, an overflow menu will automatically be created.

See also:

- [AdaptiveTextSelectionToolbar], which builds the toolbar for the current platform.
- [CupertinoTextSelectionToolbar], which is similar, but builds an iOS- style toolbar.

## 构造函数

### new

```dart
const TextSelectionToolbar({
  super.key,
  required Offset anchorAbove,
  required Offset anchorBelow,
  ToolbarBuilder toolbarBuilder = _defaultToolbarBuilder,
  required List<Widget> children,
})
```

Creates an instance of TextSelectionToolbar.

## 静态属性

### kHandleSize

The size of the text selection handles.

See also:

- [SpellCheckSuggestionsToolbar], which references this value to calculate the padding between the toolbar and anchor.

### kToolbarContentDistanceBelow

Padding between the toolbar and the anchor.

## 实例属性

### anchorAbove

{@macro cupertino_ui.TextSelectionToolbar.anchorAbove}

### anchorBelow

{@macro cupertino_ui.TextSelectionToolbar.anchorBelow}

### children

{@macro cupertino_ui.TextSelectionToolbar.children}

See also:

- [TextSelectionToolbarTextButton], which builds a default Material- style text selection toolbar text button.

### toolbarBuilder

{@macro cupertino_ui.TextSelectionToolbar.toolbarBuilder}
