---
title: RenderFractionalTranslation
slug: RenderFractionalTranslation-class
---

在绘制其子组件之前应用一次平移变换。

平移量以 [Offset] 表示，并按子组件的尺寸进行缩放。例如，`dx` 为 0.25 的 [Offset] 会产生相当于子组件宽度四分之一的水平平移。

即使内容因偏移而溢出，命中测试也只会在 [RenderFractionalTranslation] 的边界内被检测到。

## 构造函数

### new

```dart
RenderFractionalTranslation({
  required Offset translation,
  bool transformHitTests = true,
  RenderBox? child,
})
```

创建一个平移其子组件绘制内容的渲染对象。

## 实例属性

### transformHitTests

设为 true 时，命中测试会根据子组件绘制时的位置进行；设为 false 时，命中测试会忽略该变换。

无论此属性的值如何，applyPaintTransform()（以及因此依赖它的 localToGlobal() 和 globalToLocal()）始终会遵循该变换。

### translation

无设置器
应用于子组件的平移量，按子组件的尺寸进行缩放。

例如，`dx` 为 0.25 的 [Offset] 会产生相当于子组件宽度四分之一的水平平移。
