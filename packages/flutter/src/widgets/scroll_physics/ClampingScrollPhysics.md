---
title: ClampingScrollPhysics
slug: ClampingScrollPhysics-class
---

适用于阻止滚动偏移超出内容边界的环境的滚动物理效果。

这是 Android 上典型可见的行为。

另请参阅：

- [ScrollConfiguration]，用它来提供 Android 上的默认滚动行为。
- [BouncingScrollPhysics]，是 iOS 回弹行为对应的物理效果。
- [GlowingOverscrollIndicator]，[ScrollConfiguration] 用它来提供 Android 上这种限制效果通常伴随的辉光效果。使用 [MaterialApp] 时，[GlowingOverscrollIndicator] 的辉光颜色会指定为使用整体主题的 [ColorScheme.secondary] 颜色。

## 构造函数

### new

```dart
const ClampingScrollPhysics({ScrollPhysics? parent})
```

创建阻止滚动偏移超出内容边界的滚动物理效果。
