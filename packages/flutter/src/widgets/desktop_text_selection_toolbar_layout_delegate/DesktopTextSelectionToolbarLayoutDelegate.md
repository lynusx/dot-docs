---
title: DesktopTextSelectionToolbarLayoutDelegate
slug: DesktopTextSelectionToolbarLayoutDelegate-class
---

Positions the toolbar at [anchor] if it fits, otherwise moves it so that it just fits fully on-screen.

See also:

- [desktopTextSelectionControls], which uses this to position itself.
- [cupertinoDesktopTextSelectionControls], which uses this to position itself.
- [TextSelectionToolbarLayoutDelegate], which does a similar layout for the mobile text selection toolbars.

## 构造函数

### new

```dart
DesktopTextSelectionToolbarLayoutDelegate({required Offset anchor})
```

Creates an instance of TextSelectionToolbarLayoutDelegate.

## 实例属性

### anchor
The point at which to render the menu, if possible.

Should be provided in local coordinates.

