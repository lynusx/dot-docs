---
title: Priority
slug: Priority-class
---

传给 [SchedulerBinding.scheduleTask] 的任务优先级。

## 静态属性

### animation

即使动画正在运行也要执行的任务。

### idle

在没有动画运行时，于所有其他任务之后运行的任务。

### kMaxOffset

限制相对优先级的最大偏移量。

反复叠加相对偏移量仍然可能得到超出此偏移量的优先级，但通常不建议这样做。

### touch

即使用户正在与设备交互也要执行的任务。

## 实例属性

### value

无 setter
描述此 Priority 值的整数。

## 操作符

### +

```dart
Priority operator +(int offset)
```

返回相对于此优先级的一个优先级。

正的 [offset] 表示更高的优先级。

参数 [offset] 会被限制在 ±[kMaxOffset] 范围内。

### -

```dart
Priority operator -(int offset)
```

返回相对于此优先级的一个优先级。

正的 offset 表示更低的优先级。

参数 [offset] 会被限制在 ±[kMaxOffset] 范围内。
