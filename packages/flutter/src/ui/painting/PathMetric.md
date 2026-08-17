---
title: PathMetric
slug: PathMetric-class
---

用于测量 [Path] 并提取子路径的工具类。

遍历 [Path.computeMetrics] 返回的对象即可获取 [PathMetric] 对象。由于 [PathMetrics] 不做记忆化，需要随机访问元素或多次遍历的调用方应使用 `path.computeMetrics().toList()`。

一旦创建，这些度量信息只对调用 [Path.computeMetrics] 时指定的路径有效。如果添加了新的轮廓或更新了任何轮廓，就需要重新计算度量信息。此前创建的度量信息仍然只反映计算当时路径的快照，而不会反映路径后续变化的实际度量结果。

## 实例属性

### contourIndex

该轮廓从零开始的索引。

[Path] 对象由零个或多个轮廓组成。一旦发出一条绘制命令（例如 [Path.lineTo]），就会创建第一个轮廓。绘制命令之后的 [Path.moveTo] 命令可能会创建一个新轮廓，但如果应用了某种优化、判定该移动命令实际上并未移动画笔，则可能不会创建。

此属性只有在参照其原始迭代器，以及计算该路径度量信息当时的轮廓状态时才有效。如果之后添加了新轮廓或更新了已有轮廓，此度量信息就不再反映路径的当前状态。

### isClosed

该轮廓是否已闭合。

如果该轮廓以调用 [Path.close] 结束（使用 [Path.addRect] 等方法时可能隐式调用），或者在调用 [Path.computeMetrics] 时将 `forceClosed` 指定为 `true`，则返回 `true`，否则返回 `false`。

### length

返回当前轮廓的总长度。

该长度可能是根据最初添加的几何形状的近似值计算得出的，因此不建议依赖此属性来获取常见形状在数学意义上精确的长度。

## 实例方法

### extractPath

```dart
Path extractPath(
  double start,
  double end, {
  bool startWithMoveTo = true,
})
```

给定起止两个距离值，返回其间的一段或多段路径。

`start` 和 `end` 会被限制在合法值范围内（0..[length]）。如果 `startWithMoveTo` 为 `true`，该段路径会以一个 moveTo 开始。

### getTangentForOffset

```dart
Tangent? getTangentForOffset(double distance)
```

计算当前轮廓在给定偏移处的位置，以及路径在该点的角度。

例如，对一条从 0.0,0.0 到 2.0,2.0 的直线，以距离 1.41 调用此方法，会得到点 1.0,1.0 以及 45 度（以弧度表示）的角度。

如果该轮廓的 [length] 为零，则返回 `null`。

该距离会被限制在当前轮廓的 [length] 范围内。
