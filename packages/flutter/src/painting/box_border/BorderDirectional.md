---
title: BorderDirectional
slug: BorderDirectional-class
---

一个盒子的边框，由四条边组成，其侧边（lateral sides）会根据阅读方向发生翻转。

两条侧边分别称为 [start] 和 [end]。在从左到右的环境中绘制时，[start] 边绘制在左侧，[end] 边绘制在右侧；在从右到左的环境中则相反。另外两条边是 [top] 和 [bottom]。

各边由 [BorderSide] 对象表示。

如果 [start] 和 [end] 两边相同，使用 [Border] 对象会比使用 [BorderDirectional] 对象效率略高。

另请参阅：

- [BoxDecoration]，该类用于描述其边缘装饰。
- [BorderSide]，用于描述盒子的每条边。
- [Theme]，来自 Material 层，可查询以获取在 [MaterialApp] 中用于边框的合适颜色，如上面的 “分隔线” 示例所示。
- <https://pub.dev/packages/non_uniform_border>，一个在 ShapeBorder 上实现非统一边框（Non-Uniform Border）的包，Material Design 按钮及其他组件在 “shape” 字段下会用到它。

## 构造函数

### new

```dart
const BorderDirectional({
  BorderSide top = BorderSide.none,
  BorderSide start = BorderSide.none,
  BorderSide end = BorderSide.none,
  BorderSide bottom = BorderSide.none,
})
```

创建一个边框。

[start] 和 [end] 边代表水平方向的两边：start 边位于阅读方向的前缘，end 边位于后缘。它们会在 [paint] 过程中被解析。

边框的所有边默认均为 [BorderSide.none]。

## 静态方法

### lerp

```dart
BorderDirectional? lerp(
  BorderDirectional? a,
  BorderDirectional? b,
  double t,
)
```

在两个边框之间进行线性插值。

如果某个边框为 null，则将其视为拥有四条 [BorderSide.none] 边。

{@macro dart.ui.shadow.lerp}

### merge

```dart
BorderDirectional merge(BorderDirectional a, BorderDirectional b)
```

创建一个 [BorderDirectional]，表示两个给定 [BorderDirectional] 相加的结果。

只有当两个 [BorderDirectional] 中每一对对应边的 [BorderSide.canMerge] 都返回 true 时，调用此方法才有效。

## 实例属性

### end

此边框的 end 边。

在从左到右的文本中，此边位于右侧；在从右到左的文本中，此边位于左侧。

另请参阅：

- [TextDirection]，用于描述阅读方向。

### start

此边框的 start 边。

在从左到右的文本中，此边位于左侧；在从右到左的文本中，此边位于右侧。

另请参阅：

- [TextDirection]，用于描述阅读方向。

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

统一边框的绘制效率比更复杂的边框更高。

你可以提供一个 [BoxShape] 来指定绘制边框所依据的形状。如果 `shape` 为 [BoxShape.circle]，则要求边框满足 [isUniform]。

如果指定矩形盒子形状（[BoxShape.rectangle]），则可以指定 [BorderRadius]。如果指定了 `borderRadius`，则要求边框满足 [isUniform]。

[getInnerPath] 和 [getOuterPath] 方法并不知晓 `shape` 和 `borderRadius` 参数。

`textDirection` 参数用于确定 [start] 和 [end] 分别对应左侧还是右侧。对于 [TextDirection.ltr]，[start] 为左侧、[end] 为右侧；对于 [TextDirection.rtl]，则相反。

另请参阅：

- [paintBorder]，当边框颜色或样式不统一且未设置 borderRadius 时使用。
