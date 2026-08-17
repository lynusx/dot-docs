---
title: VertexMode
slug: VertexMode-enum
---

定义在绘制一组三角形时，点的列表应如何解读。

由 [Canvas.drawVertices] 使用。

## 枚举值

### triangles

将每三个点组成的序列作为一个三角形的顶点绘制。

### triangleStrip

将每个由三个点组成的滑动窗口作为一个三角形的顶点绘制。

### triangleFan

将第一个点与每两个点组成的滑动窗口作为一个三角形的顶点绘制。

大多数后端并不原生支持此模式，而是通过将各点展开为等效的 [VertexMode.triangles] 来实现，这种方式通常效率更高。
