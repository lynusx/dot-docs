---
title: HeroController
slug: HeroController-class
---

一个管理 [Hero] 转场的 [Navigator] 观察者（observer）。

[HeroController] 的实例应该被用在 [Navigator.observers] 中。[MaterialApp] 会自动完成这一操作。

## 构造函数

### new

```dart
HeroController({CreateRectTween? createRectTween})
```

使用给定的 [RectTween] 构造器（如果提供了的话）创建一个 hero 控制器。

[createRectTween] 参数是可选的。如果为 null，该控制器会使用一个线性的 [Tween<Rect>]。

## 实例属性

### createRectTween

用于创建 [RectTween]，以便在飞行过程中对 hero 的位置进行插值计算。

如果为 null，该控制器会使用一个线性的 [RectTween]。

## 实例方法

### dispose

```dart
void dispose()
```

释放资源。
