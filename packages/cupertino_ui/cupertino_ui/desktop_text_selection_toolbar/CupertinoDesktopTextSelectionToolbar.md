---
title: CupertinoDesktopTextSelectionToolbar
slug: CupertinoDesktopTextSelectionToolbar-class
---

A macOS-style text selection toolbar.

Typically displays buttons for text manipulation, e.g. copying and pasting text.

Tries to position itself as closely as possible to [anchor] while remaining fully inside the viewport.

See also:

- [CupertinoAdaptiveTextSelectionToolbar], where this is used to build the toolbar for desktop platforms.
- [AdaptiveTextSelectionToolbar], where this is used to build the toolbar on macOS.
- [DesktopTextSelectionToolbar], which is similar but builds a Material-style desktop toolbar.

## 构造函数

### new

```dart
const CupertinoDesktopTextSelectionToolbar({
  super.key,
  required Offset anchor,
  required List<Widget> children,
})
```

Creates a const instance of CupertinoTextSelectionToolbar.

## 实例属性

### anchor

{@template cupertino_ui.DesktopTextSelectionToolbar.anchor}
The point where the toolbar will attempt to position itself as closely as possible.
{@endtemplate}

### children

{@macro cupertino_ui.TextSelectionToolbar.children}

See also:

- [CupertinoDesktopTextSelectionToolbarButton], which builds a default macOS-style text selection toolbar text button.
