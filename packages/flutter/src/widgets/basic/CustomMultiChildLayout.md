---
title: CustomMultiChildLayout
slug: CustomMultiChildLayout-class
---

一个使用委托来调整多个子组件大小和位置的组件。

该委托可以确定每个子组件的布局约束，并决定每个子组件的定位。委托还可以确定父组件的大小，但父组件的大小不能依赖于子组件的大小。

当多个组件的大小和定位之间存在复杂关系时，[CustomMultiChildLayout] 就很合适。如果只需控制单个子组件的布局，[CustomSingleChildLayout] 更合适。对于简单场景，比如将一个组件对齐到某一条边，[Stack] 组件更合适。

每个子组件都必须用 [LayoutId] 组件包裹，以便委托识别该组件。

{@tool dartpad}
本示例展示了如何使用 [CustomMultiChildLayout] 组件，以带有一定重叠的层叠方式，从起点到终点依次布局多个彩色色块。

它会响应 [Directionality] 的变化，重新布局其子组件。

** See code in examples/api/lib/widgets/basic/custom_multi_child_layout.0.dart **
{@end-tool}

另请参阅：

- [MultiChildLayoutDelegate]，了解如何控制子组件布局的细节。
- [CustomSingleChildLayout]，它使用一个委托来控制单个子组件的布局。
- [Stack]，它相对于容器的边缘排列子组件。
- [Flow]，它使用变换矩阵在绘制时控制其子组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const CustomMultiChildLayout({
  Key? key,
  required MultiChildLayoutDelegate delegate,
  List<Widget> children,
})
```

创建一个自定义多子组件布局。

## 实例属性

### delegate

控制子组件布局的委托。
