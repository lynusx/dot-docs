---
title: RenderLimitedBox
slug: RenderLimitedBox-class
---

若子组件的 [BoxConstraints.maxWidth] 和 [BoxConstraints.maxHeight] 原本不受约束，则对其加以限制。

这样做的效果是，在无边界环境中为子组件提供一个自然尺寸。例如，为一个通常会尽可能扩大自身的组件提供 [maxHeight]，该组件通常会调整自身尺寸以适配其父组件，但当它被放置在垂直列表中时，就会采用给定的高度。

这在组合一些通常会尝试匹配父组件尺寸的组件时很有用，可以让它们在列表（无边界环境）中表现得更合理。

## 构造函数

### new

```dart
RenderLimitedBox({
  RenderBox? child,
  double maxWidth = double.infinity,
  double maxHeight = double.infinity,
})
```

创建一个渲染盒，若子组件原本不受约束，则对其施加最大宽度或最大高度限制。

[maxWidth] 和 [maxHeight] 参数不能为 null，且必须是非负数。

## 实例属性

### maxHeight

无设置器
当传入的 maxHeight 约束为无穷大时，用作 maxHeight 的值。

### maxWidth

无设置器
当传入的 maxWidth 约束为无穷大时，用作 maxWidth 的值。
