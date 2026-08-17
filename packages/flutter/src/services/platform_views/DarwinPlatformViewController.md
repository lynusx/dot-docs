---
title: DarwinPlatformViewController
slug: DarwinPlatformViewController-class
---

iOS 和 macOS 视图控制器的基类。

视图控制器用于创建平台视图底层的 UIView 或 NSView，并与之交互。

## 构造函数

### new

```dart
DarwinPlatformViewController(int id, TextDirection layoutDirection)
```

供子类重写的公共默认实现。

## 实例属性

### id

由此控制器所控制的 iOS 视图的唯一标识符。

该标识符通常由 [PlatformViewsRegistry.getNextPlatformViewId] 生成。

## 实例方法

### acceptGesture

```dart
Future<void> acceptGesture()
```

接受一个活动手势。

当嵌入的 UIView 上正在发生一个触摸序列时，所有触摸事件都会被延迟。调用此方法会将被延迟的事件释放给嵌入的 UIView，使其消费该活动手势所涉及指针后续的所有触摸事件。

### dispose

```dart
Future<void> dispose()
```

释放该视图。

调用此方法后，[UiKitViewController] 对象将不可再使用。该平台视图的 `id` 在视图被释放后不能重复使用。

### rejectGesture

```dart
Future<void> rejectGesture()
```

拒绝一个活动手势。

当嵌入的 UIView 上正在发生一个触摸序列时，所有触摸事件都会被延迟。调用此方法会丢弃已缓冲的触摸事件，并阻止该活动触摸序列中涉及的指针后续的任何触摸事件到达嵌入的视图。

### setLayoutDirection

```dart
Future<void> setLayoutDirection(TextDirection layoutDirection)
```

设置该 iOS UIView 的布局方向。
