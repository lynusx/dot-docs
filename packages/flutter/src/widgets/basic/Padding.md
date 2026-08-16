---
title: Padding
slug: Padding-class
---

一个按给定内边距（padding）内缩其子组件的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=oD5RtLhhubg}

在向子组件传递布局约束时，padding 会按给定的内边距缩小该约束，从而使子组件以更小的尺寸进行布局。然后，padding 会将自身尺寸调整为子组件尺寸再加上内边距，从而在子组件周围有效地创建出空白空间。

{@tool snippet}

以下代码片段在一个 [Card] 内创建了一段 "Hello World!" 的 [Text]，四周各内缩十六像素。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/padding.png)

```dart
const Card(
  child: Padding(
    padding: EdgeInsets.all(16.0),
    child: Text('Hello World!'),
  ),
)
```

{@end-tool}

## 设计讨论

### 为什么使用 [Padding] 组件，而不是带 [Container.padding] 属性的 [Container]？

这两者其实没有任何区别。如果你提供了 [Container.padding] 参数，[Container] 会为你构建一个 [Padding] 组件。

[Container] 并不直接实现自己的属性。相反，[Container] 是将若干个更简单的组件组合成一个便捷的整体包。例如，[Container.padding] 属性会让容器构建一个 [Padding] 组件，而 [Container.decoration] 属性会让容器构建一个 [DecoratedBox] 组件。如果你觉得 [Container] 用起来方便，尽管使用它。如果不是，也完全可以按满足你需求的任意组合方式来构建这些更简单的组件。

事实上，Flutter 中的大多数组件都是由其他更简单的组件组合而成的。组合而非继承，是构建组件的主要机制。

另请参阅：

- [EdgeInsets]，用于描述内边距尺寸的类。
- [AnimatedPadding]，它会在给定时长内为 [padding] 的变化添加动画效果。
- [SliverPadding]，该组件对应的 sliver 版本。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Padding({Key? key, required EdgeInsetsGeometry padding, Widget? child})
```

创建一个内缩其子组件的组件。

## 实例属性

### padding

用于内缩子组件的空间量。
