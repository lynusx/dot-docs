---
title: ButtonLayerBuilder
slug: ButtonLayerBuilder-typedef
---

```dart
typedef ButtonLayerBuilder =
    Widget Function(
      BuildContext context,
      Set<WidgetState> states,
      Widget? child,
    )
```

[ButtonStyle.backgroundBuilder] 和 [ButtonStyle.foregroundBuilder] 的类型。

[states] 参数是按钮当前的按下/悬停等状态。[child] 通常是返回组件的后代组件。
</content>
