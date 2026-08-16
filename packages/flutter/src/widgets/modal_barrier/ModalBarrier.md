---
title: ModalBarrier
slug: ModalBarrier-class
---

一个阻止用户与其后方组件进行交互的组件。

模态屏障（modal barrier）是渲染在每个路由（route）后方的遮罩层（scrim），通常用于阻止用户与当前路由下方的路由进行交互，并且通常会部分遮暗这些路由。

例如，当屏幕上显示一个对话框时，对话框下方的页面通常会被模态屏障调暗。

另请参阅：

- [ModalRoute]，它间接使用了该组件。
- [AnimatedModalBarrier]，与之类似，但使用带动画效果的 [color]，而不是单一的颜色值。

## 构造函数

### new

```dart
const ModalBarrier({
  Key? key,
  Color? color,
  bool dismissible = true,
  VoidCallback? onDismiss,
  String? semanticsLabel,
  bool? barrierSemanticsDismissible = true,
  ValueNotifier<EdgeInsets>? clipDetailsNotifier,
  String? semanticsOnTapHint,
})
```

创建一个阻止用户交互的组件。

## 实例属性

### barrierSemanticsDismissible

模态屏障的语义信息是否包含在语义树（semantics tree）中。

另请参阅：

- [ModalRoute.semanticsDismissible]，它用于控制 [ModalRoute] 页面所构建的 [ModalBarrier] 的这一属性。

### clipDetailsNotifier

{@template flutter.widgets.ModalBarrier.clipDetailsNotifier}
包含一个 [EdgeInsets] 类型的值，用于指定该组件的 [SemanticsNode.rect] 应如何被裁剪。

另请参阅：

- [_SemanticsClipper]，它使用其中的值来更新其子项的 [SemanticsNode.rect]。
  {@endtemplate}

### color

如果不为空，则用该颜色填充屏障。

另请参阅：

- [ModalRoute.barrierColor]，它用于控制 [ModalRoute] 页面所构建的 [ModalBarrier] 的这一属性。

### dismissible

指定用户点击屏障时该屏障是否会被关闭。

如果为 true，且 [onDismiss] 不为空，则会调用 [onDismiss]；否则会从周围环境中的 [Navigator] 中弹出当前路由。

如果为 false，点击屏障将不会有任何效果。

另请参阅：

- [ModalRoute.barrierDismissible]，它用于控制 [ModalRoute] 页面所构建的 [ModalBarrier] 的这一属性。

### onDismiss

{@template flutter.widgets.ModalBarrier.onDismiss}
当屏障即将被关闭时调用。

如果 [onDismiss] 不为空，将调用它来代替弹出当前路由的默认行为，由该回调自行负责处理屏障的关闭。

如果为 null，将弹出周围环境中 [Navigator] 的当前路由。

如果 [dismissible] 为 false，该字段将被忽略。
{@endtemplate}

### semanticsLabel

当屏障为 [dismissible] 时，用于该屏障的语义标签（semantics label）。

当屏障获得焦点时，该语义标签会被无障碍工具（例如 Android 上的 TalkBack 和 iOS 上的 VoiceOver）朗读出来。

另请参阅：

- [ModalRoute.barrierLabel]，它用于控制 [ModalRoute] 页面所构建的 [ModalBarrier] 的这一属性。

### semanticsOnTapHint

{@macro flutter.material.ModalBottomSheetRoute.barrierOnTapHint}
