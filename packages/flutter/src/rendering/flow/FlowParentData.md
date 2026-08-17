---
title: FlowParentData
slug: FlowParentData-class
---

供 [RenderFlow] 使用的父数据。

[offset] 属性会被 [RenderFlow] 忽略，始终设为 [Offset.zero]。[RenderFlow] 的子组件使用变换矩阵定位，该矩阵是 [RenderFlow] 私有的。要设置该矩阵，请在重写 [FlowDelegate.paintChildren] 函数时使用 [FlowPaintingContext.paintChild] 函数。
