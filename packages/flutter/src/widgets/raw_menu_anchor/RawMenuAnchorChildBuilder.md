---
title: RawMenuAnchorChildBuilder
slug: RawMenuAnchorChildBuilder-typedef
---

```dart
typedef RawMenuAnchorChildBuilder =
    Widget Function(
      BuildContext context,
      MenuController controller,
      Widget? child,
    )
```

[RawMenuAnchor.builder] 所使用的构建器函数签名，用于构建 [RawMenuAnchor] 所包裹的组件。

`context` 是构建该锚点所在的构建上下文。

`controller` 是可用于打开和关闭菜单的 [MenuController]。

`child` 是通过 [RawMenuAnchor.child] 属性提供的可选子组件，该子组件应被纳入此函数的返回结果中。
