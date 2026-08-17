---
title: RenderView
slug: RenderView-class
---

渲染树的根节点。

该视图代表渲染树的总输出表面，负责引导渲染流水线的启动。此视图有一个唯一的子级 [RenderBox]，该子级必须填满整个输出表面。

此对象必须按特定顺序启动：

1. 首先，设置 [configuration]（可以在构造函数中设置，也可以在构造之后设置）。2. 其次，将该对象 [attach] 到一个 [PipelineOwner]。3. 第三，使用 [prepareInitialFrame] 引导布局和绘制逻辑。

启动完成后，可以使用 [compositeFrame] 方法获取渲染输出。

## 构造函数

### new

```dart
RenderView({
  RenderBox? child,
  ViewConfiguration? configuration,
  required ui.FlutterView view,
})
```

创建渲染树的根节点。

通常由绑定（例如 [RendererBinding]）创建。

提供 [configuration] 是可选的，但在调用 [prepareInitialFrame] 之前必须设置好配置。这样可以将 [RenderView] 对象的创建与其配置解耦。通常该对象由 [View] 组件创建，并在 [View] 组件将该 [RenderView] 注册到 [RendererBinding] 时由 [RendererBinding] 进行配置。

## 静态方法

### debugAddPaintCallback

```dart
void debugAddPaintCallback(DebugPaintCallback callback)
```

注册一个 [DebugPaintCallback]，每当某个 [RenderView] 在调试模式下重绘时都会调用它。

该回调可以在提供给它的 [RenderView] 内容之上绘制一个调试叠加层。回调会按注册的顺序被调用。

无论是注册回调，还是回调持续存在，都不会改变 [RenderView] 重绘的频率。由回调的所有者负责在需要更新绘制叠加层的任意 [RenderView] 上调用 [markNeedsPaint]。

在发布模式下不执行任何操作。

### debugRemovePaintCallback

```dart
void debugRemovePaintCallback(DebugPaintCallback callback)
```

移除通过 [debugAddPaintCallback] 注册的回调。

它不会安排一次帧重绘，以移除被删除回调所绘制的叠加层。由回调的所有者负责在相关的 [RenderView] 上调用 [markNeedsPaint]，以便在重绘时不再包含该叠加层。

在发布模式下不执行任何操作。

## 实例属性

### automaticSystemUiAdjustment

Flutter 是否应自动计算所需的系统 UI。

启用此设置后，Flutter 会在每一帧对屏幕顶部和底部的图层树进行命中测试，查找带有 [SystemUiOverlayStyle] 实例的 [AnnotatedRegionLayer]。屏幕顶部的命中测试结果提供状态栏设置，屏幕底部的命中测试结果提供系统导航栏设置。

如果底部没有 [AnnotatedRegionLayer]，则顶部的命中测试结果会提供系统导航栏设置。如果顶部没有 [AnnotatedRegionLayer]，则底部的命中测试结果会提供系统状态栏设置。

将此值设为 false 不会重置之前的自动调整，将其设为 true 也不会让应用立即更新。

如果你想改为以命令式方式设置系统 UI 样式，建议将 [automaticSystemUiAdjustment] 设为 false。

另请参阅：

- [AnnotatedRegion]，用于在图层树中放置 [SystemUiOverlayStyle]。
- [SystemChrome.setSystemUIOverlayStyle]，用于以命令式方式设置系统 UI 样式。

### configuration

no setter
用于根布局的约束。

通常此配置由 [RendererBinding] 设置，即当此 [RenderView] 向其注册时。它还会在必要时更新该配置。因此，如果与 [RendererBinding] 配合使用，此属性不应手动设置，因为 [RendererBinding] 只会将其覆盖。

如果测试想要改变视图的尺寸，应在合适的 [TestFlutterView]（通常是 [WidgetTester.view]）上设置 [TestFlutterView.physicalSize]，而不是直接在 [RenderView] 上设置配置。

在调用 [prepareInitialFrame] 之前，必须已设置好 [configuration]（无论是直接设置，还是传给构造函数）。

### flutterView

no setter
此 [RenderView] 将渲染到的 [ui.FlutterView]。

### hasConfiguration

no setter
是否已设置了 [configuration]。

在调用 [prepareInitialFrame] 之前，此值必须为 true。

### size

no setter
此视图当前的布局尺寸。

## 实例方法

### compositeFrame

```dart
void compositeFrame()
```

将合成后的图层树上传给引擎。

真正使渲染流水线的输出显示在屏幕上。

在调用此方法之前，必须已通过调用 [attach] 设置好 [owner]，[configuration] 必须已被设为非 null 值，且必须已调用过 [prepareInitialFrame] 方法。

### hitTest

```dart
bool hitTest(HitTestResult result, {required Offset position})
```

确定位于给定位置的一组渲染对象。

如果给定的点位于此渲染对象或其某个后代内部，则返回 true。将所有包含该点的渲染对象添加到给定的命中测试结果中。

[position] 参数使用渲染视图的坐标系，也就是说，以逻辑像素为单位。这与根 [Layer] 所期望的坐标系不一定相同，后者通常以物理（设备）像素为单位。

### prepareInitialFrame

```dart
void prepareInitialFrame()
```

通过准备第一帧来引导渲染流水线。

此方法只应被调用一次。它通常在首次设置 [configuration] 之后立即调用（无论是通过构造函数传入，还是直接设置）。在调用此方法之前，必须已设置好 [configuration]，且此 [RenderView] 必须已通过 [attach] 附加到某个 [PipelineOwner]。

此方法本身并不会安排第一帧。要安排第一帧，需要在 [owner] 上调用 [PipelineOwner.requestVisualUpdate]。

在使用任何依赖 [layer] 已初始化的方法（例如 [compositeFrame]）之前，应先调用此方法。

此方法会调用 [scheduleInitialLayout] 和 [scheduleInitialPaint]。

### updateSemantics

```dart
void updateSemantics(ui.SemanticsUpdate update)
```

将提供的 [ui.SemanticsUpdate] 发送给与此 [RenderView] 关联的 [ui.FlutterView]。

[ui.SemanticsUpdate] 是由 [SemanticsOwner] 在 [EnginePhase.flushSemantics] 阶段生成的。
