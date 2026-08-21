---
title: FabContainedOffsetY
slug: FabContainedOffsetY-mixin
---

用于"包含"浮动操作按钮位置的 Mixin，例如 [FloatingActionButtonLocation.endContained]。

## 实例方法

### getOffsetY

```dart
double getOffsetY(
  ScaffoldPrelayoutGeometry scaffoldGeometry,
  double adjustment,
)
```

override
计算悬浮在 [Scaffold.bottomNavigationBar] 上方的 [FloatingActionButtonLocation] 的 y 轴偏移量，使浮动操作按钮的中心与底部导航栏的中心对齐。
