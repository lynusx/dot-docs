---
title: BouncingScrollPhysics
slug: BouncingScrollPhysics-class
---

适用于允许滚动偏移超出内容边界、随后将内容弹回边界的环境的滚动物理效果。

这是 iOS 上典型可见的行为。

如果滚动视图的内容没有超出视口（viewport）的大小，单独使用 [BouncingScrollPhysics] 不会产生越界滚动效果。若想不论滚动视图长度如何都产生越界滚动和回弹效果，请将其与 [AlwaysScrollableScrollPhysics] 组合使用。

{@tool snippet}

```dart
const BouncingScrollPhysics(parent: AlwaysScrollableScrollPhysics())
```

{@end-tool}

另请参阅：

- [ScrollConfiguration]，用它来提供 iOS 上的默认滚动行为。
- [ClampingScrollPhysics]，是 Android 限制式行为对应的物理效果。
- [ScrollPhysics]，了解更多组合不同类型 [ScrollPhysics] 对象以获得所需滚动物理效果的示例。

## 构造函数

### new

```dart
const BouncingScrollPhysics({
  ScrollDecelerationRate decelerationRate = ScrollDecelerationRate.normal,
  ScrollPhysics? parent,
})
```

创建从边界回弹的滚动物理效果。

## 实例属性

### decelerationRate

用于确定摩擦力模拟的参数。

## 实例方法

### carriedMomentum

```dart
double carriedMomentum(double existingVelocity)
```

override
模拟 iOS 上连续快速滑动（fling）时滚动速度递增效果的动量累积函数。

最近一次快速滑动的速度并不是重要因素。现有速度以及（与之相关的）距上次快速滑动的时间才是速度传递计算的影响因素。

### frictionFactor

```dart
double frictionFactor(double overscrollFraction)
```

应用于越界滚动的系数，使得滚动超出可滚动内容边界时看起来比在边界内滚动更费力。其实现方式是降低滚动效果输出与滚动手势输入之间的比例。

对于 [ScrollDecelerationRate.normal]，该系数起始值为 0.52；对于 [ScrollDecelerationRate.fast]，起始值为 0.26。

`overscrollFraction` 表示用户拖动超出边界的程度，0.0 表示没有越界滚动。随着该值增大，摩擦系数会按二次方规律减小，使进一步的越界滚动更加困难。
