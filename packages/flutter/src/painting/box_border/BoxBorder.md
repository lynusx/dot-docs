---
title: BoxBorder
slug: BoxBorder-class
---

盒子边框（box border）的基类，可绘制为矩形、圆形或圆角矩形。

[Border] 和 [BorderDirectional] 继承自此类，分别使用不同的约定来指定四条边，从而提供四边边框的具体实现。

此类相较于 [ShapeBorder] 引入的唯一 API 差异，是其 [paint] 方法接受额外的参数。

另请参阅：

- [BorderSide]，用于描述盒子的每条边。
- [RoundedRectangleBorder]，另一种描述盒子边框的方式。
- [CircleBorder]，另一种描述圆形边框的方式。
- [BoxDecoration]，使用 [BoxBorder] 描述其边框。

## 构造函数

### new

```dart
const BoxBorder()
```

抽象的 const 构造函数。此构造函数使子类得以提供 const 构造函数，从而可在 const 表达式中使用。

### all

```dart
BoxBorder.all({
  Color color,
  double width,
  BorderStyle style,
  double strokeAlign,
})
```

一个统一的 [Border]，所有边的颜色和宽度都相同。

各边默认是黑色实线边框，宽度为 1 个逻辑像素。

### fromBorderSide

```dart
const BoxBorder.fromBorderSide(BorderSide side)
```

创建一个所有边都相同的 [Border]。

### fromLTRB

```dart
BoxBorder.fromLTRB({
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
})
```

创建一个 [Border]。

边框的所有边默认均为 [BorderSide.none]。

### fromSTEB

```dart
BoxBorder.fromSTEB({
  BorderSide top = BorderSide.none,
  BorderSide start = BorderSide.none,
  BorderSide end = BorderSide.none,
  BorderSide bottom = BorderSide.none,
})
```

创建一个 [BorderDirectional]。

[start] 和 [end] 边代表水平方向的两边：start 边位于阅读方向的前缘，end 边位于后缘。它们会在 [paint] 过程中被解析。

边框的所有边默认均为 [BorderSide.none]。

### symmetric

```dart
const BoxBorder.symmetric({BorderSide vertical, BorderSide horizontal})
```

创建一个垂直和水平方向对称的 [Border]。

`vertical` 参数应用于 [left] 和 [right] 边，`horizontal` 参数应用于 [top] 和 [bottom] 边。

所有参数默认均为 [BorderSide.none]。

## 静态方法

### lerp

```dart
BoxBorder? lerp(BoxBorder? a, BoxBorder? b, double t)
```

在两个边框之间进行线性插值。

如果某个边框为 null，则将其视为拥有四条 [BorderSide.none] 边。

此方法支持在 [Border] 和 [BorderDirectional] 对象之间进行插值。如果两个对象类型不同，且它们的一条或两条侧边（即非上下两边的那两条边）均不是 [BorderSide.none]，则会先在动画的前半段将 `a` 的侧边逐渐减少为 [BorderSide.none]，再在动画的后半段将 `b` 的侧边从 [BorderSide.none] 逐渐引入，以此完成侧边的插值。

其他 [BoxBorder] 子类可以通过重写 [lerpFrom] 或 [lerpTo] 方法（使其返回一个 [BoxBorder]）来支持此方法。如果两个边框都无法对另一个进行插值，则在 `t=0.5` 之前返回 `a`，在 `t=0.5` 之后返回 `b`。

{@macro dart.ui.shadow.lerp}

### paintNonUniformBorder

```dart
void paintNonUniformBorder(
  Canvas canvas,
  Rect rect, {
  required BorderRadius? borderRadius,
  required TextDirection? textDirection,
  BoxShape shape = BoxShape.rectangle,
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
  required Color color,
})
```

在任意 borderRadius 下，使用单一颜色绘制一个各边宽度、样式和 strokeAlign 均可不同的 Border。

另请参阅：

- [paintBorder]，支持多种颜色，但不支持 borderRadius。
- [paint]，调用此方法。

## 实例属性

### bottom

无 setter
此边框的下边。

### isUniform

无 setter
边框的四条边是否完全相同。统一边框通常绘制效率更高。

根据定义，统一边框不依赖文本方向，因此即使当前是 [BorderDirectional]，也可以表示为 [Border]。统一边框同样也可以表示为 [RoundedRectangleBorder]。

### top

无 setter
此边框的上边。

此 getter 在 [Border] 和 [BorderDirectional] 上均可用。如果 [isUniform] 为 true，则此边与其他各边样式相同。

## 实例方法

### paint

```dart
void paint(
  Canvas canvas,
  Rect rect, {
  TextDirection? textDirection,
  BoxShape shape = BoxShape.rectangle,
  BorderRadius? borderRadius,
})
```

override
在给定的 [Canvas] 上，于给定的 [Rect] 范围内绘制该边框。

此方法是对 [ShapeBorder.paint] 方法的扩展，让 [BoxBorder] 边框能够应用于不同的 [BoxShape]，并使用不同的 [borderRadius] 参数，而无需改变 [BoxBorder] 对象本身。

`shape` 参数指定绘制边框所依据的 [BoxShape]。

如果 `shape` 指定为矩形盒子形状（[BoxShape.rectangle]），则 `borderRadius` 参数用于描述矩形的圆角。

[getInnerPath] 和 [getOuterPath] 方法并不知晓 `shape` 和 `borderRadius` 参数。

另请参阅：

- [paintBorder]，当边框颜色或样式不统一且未设置 borderRadius 时使用。
- [Border.paint]，与此方法类似，但包含额外的说明，对各参数的介绍比这里更详细。
