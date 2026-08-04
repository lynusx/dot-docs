---
title: GestureSettings
slug: GestureSettings-class
---

Platform specific configuration for gesture behavior, such as touch slop.

These settings are provided via [FlutterView.gestureSettings] to each view, and should be favored for configuring gesture behavior over the framework constants.

A `null` field indicates that the platform or view does not have a preference and the fallback constants should be used instead.

## 构造函数

### new

```dart
const GestureSettings({
  double? physicalTouchSlop,
  double? physicalDoubleTapSlop,
})
```

Create a new [GestureSettings] value.

Consider using [GestureSettings.copyWith] on an existing settings object to ensure that newly added fields are correctly set.

## 实例属性

### physicalDoubleTapSlop
The number of physical pixels that the first and second tap of a double tap can drift apart to still be recognized as a double tap.

If `null`, the framework's default double tap slop configuration should be used instead.

### physicalTouchSlop
The number of physical pixels a pointer is allowed to drift before it is considered an intentional movement.

If `null`, the framework's default touch slop configuration should be used instead.

## 实例方法

### copyWith

```dart
GestureSettings copyWith({
  double? physicalTouchSlop,
  double? physicalDoubleTapSlop,
})
```

Create a new [GestureSettings] object from an existing value, overwriting all of the provided fields.

