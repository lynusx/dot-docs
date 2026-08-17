---
title: debugDisablePhysicalShapeLayers
slug: debugDisablePhysicalShapeLayers-variable
---

设为 true 会导致图层树中的所有物理建模效果（例如由高度产生的阴影）被忽略。

可用于检查过度使用物理模型是否影响了性能。

这不会减少创建的 [Layer] 对象数量，合成策略不受影响；它只是在构建场景时跳过物理形状图层。
