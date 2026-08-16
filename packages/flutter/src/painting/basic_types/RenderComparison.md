---
title: RenderComparison
slug: RenderComparison-enum
---

对两个对象之间差异的描述，着眼于该差异会如何影响渲染。

由 [TextSpan.compareTo] 和 [TextStyle.compareTo] 使用。

此枚举中的取值按代价递增的顺序排列。索引为 N 的值蕴含所有索引小于 N 的值。例如，[layout]（索引 3）蕴含 [paint]（2）。

## 枚举值

### identical

两个对象完全相同（指深度相等，不一定是 [dart:core.identical]）。

### metadata

就布局而言，两个对象是相同的，但在其他方面可能不同。

例如，可能是某些事件处理器发生了变化。

### paint

两个对象不同，但差异仅影响绘制，不影响布局。

例如，只是颜色发生了变化。

处理渲染对象中这类变化时，需要调用 [RenderObject.markNeedsPaint]。

### layout

两个对象的差异会影响布局（因而也会影响绘制）。

例如，尺寸发生了变化。

这是可能出现的最剧烈的变化级别。

处理渲染对象中这类变化时，需要调用 [RenderObject.markNeedsLayout]。
