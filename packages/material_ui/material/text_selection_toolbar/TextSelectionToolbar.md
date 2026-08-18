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
  Key? key,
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

{@template flutter.material.TextSelectionToolbar.anchorAbove}
The focal point above which the toolbar attempts to position itself.

If there is not enough room above before reaching the top of the screen, then the toolbar will position itself below [anchorBelow].
{@endtemplate}

### anchorBelow

{@template flutter.material.TextSelectionToolbar.anchorBelow}
The focal point below which the toolbar attempts to position itself, if it doesn't fit above [anchorAbove].
{@endtemplate}

### children

{@template flutter.material.TextSelectionToolbar.children}
The children that will be displayed in the text selection toolbar.

Typically these are buttons.

Must not be empty.
{@endtemplate}

See also:

- [TextSelectionToolbarTextButton], which builds a default Material- style text selection toolbar text button.

### toolbarBuilder

{@template flutter.material.TextSelectionToolbar.toolbarBuilder}
Builds the toolbar container.

Useful for customizing the high-level background of the toolbar. The given child Widget will contain all of the [children].
{@endtemplate}
