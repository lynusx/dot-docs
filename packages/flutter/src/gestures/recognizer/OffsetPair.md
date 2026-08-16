---
title: OffsetPair
slug: OffsetPair-class
---

一个容器，包含一对 [local]（本地）和 [global]（全局）[Offset]。

通常，[global] [Offset] 处于转换为逻辑像素后的屏幕坐标空间中，而 [local] 偏移量是同一个 [Offset]，但已变换到本地坐标空间。

## 构造函数

### new

```dart
const OffsetPair({required Offset local, required Offset global})
```

创建一个 [OffsetPair]，将 [local] 和 [global] [Offset] 组合在一起。

### fromEventDelta

```dart
OffsetPair.fromEventDelta(PointerEvent event)
```

根据 [PointerEvent.localDelta] 和 [PointerEvent.delta] 创建一个 [OffsetPair]。

### fromEventPosition

```dart
OffsetPair.fromEventPosition(PointerEvent event)
```

根据 [PointerEvent.localPosition] 和 [PointerEvent.position] 创建一个 [OffsetPair]。

## 静态属性

### zero

一个两个 [Offset] 均为 [Offset.zero] 的 [OffsetPair]。

## 实例属性

### global

转换为逻辑像素后、处于全局坐标空间中的 [Offset]。

### local

处于本地坐标空间中的 [Offset]。

## 操作符

### +

```dart
OffsetPair operator +(OffsetPair other)
```

将 `other.global` 加到 [global] 上，将 `other.local` 加到 [local] 上。

### -

```dart
OffsetPair operator -(OffsetPair other)
```

从 [global] 中减去 `other.global`，从 [local] 中减去 `other.local`。
