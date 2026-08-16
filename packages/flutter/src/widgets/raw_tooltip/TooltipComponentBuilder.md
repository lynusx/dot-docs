---
title: TooltipComponentBuilder
slug: TooltipComponentBuilder-typedef
---

```dart
typedef TooltipComponentBuilder =
    Widget Function(BuildContext context, Animation<double> animation)
```

用于构建 tooltip 浮层子组件的函数签名。

animation 属性暴露了底层 tooltip 浮层子组件的显示/隐藏动画，可用它来驱动与该显示/隐藏动画同步的其他动画，例如让 tooltip 淡入淡出。
