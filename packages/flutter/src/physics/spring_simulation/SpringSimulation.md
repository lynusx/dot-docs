---
title: SpringSimulation
slug: SpringSimulation-class
---

一个弹簧模拟。

对遵循胡克定律的、附着于弹簧上的粒子进行建模。

{@tool snippet}

此方法触发一个 [AnimationController]（一个先前构造好的 `_controller` 字段），以模拟弹簧振荡。

```dart
void _startSpringMotion() {
  _controller.animateWith(SpringSimulation(
    const SpringDescription(
      mass: 1.0,
      stiffness: 300.0,
      damping: 15.0,
    ),
    0.0, // starting position
    1.0, // ending position
    0.0, // starting velocity
  ));
}
```

{@end-tool}

此 [AnimationController] 可与 [AnimatedBuilder] 配合使用，为子组件的位置添加动画，使其看起来像附着在弹簧上。

## 构造函数

### new

```dart
SpringSimulation(
  SpringDescription spring,
  double start,
  double end,
  double velocity, {
  bool snapToEnd = false,
  Tolerance tolerance,
})
```

根据提供的弹簧描述、起始距离、结束距离和初始速度创建一个弹簧模拟。

起始和结束距离参数的单位是任意的，但必须与系统中其他长度所使用的单位保持一致。

速度的单位为 L/T，其中 L 为前述的任意长度单位，T 为驱动 [SpringSimulation] 所使用的时间单位。

如果 `snapToEnd` 为 true，当 [isDone] 返回 true 时，[x] 会被设为 `end`，[dx] 会被设为 0。这对于要求模拟精确停在结束值处的过渡效果很有用，因为弹簧本身可能无法自然地精确到达目标值。默认为 false。

## 实例属性

### type

no setter
所模拟的弹簧种类，用于调试目的。

该值由传递给 [SpringSimulation] 构造函数的 [SpringDescription] 推导得出。
