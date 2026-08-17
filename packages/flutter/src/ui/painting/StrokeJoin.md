---
title: StrokeJoin
slug: StrokeJoin-enum
---

用于线段连接的样式。

此设置只影响 [Canvas.drawPath] 绘制的多边形和矩形的线条连接方式，不影响用 [Canvas.drawPoints] 绘制的点线。

另请参阅：

- [Paint.strokeJoin] 和 [Paint.strokeMiterLimit]，了解此值的使用方式。
- [StrokeCap]，了解不同种类的线条端点。

## 枚举值

### miter

线段之间的连接形成尖角。

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_4_join.mp4}

上图中线段中心着色是为了突出显示连接处；正常使用时连接处颜色与线条相同。

另请参阅：

- [Paint.strokeJoin]，用于将线段连接样式设为此值。
- [Paint.strokeMiterLimit]，用于定义连接样式设为此值时，何时绘制尖角而非斜角。

### round

线段之间的连接为半圆形。

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/round_join.mp4}

上图中线段中心着色是为了突出显示连接处；正常使用时连接处颜色与线条相同。

另请参阅：

- [Paint.strokeJoin]，用于将线段连接样式设为此值。

### bevel

线段之间的连接会把各线段平头端点的边角连接起来，形成斜切外观。

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/bevel_join.mp4}

上图中线段中心着色是为了突出显示连接处；正常使用时连接处颜色与线条相同。

另请参阅：

- [Paint.strokeJoin]，用于将线段连接样式设为此值。
