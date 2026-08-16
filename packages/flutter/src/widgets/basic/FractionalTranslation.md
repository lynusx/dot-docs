---
title: FractionalTranslation
slug: FractionalTranslation-class
---

在绘制其子组件之前应用一个平移变换。

该平移量以一个相对于子组件大小缩放的 [Offset] 表示。例如，`dx` 为 0.25 的 [Offset] 会产生一个相当于子组件宽度四分之一的水平平移。

即使内容因偏移而溢出，命中测试也只会在 [FractionalTranslation] 的边界内被检测到。

另请参阅：

- [Transform]，它会在绘制时为其子组件应用任意的变换。
- [Transform.translate]，它应用的是绝对偏移量的平移变换，而不是相对于子组件缩放的偏移量。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const FractionalTranslation({
  Key? key,
  required Offset translation,
  bool transformHitTests = true,
  Widget? child,
})
```

创建一个平移其子组件绘制内容的组件。

## 实例属性

### transformHitTests

执行命中测试时是否应用该平移。

### translation

应用于子组件的平移量，以相对于子组件大小缩放的方式表示。

例如，`dx` 为 0.25 的 [Offset] 会产生一个相当于子组件宽度四分之一的水平平移。
