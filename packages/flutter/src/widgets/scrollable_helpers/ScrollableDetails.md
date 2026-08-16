---
title: ScrollableDetails
slug: ScrollableDetails-class
---

描述 Scrollable 组件的各个方面，以便通知 [ScrollBehavior] 之类的继承组件进行装饰，或枚举组合型 Scrollable（例如 [TwoDimensionalScrollable]）的属性。

[GlowingOverscrollIndicator] 和 [Scrollbar] 之类的装饰效果在初始化时需要用到 Scrollable 的相关信息。

## 构造函数

### new

```dart
const ScrollableDetails({
  required AxisDirection direction,
  ScrollController? controller,
  ScrollPhysics? physics,
  @Deprecated(
    'Migrate to decorationClipBehavior. '
    'This property was deprecated so that its application is clearer. This clip '
    'applies to decorators, and does not directly clip a scroll view. '
    'This feature was deprecated after v3.9.0-1.0.pre.',
  )
  Clip? clipBehavior,
  Clip? decorationClipBehavior,
})
```

创建一组描述 [Scrollable] 的详情。

### horizontal

```dart
const ScrollableDetails.horizontal({
  bool reverse = false,
  ScrollController? controller,
  ScrollPhysics? physics,
  Clip? decorationClipBehavior,
})
```

专用于 [Axis.horizontal] 方向 [Scrollable] 的构造函数。

### vertical

```dart
const ScrollableDetails.vertical({
  bool reverse = false,
  ScrollController? controller,
  ScrollPhysics? physics,
  Clip? decorationClipBehavior,
})
```

专用于 [Axis.vertical] 方向 [Scrollable] 的构造函数。

## 实例属性

### clipBehavior

无 setter
[decorationClipBehavior] 的已弃用 getter。

### controller

{@macro flutter.widgets.Scrollable.controller}

### decorationClipBehavior

{@macro flutter.material.Material.clipBehavior}

[MaterialScrollBehavior] 可使用该属性来裁剪 [StretchingOverscrollIndicator]。

该 [Clip] 不会影响 [Viewport.clipBehavior]，而是由 [Scrollable] 从同一个值传递而来，以便 [StretchingOverscrollIndicator] 之类的装饰器遵循相同的裁剪方式。

默认值为 null。

### direction

{@macro flutter.widgets.Scrollable.axisDirection}

### physics

{@macro flutter.widgets.Scrollable.physics}

## 实例方法

### copyWith

```dart
ScrollableDetails copyWith({
  AxisDirection? direction,
  ScrollController? controller,
  ScrollPhysics? physics,
  Clip? decorationClipBehavior,
})
```

复制当前的 [ScrollableDetails]，并用给定的值替换当前的值。
