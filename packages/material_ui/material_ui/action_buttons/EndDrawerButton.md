---
title: EndDrawerButton
slug: EndDrawerButton-class
---

A Material Design end drawer icon button.

A [EndDrawerButton] is an [IconButton] with a "drawer" icon. When pressed, the end drawer button calls [ScaffoldState.openEndDrawer] to open the [Scaffold.endDrawer].

The default behaviour on press can be overridden with [onPressed].

See also:

- [DrawerButton], an [IconButton] with a [DrawerButtonIcon] that calls [ScaffoldState.openDrawer] to open a drawer.
- [IconButton], which is a more general widget for creating buttons with icons.
- [Icon], a Material Design icon.
- [ThemeData.platform], which specifies the current platform.

## 构造函数

### new

```dart
const EndDrawerButton({
  super.key,
  Color? color,
  ButtonStyle? style,
  VoidCallback? onPressed,
})
```

Creates a Material Design end drawer icon button.
