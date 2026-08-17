---
title: RenderCustomMultiChildLayoutBox
slug: RenderCustomMultiChildLayoutBox-class
---

将多个子组件的布局交由一个委托来处理。

该委托可以确定每个子组件的布局约束，也可以决定每个子组件的位置。该委托还可以确定父级的大小，但父级的大小不能依赖于子组件的大小。

## 构造函数

### new

```dart
RenderCustomMultiChildLayoutBox({
  List<RenderBox>? children,
  required MultiChildLayoutDelegate delegate,
})
```

创建一个自定义多个子组件布局的渲染对象。

## 实例属性

### delegate

无 setter
控制子组件布局的委托。
