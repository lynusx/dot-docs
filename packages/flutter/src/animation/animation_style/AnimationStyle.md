---
title: AnimationStyle
slug: AnimationStyle-class
---

用于覆盖动画的默认参数。

目前，以下组件使用此类：

- [Expansible]
- [ExpansionTile]
- [MaterialApp]
- [PopupMenuButton]
- [ScaffoldMessengerState.showSnackBar]
- [showBottomSheet]
- [showModalBottomSheet]

如果将 [duration] 和 [reverseDuration] 设置为 [Duration.zero]，则相应的动画将被禁用。

所有参数均为可选。如果未指定任何参数，则使用默认动画。

## 构造函数

### new

```dart
const AnimationStyle({
  Curve? curve,
  Duration? duration,
  Curve? reverseCurve,
  Duration? reverseDuration,
})
```

创建一个 Animation Style 类的实例。

## 静态属性

### noAnimation

创建一个无动画的 Animation Style 类实例。

## 静态方法

### lerp

```dart
AnimationStyle? lerp(AnimationStyle? a, AnimationStyle? b, double t)
```

在两个动画样式之间进行线性插值。

## 实例属性

### curve

如果指定，动画将使用此曲线。

### duration

如果指定，动画将使用此时长。

### reverseCurve

如果指定，反向动画将使用此曲线。

### reverseDuration

如果指定，反向动画将使用此时长。

## 实例方法

### copyWith

```dart
AnimationStyle copyWith({
  Curve? curve,
  Duration? duration,
  Curve? reverseCurve,
  Duration? reverseDuration,
})
```

基于当前选择创建一个新的 [AnimationStyle]，并覆盖所提供的参数。

### merge

```dart
AnimationStyle merge(AnimationStyle? other)
```

创建一个新的 [AnimationStyle]，它是此动画样式与给定的 `other` 动画样式的组合。

如果 `other` 非空，则使用其非空属性覆盖此样式中对应的属性。

如果 `other` 为空，则返回此动画样式。
