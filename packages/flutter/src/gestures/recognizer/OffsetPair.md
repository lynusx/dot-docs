---
title: OffsetPair
slug: OffsetPair-class
---

A container for a [local] and [global] [Offset] pair.

Usually, the [global] [Offset] is in the coordinate space of the screen after conversion to logical pixels and the [local] offset is the same [Offset], but transformed to a local coordinate space.

## 构造函数

### new

```dart
const OffsetPair({required Offset local, required Offset global})
```

Creates a [OffsetPair] combining a [local] and [global] [Offset].

### fromEventDelta

```dart
OffsetPair.fromEventDelta(PointerEvent event)
```

Creates a [OffsetPair] from [PointerEvent.localDelta] and [PointerEvent.delta].

### fromEventPosition

```dart
OffsetPair.fromEventPosition(PointerEvent event)
```

Creates a [OffsetPair] from [PointerEvent.localPosition] and [PointerEvent.position].

## 静态属性

### zero
A [OffsetPair] where both [Offset]s are [Offset.zero].

## 实例属性

### global
The [Offset] in the global coordinate space after conversion to logical pixels.

### local
The [Offset] in the local coordinate space.

## 操作符

### +

```dart
OffsetPair operator +(OffsetPair other)
```

Adds the `other.global` to [global] and `other.local` to [local].

### -

```dart
OffsetPair operator -(OffsetPair other)
```

Subtracts the `other.global` from [global] and `other.local` from [local].

