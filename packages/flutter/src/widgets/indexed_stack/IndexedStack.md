---
title: IndexedStack
slug: IndexedStack-class
---

从子组件列表中只显示单个子组件的 [Stack]。

所显示的子组件是给定 [index] 所对应的那一个。此堆栈的尺寸始终与最大的子组件一致。

如果该值为 null，则不显示任何内容。

{@youtube 560 315 https://www.youtube.com/watch?v=_O0PPD1Xfbk}

{@tool dartpad}
此示例展示了如何使用 [IndexedStack] 组件从一系列卡片中每次布局显示一张卡片，同时各自保留其状态。

** See code in examples/api/lib/widgets/basic/indexed_stack.0.dart **
{@end-tool}

另请参阅：

- [Stack]，其中有关于堆栈的更多细节。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const IndexedStack({
  Key? key,
  AlignmentGeometry alignment = AlignmentDirectional.topStart,
  TextDirection? textDirection,
  Clip clipBehavior = Clip.hardEdge,
  StackFit sizing = StackFit.loose,
  int? index = 0,
  List<Widget> children = const <Widget>[],
})
```

创建一个只绘制单个子组件的 [Stack] 组件。

## 实例属性

### alignment

如何在堆栈中对齐未定位和部分定位的子组件。

默认值为 [AlignmentDirectional.topStart]。

更多信息参见 [Stack.alignment]。

### children

堆栈的子组件。

只有索引为 [index] 的子组件会被显示。

更多信息参见 [Stack.children]。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### index

要显示的子组件的索引。

如果为 null，则不会显示任何子组件。

### sizing

如何为堆栈中未定位的子组件设置尺寸。

默认值为 [StackFit.loose]。

更多信息参见 [Stack.fit]。

### textDirection

用于解析 [alignment] 的文本方向。

默认值为环境中的 [Directionality]。
