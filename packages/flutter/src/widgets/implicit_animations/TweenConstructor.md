---
title: TweenConstructor
slug: TweenConstructor-typedef
---

```dart
typedef TweenConstructor<T extends Object> = Tween<T> Function(T targetValue)
```

[Tween] 工厂函数的签名。

这是 [TweenVisitor] 参数之一的类型，[TweenVisitor] 是 [AnimatedWidgetBaseState.forEachTween] 所使用的签名。

此函数的实例应接受一个值，并返回一个从该值开始的 tween。
