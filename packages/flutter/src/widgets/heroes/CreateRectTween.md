---
title: CreateRectTween
slug: CreateRectTween-typedef
---

```dart
typedef CreateRectTween = Tween<Rect?> Function(Rect? begin, Rect? end)
```

接受两个 [Rect] 实例并返回一个在二者之间过渡的 [RectTween] 的函数签名。

这通常与 [HeroController] 搭配使用，为 [Hero] 位置提供一个比线性移动更美观的动画效果。例如参见 [MaterialRectArcTween]。
