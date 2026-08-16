---
title: PageMetrics
slug: PageMetrics-class
---

[PageView] 的度量信息。

这些度量信息可以从 [PageView] 生成的 [ScrollNotification] 中获取。

## 构造函数

### new

```dart
PageMetrics({
  required double? minScrollExtent,
  required double? maxScrollExtent,
  required double? pixels,
  required double? viewportDimension,
  required AxisDirection axisDirection,
  required double viewportFraction,
  required double devicePixelRatio,
})
```

创建一个与 [PageView] 相关联的值的不可变快照。

## 实例属性

### page

无 setter
[PageView] 中当前显示的页面。

### viewportFraction

每个页面所占据视口的比例。

用于根据当前的 [pixels] 计算出 [page]。
