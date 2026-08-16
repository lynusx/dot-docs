---
title: ConstrainedBox
slug: ConstrainedBox-class
---

一个为其子组件施加额外约束的组件。

例如，如果你希望 [child] 拥有 50.0 个逻辑像素的最小高度，可以将 `const BoxConstraints(minHeight: 50.0)` 作为 [constraints]。

{@youtube 560 315 https://www.youtube.com/watch?v=o2KveVr7adg}

{@tool snippet}

以下代码片段通过应用 [BoxConstraints.expand] 约束，让子组件（一个包含一些 [Text] 的 [Card]）填满父组件：

```dart
ConstrainedBox(
  constraints: const BoxConstraints.expand(),
  child: const Card(child: Text('Hello World!')),
)
```

{@end-tool}

使用 [SizedBox.expand] 组件也可以得到相同的效果。

另请参阅：

- [BoxConstraints]，描述约束的类。
- [UnconstrainedBox]，一个尝试让其子组件在不受约束的情况下绘制的容器。
- [SizedBox]，它让你可以通过显式指定高度或宽度来指定紧约束。
- [FractionallySizedBox]，它根据自身大小的一个比例来调整子组件的大小，并根据 [Alignment] 值定位子组件。
- [AspectRatio]，一个试图在父组件的约束内、同时将子组件调整为特定宽高比的组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
ConstrainedBox({
  Key? key,
  required BoxConstraints constraints,
  Widget? child,
})
```

创建一个为其子组件施加额外约束的组件。

## 实例属性

### constraints

为子组件施加的额外约束。
