---
title: RenderCustomSingleChildLayoutBox
slug: RenderCustomSingleChildLayoutBox-class
---

将其单个子组件的布局委托给一个委托对象（delegate）。

该委托对象可以确定子组件的布局约束，并决定子组件的放置位置。该委托对象也可以确定父级的尺寸，但父级的尺寸不能依赖于子组件的尺寸。

## 构造函数

### new

```dart
RenderCustomSingleChildLayoutBox({
  RenderBox? child,
  required SingleChildLayoutDelegate delegate,
})
```

创建一个将布局委托给委托对象的渲染盒（render box）。

[delegate] 参数不能为 null。

## 实例属性

### delegate

无设置器（setter）
控制此对象布局的委托对象。
