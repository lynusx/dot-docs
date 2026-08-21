---
title: BackButton
slug: BackButton-class
---

一个 Material Design 返回图标按钮。

[BackButton] 是一个 [IconButton]，会根据当前的 [TargetPlatform] 显示合适的“返回”图标。按下时，该按钮会调用 [Navigator.maybePop] 返回上一个路由，除非提供了自定义的 [onPressed] 回调。

例如，在 add-to-app 场景中，可以用 [onPressed] 回调通过 [SystemNavigator] 弹出平台的导航栈，而不是使用 Flutter 的 [Navigator]。

在 Material Design 3 中，[style] 的 [ButtonStyle.iconColor] 和 [color] 都可用于覆盖 [BackButton] 的默认图标颜色。如果两者都存在，在 [ButtonStyle.foregroundColor] 解析为非空值的状态下，[ButtonStyle.iconColor] 会覆盖 [color]。

在决定是否显示 [BackButton] 时，可以考虑使用 `ModalRoute.canPopOf(context)` 来检查当前路由是否可以被弹出。如果该值为 false（例如当前路由是初始路由），[BackButton] 被按下时将不会产生任何效果，这可能会让用户感到困惑。

要求其祖先节点中包含一个 [Material] 组件。

另请参阅：

- [AppBar]，当 [Scaffold] 没有 [Drawer] 且当前 [Route] 不是 [Navigator] 的第一个路由时，会自动在其 [AppBar.leading] 插槽中使用 [BackButton]。
- [BackButtonIcon]，如果需要创建一个按下后响应方式不同的返回按钮，此组件会很有用。
- [IconButton]，用于创建带图标按钮的更通用组件。
- [CloseButton]，另一种可能更适合导航树叶子节点页面的选择。

## 构造函数

### new

```dart
const BackButton({
  super.key,
  Color? color,
  ButtonStyle? style,
  VoidCallback? onPressed,
})
```

为当前目标平台创建一个带有合适“返回”图标的 [IconButton]。
