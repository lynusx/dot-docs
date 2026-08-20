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
  super.key,
  required Offset anchor,
  required List<Widget> children,
})
```

Creates a const instance of DesktopTextSelectionToolbar.

## 实例属性

### anchor

{@macro cupertino_ui.DesktopTextSelectionToolbar.anchor}

### children

{@macro cupertino_ui.TextSelectionToolbar.children}

See also:

- [DesktopTextSelectionToolbarButton], which builds a default Material-style desktop text selection toolbar text button.
