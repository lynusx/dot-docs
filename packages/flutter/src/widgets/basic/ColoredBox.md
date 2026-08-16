---
title: ColoredBox
slug: ColoredBox-class
---

一个用指定的 [Color] 绘制其区域、然后在该颜色之上绘制其子组件的组件。

## 构造函数

### new

```dart
const ColoredBox({
  required Color color,
  bool isAntiAlias = true,
  Widget? child,
  Key? key,
})
```

创建一个用指定的 [Color] 绘制其区域的组件。

## 实例属性

### color

用于绘制背景区域的颜色。

### isAntiAlias

{@template flutter.widgets.ColoredBox.isAntiAlias}
绘制盒子时是否应用抗锯齿。

默认为 `true`。

当为 `true` 时，绘制出的盒子边缘会很平滑。这一点对动画和变换（例如旋转或缩放）尤为重要，因为在这些情况下组件的边缘可能无法与物理像素网格完美对齐。抗锯齿能够实现亚像素渲染，从而避免运动过程中出现"锯齿"外观，确保过渡在视觉上平滑自然。

在多个 `ColoredBox` 组件彼此相邻放置、以构成一个更大的无缝纯色区域这类特定场景下，可将该属性设为 `false`。启用抗锯齿（`true`）时，由于各个盒子边缘存在半透明像素，盒子之间可能会出现细微的接缝或缝隙。禁用抗锯齿可以确保这些盒子完美对齐，不出现此类视觉瑕疵。

另请参阅：

- [Paint.isAntiAlias]，该属性所控制的底层属性。
  {@endtemplate}
