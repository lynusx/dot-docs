---
title: Priority
slug: Priority-class
---

A task priority, as passed to [SchedulerBinding.scheduleTask].

## 静态属性

### animation
A task to run even when animations are running.

### idle
A task to run after all other tasks, when no animations are running.

### kMaxOffset
Maximum offset by which to clamp relative priorities.

It is still possible to have priorities that are offset by more than this amount by repeatedly taking relative offsets, but that is generally discouraged.

### touch
A task to run even when the user is interacting with the device.

## 实例属性

### value
no setter
Integer that describes this Priority value.

## 操作符

### +

```dart
Priority operator +(int offset)
```

Returns a priority relative to this priority.

A positive [offset] indicates a higher priority.

The parameter [offset] is clamped to ±[kMaxOffset].

### -

```dart
Priority operator -(int offset)
```

Returns a priority relative to this priority.

A positive offset indicates a lower priority.

The parameter [offset] is clamped to ±[kMaxOffset].

