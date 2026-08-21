---
title: FabDockedOffsetY
slug: FabDockedOffsetY-mixin
---

用于"停靠"浮动操作按钮位置的 Mixin，例如 [FloatingActionButtonLocation.endDocked]。

## 实例方法

### getOffsetY

```dart
double getOffsetY(
  ScaffoldPrelayoutGeometry scaffoldGeometry,
  double adjustment,
)
```

override
计算悬浮在 [Scaffold.bottomNavigationBar] 上方的 [FloatingActionButtonLocation] 的 y 轴偏移量，使浮动操作按钮的中心与底部导航栏的顶部对齐。
