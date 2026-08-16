---
title: OverscrollIndicatorNotification
slug: OverscrollIndicatorNotification-class
---

一个通知，表示 [GlowingOverscrollIndicator] 或 [StretchingOverscrollIndicator] 即将开始显示过度滚动提示。

要阻止该提示显示，可以在该通知上调用 [disallowIndicator]。

另请参阅：

- [GlowingOverscrollIndicator]，它通过在子内容上绘制提示来生成此类通知。
- [StretchingOverscrollIndicator]，它通过对子内容应用拉伸变换来生成此类通知。

## 构造函数

### new

```dart
OverscrollIndicatorNotification({required bool leading})
```

创建一个通知，表示 [GlowingOverscrollIndicator] 或 [StretchingOverscrollIndicator] 即将开始显示过度滚动提示。

## 实例属性

### accepted

当前的过度滚动事件是否允许该提示显示。

调用 [disallowIndicator] 会将其设为 false，从而阻止过度滚动提示显示。

默认值为 true。

### leading

该提示是否会显示在滚动视图的前缘（leading edge）。

### paintOffset

控制 [GlowingOverscrollIndicator] 在哪个偏移量处绘制。

正的偏移量会使发光远离其所在边缘，也就是说，对于垂直方向、[leading] 为 true 的提示，[paintOffset] 为 100.0 时，会将提示绘制在距离顶部边缘 100.0 像素处。对于 [leading] 设为 `false` 的垂直提示，[paintOffset] 为 100.0 则会将提示绘制在距离底部 100.0 像素处。

负的 [paintOffset] 通常没有意义，因为发光会被裁剪掉。

这对 [StretchingOverscrollIndicator] 没有影响。

## 实例方法

### disallowIndicator

```dart
void disallowIndicator()
```

如果需要阻止过度滚动提示显示，调用此方法。
