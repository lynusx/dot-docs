---
title: TweenVisitor
slug: TweenVisitor-typedef
---

```dart
typedef TweenVisitor<T extends Object> =
    Tween<T>? Function(
      Tween<T>? tween,
      T targetValue,
      TweenConstructor<T> constructor,
    )
```

传给 [ImplicitlyAnimatedWidgetState.forEachTween] 的回调函数的签名。

{@template flutter.widgets.TweenVisitor.arguments}
`tween` 参数应包含当前的 tween 值。当 state 首次初始化时，这个值最初会是 null。

`targetValue` 参数应包含 state 正在动画过渡到的目标值。例如，如果 state 正在对其组件的透明度值执行动画，那么这个参数就应包含该组件当前的透明度值。

`constructor` 参数应包含一个函数，该函数接受一个值（组件正在执行动画的那个值），并返回一个从该值开始的 tween。

{@endtemplate}

`forEachTween()` 应将其 tween 值更新为该 visitor 的返回值。

`<T>` 参数指定了正在执行动画的值的类型。
