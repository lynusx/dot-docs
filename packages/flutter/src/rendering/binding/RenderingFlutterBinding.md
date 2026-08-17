---
title: RenderingFlutterBinding
slug: RenderingFlutterBinding-class
---

供直接使用渲染框架的应用使用的一个具体绑定。它是将框架与 Flutter 引擎绑定在一起的桥梁。

直接使用渲染框架时，必须使用此绑定，或使用实现相同接口的其他绑定。以下 mixin 用于实现此绑定：

- [GestureBinding]，实现命中测试的基本功能。
- [SchedulerBinding]，引入帧的概念。
- [ServicesBinding]，提供对插件子系统的访问。
- [SemanticsBinding]，支持无障碍功能。
- [PaintingBinding]，支持图片解码。
- [RendererBinding]，处理渲染树。

只有在直接编写渲染层代码时，才需要使用此绑定。如果编写的是更高层库（例如 Flutter Widgets 库）的代码，则应使用该层对应的绑定（参见 [WidgetsFlutterBinding]）。

[RenderingFlutterBinding] 可以管理多个渲染树。每个渲染树都以一个 [RenderView] 为根，该 [RenderView] 必须通过 [addRenderView] 添加到此绑定中，才会在帧生成、命中测试等过程中被纳入考虑。此外，该渲染树还必须由一个 [PipelineOwner] 管理，该 [PipelineOwner] 是以 [rootPipelineOwner] 为根的管线所有者树的一部分。

按上述方式将 [PipelineOwner] 和 [RenderView] 添加到此绑定中，是更高层抽象的职责。此绑定本身并不直接拥有任何 [RenderView]。

## 静态方法

### ensureInitialized

```dart
RendererBinding ensureInitialized()
```

返回一个实现了 [RendererBinding] 的绑定实例。如果尚未初始化任何绑定，则使用 [RenderingFlutterBinding] 类来创建并初始化一个。

如果直接使用渲染框架，需要在使用之前调用此方法。如果使用的是 widgets 框架，请参见 [WidgetsFlutterBinding.ensureInitialized]。
