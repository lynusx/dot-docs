---
title: DrawerButton
slug: DrawerButton-class
---

一个 Material Design 抽屉图标按钮。

[DrawerButton] 是一个带有“抽屉”图标的 [IconButton]。按下时，该按钮会调用 [ScaffoldState.openDrawer] 打开 [Scaffold.drawer]。

按下时的默认行为可以通过 [onPressed] 覆盖。

另请参阅：

- [EndDrawerButton]，一个包含 [EndDrawerButtonIcon] 的 [IconButton]，会调用 [ScaffoldState.openEndDrawer] 打开 [Scaffold.endDrawer]。
- [IconButton]，用于创建带图标按钮的更通用组件。
- [Icon]，一个 Material Design 图标。
- [ThemeData.platform]，用于指定当前平台。

## 构造函数

### new

```dart
const DrawerButton({
  super.key,
  Color? color,
  ButtonStyle? style,
  VoidCallback? onPressed,
})
```

创建一个 Material Design 抽屉图标按钮。
