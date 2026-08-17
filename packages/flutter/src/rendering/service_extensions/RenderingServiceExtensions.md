---
title: RenderingServiceExtensions
slug: RenderingServiceExtensions-enum
---

rendering 库的服务扩展常量。

这些常量在框架中注册服务扩展时使用，调用这些服务扩展的工具和服务也会用到它们。

每个扩展名对应的字符串值，应通过调用该枚举值的 `.name` 属性来获取。

## 枚举值

### invertOversizedImages

服务扩展的名称，调用后将切换框架是否对解码后尺寸至少比所需尺寸多出 [debugImageOverheadAllowance] 字节的图像进行颜色反转和水平翻转。

另请参阅：

- [debugInvertOversizedImages]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugPaint

服务扩展的名称，调用后将切换每个 [RenderBox] 是否在其边界周围绘制方框，以及绘制显示构造线的附加方框。

另请参阅：

- [debugPaintSizeEnabled]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugPaintBaselinesEnabled

服务扩展的名称，调用后将切换每个 [RenderBox] 是否在其每条基线处绘制一条线。

另请参阅：

- [debugPaintBaselinesEnabled]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### repaintRainbow

服务扩展的名称，调用后将切换在调试模式下重绘图层时，设备上是否叠加一组轮换显示的颜色。

另请参阅：

- [debugRepaintRainbowEnabled]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugDumpLayerTree

服务扩展的名称，调用后将把图层树的 [String] 表示形式转储到控制台。

另请参阅：

- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugDisableClipLayers

服务扩展的名称，调用后将切换是否忽略图层树中的所有裁剪效果。

另请参阅：

- [debugDisableClipLayers]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugDisablePhysicalShapeLayers

服务扩展的名称，调用后将切换是否忽略图层树中的所有物理建模效果。

另请参阅：

- [debugDisablePhysicalShapeLayers]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugDisableOpacityLayers

服务扩展的名称，调用后将切换是否忽略图层树中的所有不透明度效果。

另请参阅：

- [debugDisableOpacityLayers]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugDumpRenderTree

服务扩展的名称，调用后将把渲染树的 [String] 表示形式转储到控制台。

另请参阅：

- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugDumpSemanticsTreeInTraversalOrder

服务扩展的名称，调用后将把语义树（按遍历顺序）的 [String] 表示形式转储到控制台。

另请参阅：

- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### debugDumpSemanticsTreeInInverseHitTestOrder

服务扩展的名称，调用后将把语义树（按反向命中测试顺序）的 [String] 表示形式转储到控制台。

另请参阅：

- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### profileRenderObjectPaints

服务扩展的名称，调用后将切换是否为每次 [RenderObject] 绘制添加 [Timeline] 事件。

另请参阅：

- [debugProfilePaintsEnabled]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。

### profileRenderObjectLayouts

服务扩展的名称，调用后将切换是否为每次 [RenderObject] 布局添加 [Timeline] 事件。

另请参阅：

- [debugProfileLayoutsEnabled]，该服务扩展所暴露的标志位。
- [RendererBinding.initServiceExtensions]，服务扩展在此处注册。
