---
title: UserScrollNotification
slug: UserScrollNotification-class
---

一个通知：用户改变了滚动的 [ScrollDirection]，或已停止滚动。

关于 [ScrollView] 所朝向的方向、以及内容布局所沿的方向，请参见 [AxisDirection] 和 [GrowthDirection]。

{@macro flutter.rendering.ScrollDirection.sample}

另请参阅：

- [ScrollNotification]，描述该通知的生命周期。

## 构造函数

### new

```dart
UserScrollNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  required ScrollDirection direction,
})
```

创建一个通知：用户改变了滚动的方向。

## 实例属性

### direction

用户滚动的方向。

此值并不代表 [Viewport] 当前的 [AxisDirection] 或 [GrowthDirection]，后两者分别代表滚动偏移量递增的方向，以及内容布局所沿的方向。

{@macro flutter.rendering.ScrollDirection.sample}
