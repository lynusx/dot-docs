---
title: ViewConstraints
slug: ViewConstraints-class
---

Immutable layout constraints for [FlutterView]s.

Similar to [BoxConstraints], a [Size] respects a [ViewConstraints] if, and only if, all of the following relations hold:

- [minWidth] <= [Size.width] <= [maxWidth]
- [minHeight] <= [Size.height] <= [maxHeight]

The constraints themselves must satisfy these relations:

- 0.0 <= [minWidth] <= [maxWidth] <= [double.infinity]
- 0.0 <= [minHeight] <= [maxHeight] <= [double.infinity]

For each constraint, [double.infinity] is a legal value.

For a generic class that represents these kind of constraints, see the [BoxConstraints] class.

## 构造函数

### new

```dart
const ViewConstraints({
  double minWidth = 0.0,
  double maxWidth = double.infinity,
  double minHeight = 0.0,
  double maxHeight = double.infinity,
})
```

Creates view constraints with the given constraints.

### tight

```dart
ViewConstraints.tight(Size size)
```

Creates view constraints that is respected only by the given size.

## 实例属性

### isTight
no setter
Whether there is exactly one size that satisfies the constraints.

### maxHeight
The maximum height that satisfies the constraints.

Might be [double.infinity].

### maxWidth
The maximum width that satisfies the constraints.

Might be [double.infinity].

### minHeight
The minimum height that satisfies the constraints.

### minWidth
The minimum width that satisfies the constraints.

## 实例方法

### isSatisfiedBy

```dart
bool isSatisfiedBy(Size size)
```

Whether the given size satisfies the constraints.

## 操作符

### /

```dart
ViewConstraints operator /(double factor)
```

Scales each constraint parameter by the inverse of the given factor.

