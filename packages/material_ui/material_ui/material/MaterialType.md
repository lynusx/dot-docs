---
title: MaterialType
slug: MaterialType-enum
---

Material Design 中各种 Material 的种类，用于配置 [Material] 组件的默认行为。

另请参阅：

- [Material]，尤其是 [Material.type]。
- [kMaterialEdges]

## 枚举值

### canvas

使用默认主题画布颜色的矩形。

### card

圆角边缘，卡片主题颜色。

### circle

圆形，默认无颜色（用于浮动操作按钮）。

### button

圆角边缘，默认无颜色（用于 [MaterialButton] 按钮）。

### transparency

一块透明的 Material，用于绘制水波纹扩散和高亮效果。

虽然 Material 隐喻将子组件描述为印刷在 Material 本身之上、不会遮挡水波纹效果，但实际上 [Material] 组件会将子组件绘制在水波纹效果的上方。将 type 设为 transparency 的 [Material] 可以放置在不透明组件之上，从而在这些组件上方显示水波纹效果。

若要在不透明组件上方显示水波纹效果，建议优先使用 [Ink] 组件。
