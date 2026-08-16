---
title: Border
slug: Border-class
---

一个盒子的边框，由四条边组成：上、右、下、左。

各边由 [BorderSide] 对象表示。

{@tool snippet}

四条边完全相同，均为 2 像素宽的白色实线：

```dart
Border.all(width: 2.0, color: const Color(0xFFFFFFFF))
```

{@end-tool}
{@tool snippet}

Material Design 分隔线的边框：

```dart
Border(bottom: BorderSide(color: Theme.of(context).dividerColor))
```

{@end-tool}
{@tool snippet}

一个 20 世纪 90 年代风格的 “OK” 按钮：

```dart
Container(
  decoration: const BoxDecoration(
    border: Border(
      top: BorderSide(color: Color(0xFFFFFFFF)),
      left: BorderSide(color: Color(0xFFFFFFFF)),
      right: BorderSide(),
      bottom: BorderSide(),
    ),
  ),
  child: Container(
    padding: const EdgeInsets.symmetric(horizontal: 20.0, vertical: 2.0),
    decoration: const BoxDecoration(
      border: Border(
        top: BorderSide(color: Color(0xFFDFDFDF)),
        left: BorderSide(color: Color(0xFFDFDFDF)),
        right: BorderSide(color: Color(0xFF7F7F7F)),
        bottom: BorderSide(color: Color(0xFF7F7F7F)),
      ),
      color: Color(0xFFBFBFBF),
    ),
    child: const Text(
      'OK',
      textAlign: TextAlign.center,
      style: TextStyle(color: Color(0xFF000000))
    ),
  ),
)
```

{@end-tool}

另请参阅：

- [BoxDecoration]，该类用于描述其边缘装饰。
- [BorderSide]，用于描述盒子的每条边。
- [Theme]，来自 Material 层，可查询以获取在 [MaterialApp] 中用于边框的合适颜色，如上面的 “分隔线” 示例所示。
- [paint]，说明了 [BoxDecoration] 参数的行为。
- <https://pub.dev/packages/non_uniform_border>，一个在 ShapeBorder 上实现非统一边框（Non-Uniform Border）的包，Material Design 按钮及其他组件在 “shape” 字段下会用到它。

## 构造函数

### new

```dart
const Border({
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
})
```

创建一个边框。

边框的所有边默认均为 [BorderSide.none]。

### all

```dart
Border.all({
  Color color = const Color(0xFF000000),
  double width = 1.0,
  BorderStyle style = BorderStyle.solid,
  double strokeAlign = BorderSide.strokeAlignInside,
})
```

一个统一边框，所有边的颜色和宽度都相同。

各边默认是黑色实线边框，宽度为 1 个逻辑像素。

### fromBorderSide

```dart
const Border.fromBorderSide(BorderSide side)
```

创建一个所有边都相同的边框。

### symmetric

```dart
const Border.symmetric({
  BorderSide vertical = BorderSide.none,
  BorderSide horizontal = BorderSide.none,
})
```

创建一个垂直和水平方向对称的边框。

`vertical` 参数应用于 [left] 和 [right] 边，`horizontal` 参数应用于 [top] 和 [bottom] 边。

所有参数默认均为 [BorderSide.none]。

## 静态方法

### lerp

```dart
Border? lerp(Border? a, Border? b, double t)
```

在两个边框之间进行线性插值。

如果某个边框为 null，则将其视为拥有四条 [BorderSide.none] 边。

{@macro dart.ui.shadow.lerp}

### merge

```dart
Border merge(Border a, Border b)
```

创建一个 [Border]，表示两个给定 [Border] 相加的结果。

只有当两个 [Border] 中每一对对应边的 [BorderSide.canMerge] 都返回 true 时，调用此方法才有效。

## 实例属性

### left

此边框的左边。

### right

此边框的右边。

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

统一边框以及颜色和样式相近的非统一边框，绘制效率比更复杂的边框更高。

你可以提供一个 [BoxShape] 来指定绘制边框所依据的形状。如果 `shape` 为 [BoxShape.circle]，则要求边框具有统一的颜色和样式。

如果指定矩形盒子形状（[BoxShape.rectangle]），则可以指定 [BorderRadius]。如果指定了 `borderRadius`，则要求边框具有统一的颜色和样式。

[getInnerPath] 和 [getOuterPath] 方法并不知晓 `shape` 和 `borderRadius` 参数。

此绘制方法不会使用 `textDirection` 参数。

另请参阅：

- [paintBorder]，当边框颜色或样式不统一且未设置 borderRadius 时使用。
- <https://pub.dev/packages/non_uniform_border>，一个在 ShapeBorder 上实现非统一边框（Non-Uniform Border）的包，Material Design 按钮及其他组件在 “shape” 字段下会用到它。
