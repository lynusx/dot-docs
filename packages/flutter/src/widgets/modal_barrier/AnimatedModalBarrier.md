---
title: AnimatedModalBarrier
slug: AnimatedModalBarrier-class
---

一个阻止用户与其后方组件进行交互的组件，且可以配置带动画效果的颜色值。

模态屏障（modal barrier）是渲染在每个路由（route）后方的遮罩层（scrim），通常用于阻止用户与当前路由下方的路由进行交互，并且通常会部分遮暗这些路由。

例如，当屏幕上显示一个对话框时，对话框下方的页面通常会被模态屏障调暗。

该组件与 [ModalBarrier] 类似，只是它使用带动画效果的 [color]，而不是单一颜色。

另请参阅：

- [ModalRoute]，它使用了该组件。

## 构造函数

### new

```dart
const AnimatedModalBarrier({
  Key? key,
  required Animation<Color?> color,
  bool dismissible = true,
  String? semanticsLabel,
  bool? barrierSemanticsDismissible,
  VoidCallback? onDismiss,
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

{@macro flutter.widgets.ModalBarrier.clipDetailsNotifier}

### color

无 setter
如果不为空，则用该颜色填充屏障。

另请参阅：

- [ModalRoute.barrierColor]，它用于控制 [ModalRoute] 页面所构建的 [AnimatedModalBarrier] 的这一属性。

### dismissible

触摸屏障是否会将当前路由从 [Navigator] 中弹出。

另请参阅：

- [ModalRoute.barrierDismissible]，它用于控制 [ModalRoute] 页面所构建的 [AnimatedModalBarrier] 的这一属性。

### onDismiss

{@macro flutter.widgets.ModalBarrier.onDismiss}

### semanticsLabel

当屏障为 [dismissible] 时，用于该屏障的语义标签（semantics label）。

当屏障获得焦点时，该语义标签会被无障碍工具（例如 Android 上的 TalkBack 和 iOS 上的 VoiceOver）朗读出来。另请参阅：

- [ModalRoute.barrierLabel]，它用于控制 [ModalRoute] 页面所构建的 [ModalBarrier] 的这一属性。

### semanticsOnTapHint

这段提示文字会告知用户，点击 [ModalBarrier] 后可以进行什么操作。

例如，如果提示文字是“close bottom sheet”，则会被朗读为“Double tap to close bottom sheet”。

如果该值为 null，将应用默认的 onTapHint，朗读结果为“Double tap to activate”。
