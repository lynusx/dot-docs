---
title: RenderListWheelViewport
slug: RenderListWheelViewport-class
---

在此视口内，将一个更大的连续对象集合渲染到一个轮子（wheel）上。

接收一组尺寸固定、可滚动的 [RenderBox]，并沿垂直滚动轴从上到下依次渲染它们。

它从主轴中心的第一个可滚动条目开始，到主轴中心的最后一个可滚动条目结束。这与典型列表不同：典型列表以主轴起始位置的第一个可滚动条目开始，以主轴末端的最后一个可滚动条目结束。

它不是在一个平面上渲染其子组件，而是将每个子组件视为拆分到各自的独立平面上，且该平面垂直固定在一个沿滚动轴旋转的圆柱体上。

此类工作于 3 个坐标系中：

1. **可滚动布局坐标系**。此坐标系用于与 [ViewportOffset] 通信，描述子组件相对于可滚动列表起点 (0.0, 0.0) 的抽象偏移量。

该列表可从第一个子条目的起始位置滚动到最后一个子条目的起始位置。

子组件的布局坐标不会随视口滚动而改变。

2. **未变换平面的视口绘制坐标系**。子组件不会在此坐标系中绘制。它是转换到下一个圆柱坐标系之前使用的一个抽象中间坐标系。

此坐标系是 **可滚动布局坐标系** 按滚动偏移量平移后的结果，使得 (0.0, 0.0) 位于视口的左上角。

由于视口是以可滚动列表的滚动偏移量为中心，而不是从滚动偏移量处开始，因此可绘制的子组件会分布在滚动偏移量前后各约 1/2 个视口长度的范围内，而不是滚动偏移量之后约 1 个视口长度的范围内。

子组件在视口中的可见性判定是在此坐标系中进行的，与圆柱体的属性（如 [diameterRatio] 或 [perspective]）无关。换句话说，如果视口中有足够多的子组件，一个 100px 长的视口将始终绘制 10 到 11 个可见的 10px 子组件。

3. **变换后的圆柱空间视口绘制坐标系**。坐标系 2 中子组件的位置会被转换为圆柱投影矩阵，而不再是相对于滚动偏移量的笛卡尔偏移。

子组件正是在此坐标系中被绘制的。

轮子的尺寸以及最大和最小可见角度均由 [diameterRatio] 控制。在 **未变换平面的视口绘制坐标系** 的视口中可见的子组件，只要其角度介于 -pi/2 和 pi/2 之间，就会在通过视口主轴长度与直径为 [diameterRatio] 倍长的圆柱体相交所确定的最大和最小角度之间径向均匀排列。

例如，如果 [diameterRatio] 为 2.0，并且此 [RenderListWheelViewport] 在主轴方向上为 100.0px，那么直径就是 200.0。子组件会在该圆柱体的 -arcsin(1/2) 到 arcsin(1/2) 角度范围内均匀排列。

圆柱体 0 度的一侧始终位于 [RenderListWheelViewport] 的中心。从 **未变换平面的视口绘制坐标系** 进行的变换也保证了：位于该平面中心的子组件基本不会被变换，而其上下两侧的子组件则随角度增大而变换程度增加。

## 构造函数

### new

```dart
RenderListWheelViewport({
  required ListWheelChildManager childManager,
  required ViewportOffset offset,
  double diameterRatio = defaultDiameterRatio,
  double perspective = defaultPerspective,
  double offAxisFraction = 0,
  bool useMagnifier = false,
  double magnification = 1,
  double overAndUnderCenterOpacity = 1,
  required double itemExtent,
  double squeeze = 1,
  bool renderChildrenOutsideViewport = false,
  Clip clipBehavior = Clip.none,
  List<RenderBox>? children,
})
```

创建一个 [RenderListWheelViewport]，将子组件渲染在一个轮子上。

可选参数均有合理的默认值。

## 静态属性

### clipBehaviorAndRenderChildrenOutsideViewportConflict

当 [clipBehavior] 和 [renderChildrenOutsideViewport] 被设置为互相冲突的取值时显示的错误消息。

### defaultDiameterRatio

[diameterRatio] 的一个任意但美观合理的默认值。

### defaultPerspective

[perspective] 的一个任意但美观合理的默认值。

### diameterRatioZeroMessage

当提供的 [diameterRatio] 为零时显示的错误消息。

### perspectiveTooHighMessage

当 [perspective] 值过高时显示的错误消息。

## 实例属性

### childManager

管理此对象子组件的委托。

此委托必须维护 [ListWheelParentData.index] 值。

### clipBehavior

