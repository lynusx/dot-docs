---
title: LinearBorder
slug: LinearBorder-class
---

一种类似 [BoxBorder] 的 [OutlinedBorder]，允许用零到四个 [LinearBorderEdge] 定义一个矩形（盒状）边框，每个 [LinearBorderEdge] 都渲染为一条单独的线。

每条线的颜色和宽度由 [side] 定义。当 [LinearBorder] 用于其边框和形状由 [ButtonStyle] 定义的类时，非空的 [ButtonStyle.side] 会覆盖此处指定的值。例如，下面示例中 [TextButton] 里的 [LinearBorder] 为按钮添加了一条红色下划线，这是因为 TextButton 的 `side` 参数覆盖了其 [ButtonStyle.shape] 的 `side` 属性。

```dart
 TextButton(
   style: TextButton.styleFrom(
     side: const BorderSide(color: Colors.red),
     shape: const LinearBorder(
       side: BorderSide(color: Colors.blue),
       bottom: LinearBorderEdge(),
     ),
   ),
   onPressed: () { },
   child: const Text('Red LinearBorder'),
 )
```

此类会根据当前的 [TextDirection]（参见 [Directionality]）来解析自身。对于 [TextDirection.ltr]，起始值和结束值分别解析为左侧和右侧；对于 [TextDirection.rtl]，则分别解析为右侧和左侧。

针对仅指定一条边这种常见情况，此类提供了便捷的构造函数：[LinearBorder.start]、[LinearBorder.end]、[LinearBorder.top]、[LinearBorder.bottom]。

{@tool dartpad}
此示例展示了如何绘制不同种类的 [LinearBorder]。

** See code in examples/api/lib/painting/linear_border/linear_border.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const LinearBorder({
  BorderSide side,
  LinearBorderEdge? start,
  LinearBorderEdge? end,
  LinearBorderEdge? top,
  LinearBorderEdge? bottom,
})
```

创建一个矩形盒状边框，渲染为零到四条线。

### bottom

```dart
LinearBorder.bottom({
  BorderSide side,
  double alignment = 0.0,
  double size = 1.0,
})
```

创建一个底部带边的矩形盒状边框。

### end

```dart
LinearBorder.end({
  BorderSide side,
  double alignment = 0.0,
  double size = 1.0,
})
```

创建一个矩形盒状边框，在 [TextDirection.ltr] 下右侧带边，在 [TextDirection.rtl] 下左侧带边。

### start

```dart
LinearBorder.start({
  BorderSide side,
  double alignment = 0.0,
  double size = 1.0,
})
```

创建一个矩形盒状边框，在 [TextDirection.ltr] 下左侧带边，在 [TextDirection.rtl] 下右侧带边。

### top

```dart
LinearBorder.top({
  BorderSide side,
  double alignment = 0.0,
  double size = 1.0,
})
```

创建一个顶部带边的矩形盒状边框。

## 静态属性

### none

无边框。

## 实例属性

### bottom

定义底部边。

### end

在 [TextDirection.ltr] 下定义右侧边，在 [TextDirection.rtl] 下定义左侧边。

### start

在 [TextDirection.ltr] 下定义左侧边，在 [TextDirection.rtl] 下定义右侧边。

### top

定义顶部边。

## 实例方法

### copyWith

```dart
LinearBorder copyWith({
  BorderSide? side,
  LinearBorderEdge? start,
  LinearBorderEdge? end,
  LinearBorderEdge? top,
  LinearBorderEdge? bottom,
})
```

override
返回此 LinearBorder 的一个副本，其中给定字段会被替换为新值。
