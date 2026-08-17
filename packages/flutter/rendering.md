---
title: rendering
slug: rendering-library
---

Flutter 渲染树。

要使用此库，请导入 `package:flutter/rendering.dart`。

Flutter Widgets 库使用 [RenderObject]（渲染对象）层级结构来实现其布局与绘制后端。一般来说，虽然你可以在应用中使用自定义的 [RenderBox] 类来实现特定效果，但大多数情况下，你与 [RenderObject] 层级结构的交互仅限于调试布局问题。

如果你要直接基于渲染库开发自己的库或应用，则需要有一个绑定（见 [BindingBase]）。你可以使用 [RenderingFlutterBinding]，也可以创建自己的绑定。如果创建自己的绑定，至少需要导入 [ServicesBinding]、[GestureBinding]、[SchedulerBinding]、[PaintingBinding] 和 [RendererBinding]。渲染库不会自动创建绑定，而是依赖于用这些特性初始化好的绑定。
