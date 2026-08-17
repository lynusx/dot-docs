---
title: debugDisableOpacityLayers
slug: debugDisableOpacityLayers-variable
---

设为 true 会导致图层树中的所有不透明度效果被忽略。

当不透明度为 0 时完全不绘制子组件的优化仍会保留。

可用于检查过度使用不透明度效果是否影响了性能。

这不会减少创建的 [Layer] 对象数量，合成策略不受影响；它只是在构建场景时跳过不透明度图层。
