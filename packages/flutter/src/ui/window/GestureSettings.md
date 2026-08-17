---
title: GestureSettings
slug: GestureSettings-class
---

针对手势行为（例如触摸容差）的特定平台配置。

这些设置通过 [FlutterView.gestureSettings] 提供给每个 view，配置手势行为时应优先使用这些设置，而非框架常量。

字段值为 `null` 表示该平台或 view 没有偏好设置，此时应改用后备常量。

## 构造函数

### new

```dart
const GestureSettings({
  double? physicalTouchSlop,
  double? physicalDoubleTapSlop,
})
```

创建一个新的 [GestureSettings] 值。

可以考虑在现有设置对象上使用 [GestureSettings.copyWith]，以确保新添加的字段被正确设置。

## 实例属性

### physicalDoubleTapSlop

双击操作中第一次和第二次点击之间，仍能被识别为双击的最大漂移物理像素数。

如果为 `null`，则应改用框架默认的双击容差配置。

### physicalTouchSlop

指针在被视为有意移动之前，允许漂移的物理像素数。

如果为 `null`，则应改用框架默认的触摸容差配置。

## 实例方法

### copyWith

```dart
GestureSettings copyWith({
  double? physicalTouchSlop,
  double? physicalDoubleTapSlop,
})
```

基于现有值创建一个新的 [GestureSettings] 对象，覆盖所有提供的字段。
