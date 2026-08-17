---
title: RenderIndexedStack
slug: RenderIndexedStack-class
---

实现与 RenderStack 相同的布局算法，但只绘制由索引指定的子组件。

尽管只显示一个子组件，此布局算法的开销仍与普通的层叠布局一样为 O(N)。

## 构造函数

### new

```dart
RenderIndexedStack({
  List<RenderBox>? children,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
  StackFit fit,
  Clip clipBehavior,
  int? index = 0,
})
```

创建一个只绘制单个子组件的层叠布局渲染对象。

如果 [index] 参数为 null，则不显示任何内容。

## 实例属性

### index

无 setter
要显示的子组件的索引；如果不显示任何内容，则为 null。
