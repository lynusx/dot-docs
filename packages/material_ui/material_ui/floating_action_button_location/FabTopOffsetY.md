---
title: FabTopOffsetY
slug: FabTopOffsetY-mixin
---

用于"顶部"浮动操作按钮位置的 Mixin，例如 [FloatingActionButtonLocation.startTop]。

在"顶部"位置中，Y 轴上会忽略 `adjustment`（通常为 [kMiniButtonOffsetAdjustment]）。对于"顶部"位置，X 轴偏移量会被调整以更靠近屏幕边缘。这样做是为了让迷你浮动操作按钮看起来与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.leading] 插槽中的 [CircleAvatar] 对齐。

## 实例方法

### getOffsetY

```dart
double getOffsetY(
  ScaffoldPrelayoutGeometry scaffoldGeometry,
  double adjustment,
)
```

override
计算悬浮在 [Scaffold.appBar] 与 [Scaffold.body] 过渡区域上方的 [FloatingActionButtonLocation] 的 y 轴偏移量。
