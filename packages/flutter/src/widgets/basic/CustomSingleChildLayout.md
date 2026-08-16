---
title: CustomSingleChildLayout
slug: CustomSingleChildLayout-class
---

一个将其单个子组件的布局委托出去的组件。

该委托可以确定子组件的布局约束，并决定子组件的定位。委托还可以确定父组件的大小，但父组件的大小不能依赖于子组件的大小。

另请参阅：

- [SingleChildLayoutDelegate]，控制子组件布局的类。
- [Align]，它根据子组件的大小调整自身大小，并根据 [Alignment] 值定位子组件。
- [FractionallySizedBox]，它根据自身大小的一个比例来调整子组件的大小，并根据 [Alignment] 值定位子组件。
- [CustomMultiChildLayout]，它使用一个委托来定位多个子组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const CustomSingleChildLayout({
  Key? key,
  required SingleChildLayoutDelegate delegate,
  Widget? child,
})
```

创建一个自定义单子组件布局。

## 实例属性

### delegate

控制子组件布局的委托。