无设置器
{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### diameterRatio

无设置器
{@template flutter.rendering.RenderListWheelViewport.diameterRatio}
圆柱体直径与视口在主轴方向尺寸之间的比值。

值为 1 表示圆柱体的直径与视口的尺寸相同。

小于 1 的值表示圆柱体边缘处的条目完全包含在视口内。

大于 1 的值表示与圆柱体中心夹角小于 ±[math.pi] / 2 的部分是可见的。

无论 [diameterRatio] 取值如何，视口中可见的子组件数量都相同。可见的子组件数量取决于视口沿主轴方向的长度除以子组件的 [itemExtent]。随后，子组件会在直到 ±[math.pi] / 2 的可见角度范围内均匀分布。

正如无法把一张纸拉伸覆盖住一个直径与纸张长度相同的圆柱体表面的一半那样，选择比 [math.pi] 更小的 [diameterRatio] 会在子组件之间留下相同的间隙。

默认为一个任意但美观合理的数值 2.0。

必须为正数。
{@endtemplate}

### itemExtent

无设置器
{@template flutter.rendering.RenderListWheelViewport.itemExtent}
子组件在主轴方向上的尺寸。子组件 [RenderBox] 会得到这个精确尺寸的 [BoxConstraints]。

必须为正数。
{@endtemplate}

### magnification

无设置器
{@template flutter.rendering.RenderListWheelViewport.magnification}
放大镜（如果使用）的放大倍率。

默认值为 1.0，不会改变任何效果。如果该值 > 1.0，中心条目会按该倍率放大，并且会以平面（而非圆柱体）方式渲染，与列表中其余部分不同。如果 magnification < 1.0，该条目会被缩小。

必须为正数。
{@endtemplate}

### offAxisFraction

无设置器
{@template flutter.rendering.RenderListWheelViewport.offAxisFraction}
轮子在水平方向上偏离中心的程度，以其宽度的一个比例表示。此属性可产生一种视觉效果，就像从侧面观察一个垂直的轮子，其消失点在边缘向一侧弯曲，而不是正对着轮子观看。

此值表示轮子中心与轮子边缘处垂直消失线之间的水平距离，以轮子宽度的一个比例表示。

值为 `0.0` 表示正对轮子观看，其消失线穿过轮子中心。负值表示将轮子向观察者的左侧移动，因此边缘向右弯曲。正值表示将轮子向观察者的右侧移动，因此边缘向左弯曲。

此视觉效果会使轮子的边缘发生弯曲，而不是移动中心位置。因此值为 `0.5` 意味着边缘的消失线将触及轮子尺寸的左边缘。

默认为 `0.0`，表示正对轮子观看。如果此值离 `[-0.5, 0.5]` 范围太远，视觉效果可能不美观。
{@endtemplate}

### offset

无设置器
与此视口关联的 ViewportOffset 对象，描述其内容中当前可见的部分。

[ViewportOffset.pixels] 值决定了视口用于选择显示哪部分内容的滚动偏移量。随着用户滚动视口，此值会发生变化，进而改变所显示的内容。

### overAndUnderCenterOpacity

无设置器
{@template flutter.rendering.RenderListWheelViewport.overAndUnderCenterOpacity}
应用于放大镜上方和下方轮子部分的不透明度值。

默认值为 1.0，不会改变任何效果。

必须大于或等于 0，且小于或等于 1。
{@endtemplate}

### perspective

无设置器
{@template flutter.rendering.RenderListWheelViewport.perspective}
圆柱投影的透视强度。

一个介于 0 和 0.01 之间的数值，其中 0 表示从无限远处以无限小的视野观察圆柱体，1 表示从无限近处以无限大的视野观察圆柱体（这种情况无法渲染）。

默认为一个任意但美观合理的数值 0.003。数值越大，消失点越近；数值越小，消失点越远。

必须为正数。
{@endtemplate}

### renderChildrenOutsideViewport

无设置器
{@template flutter.rendering.RenderListWheelViewport.renderChildrenOutsideViewport}
是否只绘制视口内的子组件。

如果为 false，则每个子组件都会被绘制。不过 [Scrollable] 的尺寸仍与视口相同，也只在视口内检测手势。

默认为 false。如果 [clipBehavior] 不是 [Clip.none]，则此值不能为 true，因为视口之外的子组件会被裁剪，因此也就无法渲染视口之外的子组件。
{@endtemplate}

### squeeze

无设置器
{@template flutter.rendering.RenderListWheelViewport.squeeze}
轮子上子组件的角度紧凑程度。

此值表示轮子上的子组件数量与同等尺寸的平面列表（假设 [diameterRatio] 为 1）中能容纳的子组件数量之比。

例如，如果此 RenderListWheelViewport 高度为 100px，[itemExtent] 为 20px，那么同等尺寸的平面列表能容纳 5 个条目。如果 [squeeze] 为 1，此 RenderListWheelViewport 中也会显示 5 个条目。如果 [squeeze] 为 2，此 RenderListWheelViewport 中会显示 10 个条目。

更改此值会改变轮子内构建和显示的子组件数量。

必须为正数。
{@endtemplate}

默认为 1。

### useMagnifier

无设置器
{@template flutter.rendering.RenderListWheelViewport.useMagnifier}
是否为轮子的中心条目使用放大镜效果。
{@endtemplate}

## 实例方法

### indexOf

```dart
int indexOf(RenderBox child)
```

通过查看子组件的 [parentData] 来获取其索引。

此方法依赖于 [childManager] 对 [ListWheelParentData.index] 的维护。

### indexToScrollOffset

```dart
double indexToScrollOffset(int index)
```

返回给定索引处子组件的滚动偏移量。

### performLayout

```dart
void performLayout()
```

重写
根据 [childManager] 提供子组件的方式执行布局。

根据当前滚动偏移量，可以计算出视口中可见的最小索引和最大索引。通过直接查看当前子组件列表，也可以获取当前活跃子组件的索引范围。此函数必须调整当前索引范围以匹配目标索引范围：移除不再可见的子组件，并创建那些可见但尚未由 [childManager] 提供的子组件。

### scrollOffsetToIndex

```dart
int scrollOffsetToIndex(double scrollOffset)
```

返回给定偏移量处子组件的索引。
