---
title: LimitedBox
slug: LimitedBox-class
---

一个只在不受约束时才限制自身大小的盒子。

如果该组件的最大宽度不受约束，那么其子组件的宽度会被限制为 [maxWidth]。类似地，如果该组件的最大高度不受约束，那么其子组件的高度会被限制为 [maxHeight]。

这样做的效果是，在无界的环境中给子组件一个自然的尺寸。例如，通过为一个通常会尽可能大的组件提供一个 [maxHeight]，该组件通常会调整自身以适应父组件，但当它被放置在一个垂直列表中时，就会取给定的高度。

在组合那些通常会试图匹配父组件大小的组件时，这个类很有用，可以让它们在（无界的）列表中表现得更合理。

{@youtube 560 315 https://www.youtube.com/watch?v=uVki2CIzBTs}

另请参阅：

- [ConstrainedBox]，它在所有情况下都会施加约束，而不仅仅是在传入约束无界时。
- [SizedBox]，它让你可以通过显式指定高度或宽度来指定紧约束。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const LimitedBox({
  Key? key,
  double maxWidth = double.infinity,
  double maxHeight = double.infinity,
  Widget? child,
})
```

创建一个只在不受约束时才限制自身大小的盒子。

[maxWidth] 和 [maxHeight] 参数不能为负数。

## 实例属性

### maxHeight

在没有 [BoxConstraints.maxHeight] 约束时应用的最大高度限制。

### maxWidth

在没有 [BoxConstraints.maxWidth] 约束时应用的最大宽度限制。
