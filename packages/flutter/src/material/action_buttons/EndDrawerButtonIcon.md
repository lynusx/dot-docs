---
title: EndDrawerButtonIcon
slug: EndDrawerButtonIcon-class
---

A "end drawer" icon that's appropriate for the current [TargetPlatform].

The current platform is determined by querying for the ambient [Theme].

See also:

- [DrawerButton], an [IconButton] with a [DrawerButtonIcon] that calls [ScaffoldState.openDrawer] to open the [Scaffold.drawer].
- [EndDrawerButton], an [IconButton] with an [EndDrawerButtonIcon] that calls [ScaffoldState.openEndDrawer] to open the [Scaffold.endDrawer]
- [IconButton], which is a more general widget for creating buttons with icons.
- [Icon], a Material Design icon.
- [ThemeData.platform], which specifies the current platform.

## 构造函数

### new

```dart
const EndDrawerButtonIcon({Key? key})
```

Creates an icon that shows the appropriate "end drawer" image for the current platform (as obtained from the [Theme]).

