---
title: MenuAnchorChildBuilder
slug: MenuAnchorChildBuilder-typedef
---

```dart
typedef MenuAnchorChildBuilder =
    Widget Function(
      BuildContext context,
      MenuController controller,
      Widget? child,
    )
```

[MenuAnchor.builder] 用于构建 [MenuAnchor] 所包裹组件的构建器函数类型。

`context` 是构建该组件所处的上下文。

`controller` 是可用于打开和关闭菜单的 [MenuController]。

`child` 是通过 [MenuAnchor.child] 属性提供的可选子组件，该子组件应当被纳入该函数的返回结果中。
