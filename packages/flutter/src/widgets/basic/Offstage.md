---
title: Offstage
slug: Offstage-class
---

一个将子组件像在组件树中一样进行布局、但不绘制任何内容、不让子组件参与命中测试、也不在父组件中占用任何空间的组件。

被隐藏（offstage）的子组件仍然是活跃的：它们可以获得焦点，也可以接收键盘输入。

不管动画最终是否可见，隐藏的子组件中的动画都会继续运行，因此仍会消耗电量和 CPU 时间。

[Offstage] 可用于在（尚未）将某个组件呈现到屏幕上之前测量其尺寸。要在某个组件暂不需要时将其从视图中隐藏，优先考虑将该组件彻底从组件树中移除，而不是让它保留在 [Offstage] 子树中。

{@tool dartpad}
本示例展示了当 `_offstage` 成员字段为 false 时显示一个 [FlutterLogo] 组件，为 true 时则将其隐藏、且不在父组件中占用任何空间。处于隐藏状态时，这个应用会显示一个按钮，用于获取 logo 的尺寸，该尺寸会显示在一个 [SnackBar] 中。

** See code in examples/api/lib/widgets/basic/offstage.0.dart **
{@end-tool}

另请参阅：

- [Visibility]，它能更高效地隐藏子组件（虽然效果不如这个组件精细）。
- [TickerMode]，可用于禁用某个子树中的动画。
- [SliverOffstage]，该组件的 sliver 版本。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Offstage({Key? key, bool offstage = true, Widget? child})
```

创建一个在视觉上隐藏其子组件的组件。

## 实例属性

### offstage

子组件是否对组件树的其余部分隐藏。

如果为 true，子组件会像在组件树中一样进行布局，但不绘制任何内容，不让其参与命中测试，也不在父组件中占用任何空间。

被隐藏的子组件仍然是活跃的：它们可以获得焦点，也可以接收键盘输入。

不管动画最终是否可见，隐藏的子组件中的动画都会继续运行，因此仍会消耗电量和 CPU 时间。

如果为 false，子组件会像往常一样被包含在组件树中。
