---
title: CloseButton
slug: CloseButton-class
---

一个 Material Design 关闭图标按钮。

[CloseButton] 是一个带有“关闭”图标的 [IconButton]。按下时，该按钮会调用 [Navigator.maybePop] 返回上一个路由。

例如，在 add-to-app 场景中，可以用 [onPressed] 回调通过 [SystemNavigator] 弹出平台的导航栈，而不是使用 Flutter 的 [Navigator]。

在 Material Design 3 中，[style] 的 [ButtonStyle.iconColor] 和 [color] 都可用于覆盖 [CloseButton] 的默认图标颜色。如果两者都存在，在 [ButtonStyle.foregroundColor] 解析为非空值的状态下，[ButtonStyle.iconColor] 会覆盖 [color]。

对于全屏对话框或关闭时可能需要额外操作确认的页面，应使用 [CloseButton] 而不是 [BackButton]。

另请参阅：

- [AppBar]，会在适当的情况下自动在其 [AppBar.leading] 插槽中使用 [CloseButton]。
- [BackButton]，更适合用于导航树中的中间节点，或页面可以立即弹出且不影响用户数据的场景。
- [IconButton]，用于创建其他 Material Design 图标按钮。

## 构造函数

### new

```dart
const CloseButton({
  super.key,
  Color? color,
  VoidCallback? onPressed,
  ButtonStyle? style,
})
```

创建一个 Material Design 关闭图标按钮。
