---
title: HeroController
slug: HeroController-class
---

A [Navigator] observer that manages [Hero] transitions.

An instance of [HeroController] should be used in [Navigator.observers]. This is done automatically by [MaterialApp].

## 构造函数

### new

```dart
HeroController({CreateRectTween? createRectTween})
```

Creates a hero controller with the given [RectTween] constructor if any.

The [createRectTween] argument is optional. If null, the controller uses a linear [Tween<Rect>].

## 实例属性

### createRectTween
Used to create [RectTween]s that interpolate the position of heroes in flight.

If null, the controller uses a linear [RectTween].

## 实例方法

### dispose

```dart
void dispose()
```

Releases resources.

