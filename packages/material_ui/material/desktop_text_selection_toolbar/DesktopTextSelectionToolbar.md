---
title: DesktopTextSelectionToolbar
slug: DesktopTextSelectionToolbar-class
---

A Material-style desktop text selection toolbar.

Typically displays buttons for text manipulation, e.g. copying and pasting text.

Tries to position its top left corner as closely as possible to [anchor] while remaining fully inside the viewport.

See also:

- [AdaptiveTextSelectionToolbar], which builds the toolbar for the current platform.
- [TextSelectionToolbar], which is similar, but builds an Android-style toolbar.

## 构造函数

### new

```dart
const DesktopTextSelectionToolbar({
  Key? key,
  required Offset anchor,
  required List<Widget> children,
})
```

Creates a const instance of DesktopTextSelectionToolbar.

## 实例属性

### anchor

{@template flutter.material.DesktopTextSelectionToolbar.anchor}
The point where the toolbar will attempt to position itself as closely as possible.
{@endtemplate}

### children

{@macro flutter.material.TextSelectionToolbar.children}

See also:

- [DesktopTextSelectionToolbarButton], which builds a default Material-style desktop text selection toolbar text button.
