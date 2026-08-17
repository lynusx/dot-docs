---
title: RenderStack
slug: RenderStack-class
---

实现层叠布局算法。

在层叠布局中，子组件按照它们在子组件列表中出现的顺序层层叠放。首先，非定位子组件（即 top、right、bottom、left 均为 null 的子组件）被布局，并初始放置在层叠布局的左上角。然后层叠布局的尺寸会调整为恰好容纳所有非定位子组件。如果没有非定位子组件，层叠布局会尽可能占满可用空间。

非定位子组件的最终位置由 alignment 参数决定。每个非定位子组件的左边距为层叠布局宽度与该子组件宽度之差，乘以 (alignment.x + 1.0) / 2.0。每个非定位子组件的顶边距同样由层叠布局的高度、该子组件的高度和 `alignment.y` 计算得出。

因此，如果 alignment 的 x 和 y 属性均为 -1.0，非定位子组件会停留在左上角（即起始端顶部）。如果 alignment 的 x 和 y 属性均为 0.0，非定位子组件会在层叠布局中居中。

接下来，定位子组件会被布局。如果某个子组件的 top 和 bottom 值均非 null，则该子组件会被赋予一个固定高度，即层叠布局的高度减去 top 与 bottom 值之和。类似地，如果该子组件的 right 和 left 值均非 null，则该子组件会被赋予一个由层叠布局宽度推导出的固定宽度。否则，该子组件在未固定的维度上会得到无边界约束。

子组件完成布局后，层叠布局会根据其 [StackParentData] 中的 top、right、bottom、left 属性来定位该子组件。例如，如果 bottom 值为 10.0，该子组件的底边会从层叠布局的底边向内缩进 10.0 像素。如果子组件超出层叠布局的边界，层叠布局会将该子组件的绘制内容裁剪到自身边界内。

另请参阅：

- [RenderFlow]

## 构造函数

### new

```dart
RenderStack({
  List<RenderBox>? children,
  AlignmentGeometry alignment = AlignmentDirectional.topStart,
  TextDirection? textDirection,
  StackFit fit = StackFit.loose,
  Clip clipBehavior = Clip.hardEdge,
})
```

创建一个层叠布局渲染对象。

默认情况下，层叠布局中的非定位子组件按其左上角对齐。

## 静态方法

### getIntrinsicDimension

```dart
double getIntrinsicDimension(
  RenderBox? firstChild,
  double Function(RenderBox child) mainChildSizeGetter,
)
```

用于计算 Stack 固有尺寸指标的辅助函数。

### layoutPositionedChild

```dart
bool layoutPositionedChild(
  RenderBox child,
  StackParentData childParentData,
  Size size,
  Alignment alignment,
)
```

在尺寸为 `size` 的 Stack 内，根据 `alignment` 布局定位子组件 `child`。

当该子组件出现视觉溢出时返回 true。

## 实例属性

### alignment

无 setter
层叠布局中非定位或部分定位子组件的对齐方式。

非定位子组件之间会相对彼此放置，使得由 [alignment] 确定的各点重合。例如，如果 [alignment] 为 [Alignment.topLeft]，则每个非定位子组件的左上角都会位于相同的全局坐标处。

部分定位子组件，即那些没有在某一轴上指定对齐方式的子组件（例如既未设置 `top` 也未设置 `bottom`），会使用 alignment 来确定它们在该未指定轴上的位置。

如果此属性被设置为 [AlignmentDirectional] 对象，则 [textDirection] 不能为 null。

### clipBehavior

无 setter
{@macro flutter.material.Material.clipBehavior}

层叠布局只会裁剪几何上溢出自身的子组件。绘制内容超出自身边界的子组件（例如带阴影的盒子）不会被裁剪，无论此属性的值如何。同样，如果某个子组件自身的后代溢出了层叠布局，该子组件也不会被裁剪，因为只考虑层叠布局直接子组件的几何范围。

要裁剪几何上未溢出层叠布局的子组件，可考虑使用 [RenderClipRect] 渲染对象。

默认值为 [Clip.hardEdge]。

### fit

无 setter
层叠布局中非定位子组件的尺寸调整方式。

从父级传递给 [RenderStack] 的约束，要么会被放宽（[StackFit.loose]），要么会被收紧到其允许的最大尺寸（[StackFit.expand]）。

### textDirection

无 setter
用于解析 [alignment] 的文本方向。

可以将其改为 null，但前提是 [alignment] 已经改为不依赖方向的值。

## 实例方法

### paintStack

```dart
void paintStack(PaintingContext context, Offset offset)
```

在子类中重写，以自定义层叠布局的绘制方式。

默认情况下，层叠布局使用 [defaultPaint]。此函数在可能应用了裁剪以约束视觉溢出之后，由 [paint] 调用。
