---
title: RendererBinding
slug: RendererBinding-mixin
---

渲染树与 Flutter 引擎之间的桥梁。

[RendererBinding] 管理多个独立的渲染树。每个渲染树都以一个 [RenderView] 为根，该 [RenderView] 必须通过 [addRenderView] 添加到此绑定中，才会在帧生成、命中测试等过程中被纳入考虑。此外，该渲染树还必须由一个 [PipelineOwner] 管理，该 [PipelineOwner] 是以 [rootPipelineOwner] 为根的管线所有者树的一部分。

按上述方式将 [PipelineOwner] 和 [RenderView] 添加到此绑定中，是更高层抽象的职责。例如，widgets 库引入了 [View] 组件，它会向此绑定注册自己的 [RenderView] 和 [PipelineOwner]。

## 静态属性

### instance

无设置器
当前的 [RendererBinding]（如果已创建）。

提供对此 mixin 所暴露特性的访问。使用此获取器前必须先初始化绑定，这通常通过调用 [runApp] 或 [WidgetsFlutterBinding.ensureInitialized] 完成。

## 实例属性

### mouseTracker

无设置器
管理当前已连接鼠标状态的对象，用于悬停通知。

### pipelineOwner

已弃用。将在 Flutter 未来版本中移除。

这通常是由 [runApp] 引导创建、以 [renderView] 为根的渲染树的所有者。它维护该渲染树的布局、合成、绘制以及无障碍语义的脏状态。

不过，默认情况下 [pipelineOwner] 不参与帧生成，因为它没有自动附加到 [rootPipelineOwner] 或其任何后代节点上，也没有自动与 [renderView] 关联。这些工作留给更高层的抽象来负责。例如，[WidgetsBinding] 会在 [WidgetsBinding.wrapWithDefaultView] 中完成这些连接工作，而该方法会被 [runApp] 间接调用。

不使用 [WidgetsBinding]、或不调用 [runApp]（或 [WidgetsBinding.wrapWithDefaultView]）的应用，如果想使用这个已弃用的属性，必须手动将此管线所有者添加到以 [rootPipelineOwner] 为根的管线所有者树中，并为其分配一个 [RenderView]。

与其访问这个已弃用的属性，不如考虑与 [PipelineOwner] 树的根节点（通过 [rootPipelineOwner] 暴露）交互；或者，与其访问某个 [PipelineOwner] 的 [SemanticsOwner]，不如直接与 [SemanticsBinding]（通过 [SemanticsBinding.instance] 暴露）交互。

### renderView

已弃用。将在 Flutter 未来版本中移除。

这通常是由 [runApp] 引导创建的渲染树的根节点。

不过，默认情况下这个渲染视图并未与任何 [PipelineOwner] 关联，因此不会在帧生成过程中被纳入考虑，也没有通过 [addRenderView] 注册到此绑定中。这些连接工作留给更高层来负责。例如，[WidgetsBinding] 会在 [WidgetsBinding.wrapWithDefaultView] 中完成这些设置，而该方法会被 [runApp] 间接调用。

不使用 [WidgetsBinding]、或不调用 [runApp]（或 [WidgetsBinding.wrapWithDefaultView]）的应用，如果想使用这个已弃用的属性，必须手动为此 [RenderView] 分配一个 [PipelineOwner]，确保该管线所有者是以 [rootPipelineOwner] 为根的管线所有者树的一部分，并调用 [addRenderView]。

与其与这个已弃用的属性交互，不如改用 [renderViews]，它包含此绑定管理的所有 [RenderView]。

### renderViews

无设置器
此绑定管理的所有 [RenderView]。

[RenderView] 通过 [addRenderView] 添加，通过 [removeRenderView] 移除。

### rootPipelineOwner

无设置器
作为 PipelineOwner 树根节点的 [PipelineOwner]。

{@macro flutter.rendering.createRootPipelineOwner}

### sendFramesToEngine

无设置器
[drawFrame] 生成的帧是否会被发送到引擎。

如果为 false，框架仍会完成生成一帧所需的全部工作，但该帧永远不会被发送到引擎、也就不会真正显示在屏幕上。

另请参阅：

- [deferFirstFrame]，用于推迟首帧发送到引擎的时机。

## 实例方法

### addRenderView

```dart
void addRenderView(RenderView view)
```

向此绑定添加一个 [RenderView]。

此绑定会通过以下方式与 [RenderView] 交互：

- 设置并更新 [RenderView.configuration]；
- 在需要生成新帧时调用 [RenderView.compositeFrame]；
- 将相关的指针事件转发给 [RenderView] 进行命中测试。

要从此绑定中移除某个 [RenderView]，请调用 [removeRenderView]。

### allowFirstFrame

```dart
void allowFirstFrame()
```

在 [deferFirstFrame] 之后调用，告知框架现在可以将首帧发送到引擎了。

为获得最佳性能，此方法应只在 [schedulerPhase] 为 [SchedulerPhase.idle] 时调用。

对于每一次对应的 [deferFirstFrame] 调用，此方法只能调用一次。

### createCanvas

```dart
Canvas createCanvas(ui.PictureRecorder recorder)
```

根据 [PictureRecorder] 创建一个 [Canvas]。

此钩子使测试绑定能够对渲染层进行插桩。

它在 [PaintingContext] 使用 [createPictureRecorder] 创建 [PictureRecorder] 之后被调用。

### createPictureRecorder

```dart
ui.PictureRecorder createPictureRecorder()
```

创建一个 [PictureRecorder]。

此钩子使测试绑定能够对渲染层进行插桩。

[PaintingContext] 会使用它来创建 [PictureRecorder]，用于将 [RenderObject] 绘制成传递给 [PictureLayer] 的 [Picture]。

### createRootPipelineOwner

```dart
PipelineOwner createRootPipelineOwner()
```

创建作为管线所有者树根节点（[rootPipelineOwner]）的 [PipelineOwner]。

{@template flutter.rendering.createRootPipelineOwner}
默认情况下，根管线所有者不会被设置为管理渲染树，因此不得为其 [PipelineOwner.rootNode] 赋值。如有需要，可重写 [createRootPipelineOwner] 来创建一个配置为管理自身渲染树的根管线所有者。

在典型用法中，子管线所有者会被添加到根管线所有者中（通过 [PipelineOwner.adoptChild]）。这些子节点通常各自管理自己的 [RenderView]，并生成各自独立的渲染树，将其内容渲染到与该 [RenderView] 关联的 [FlutterView] 中。
{@endtemplate}

### createSceneBuilder

```dart
ui.SceneBuilder createSceneBuilder()
```

创建一个 [SceneBuilder]。

此钩子使测试绑定能够对渲染层进行插桩。

[RenderView] 会使用它来创建传递给 [Layer] 系统以渲染场景的 [SceneBuilder]。

### createViewConfigurationFor

```dart
ViewConfiguration createViewConfigurationFor(RenderView renderView)
```

根据当前环境，为给定的 [RenderView] 返回一个已配置好的 [ViewConfiguration]。

此方法会在 [addRenderView] 期间被调用，也会在系统指标发生变化时被调用，用以更新此绑定中添加的所有 [renderViews]。

绑定可以重写此方法，以更改 [RenderView] 使用的尺寸或设备像素比。例如，测试框架就用它来在通过 `flutter run` 在设备上运行测试时，强制将显示区域设为 800x600。

### deferFirstFrame

```dart
void deferFirstFrame()
```

告知框架，在收到对应的 [allowFirstFrame] 调用之前，不要将首帧发送到引擎。

在渲染首帧（渲染首帧会使启动画面消失）之前，如需执行异步初始化工作，可调用此方法。框架仍会完成生成帧所需的全部工作，但这些帧永远不会被发送到引擎，也不会显示在屏幕上。

首帧已发送到引擎后，再调用此方法不会产生任何效果。

### drawFrame

```dart
void drawFrame()
```

推动渲染管线生成一帧。

此方法由 [handleDrawFrame] 调用，而 [handleDrawFrame] 本身会在引擎需要布局和绘制一帧时被自动调用。

每一帧包含以下阶段：

1. 动画阶段：通过 [PlatformDispatcher.onBeginFrame] 注册的 [handleBeginFrame] 方法，会按注册顺序依次调用通过 [scheduleFrameCallback] 注册的所有瞬态帧回调。这包括所有驱动 [AnimationController] 对象的 [Ticker] 实例，也就是说所有活跃的 [Animation] 对象都会在此时刻推进（tick）。

2. 微任务：[handleBeginFrame] 返回后，由瞬态帧回调调度的所有微任务会得到执行。这通常包括本帧已完成的 [Ticker] 和 [AnimationController] 所对应的 Future 回调。

在 [handleBeginFrame] 之后，通过 `dart:ui.PlatformDispatcher.onDrawFrame` 注册的 [handleDrawFrame] 会被调用，它会调用所有持久性帧回调，其中最值得注意的就是本方法 [drawFrame]，其流程如下：

3. 布局阶段：系统中所有脏（dirty）的 [RenderObject] 都会被布局（见 [RenderObject.performLayout]）。关于如何将一个对象标记为需要布局，详见 [RenderObject.markNeedsLayout]。

4. 合成位阶段：所有脏 [RenderObject] 对象的合成位会被更新。见 [RenderObject.markNeedsCompositingBitsUpdate]。

5. 绘制阶段：系统中所有脏的 [RenderObject] 都会被重新绘制（见 [RenderObject.paint]）。此阶段会生成 [Layer] 树。关于如何将一个对象标记为需要绘制，详见 [RenderObject.markNeedsPaint]。

6. 合成阶段：图层树会被转换为一个 [Scene] 并发送到 GPU。

7. 语义阶段：系统中所有脏的 [RenderObject] 都会更新其语义。此阶段会生成 [SemanticsNode] 树。关于如何将一个对象标记为需要更新语义，详见 [RenderObject.markNeedsSemanticsUpdate]。

关于第 3 至 7 步的更多细节，请参阅 [PipelineOwner]。

8. 收尾阶段：[drawFrame] 返回后，[handleDrawFrame] 会接着调用通过 [addPostFrameCallback] 注册的帧后回调。

部分绑定（例如 [WidgetsBinding]）会在此列表基础上添加额外步骤（例如参见 [WidgetsBinding.drawFrame]）。

### handleMetricsChanged

```dart
void handleMetricsChanged()
```

系统指标发生变化时调用。

参见 `dart:ui.PlatformDispatcher.onMetricsChanged`。

### handlePlatformBrightnessChanged

```dart
void handlePlatformBrightnessChanged()
```

平台亮度发生变化时调用。

当前的平台亮度可以从 Flutter 的某个绑定或 [MediaQuery] 组件中查询获得。在组件中优先使用后者，因为亮度变化时它会使该组件自动重建。

{@tool snippet}
直接查询 [MediaQuery.platformBrightnessOf]。推荐做法。

```dart
final Brightness brightness = MediaQuery.platformBrightnessOf(context);
```

{@end-tool}

{@tool snippet}
查询 [PlatformDispatcher.platformBrightness]。

```dart
final Brightness brightness = WidgetsBinding.instance.platformDispatcher.platformBrightness;
```

{@end-tool}

参见 `dart:ui.PlatformDispatcher.onPlatformBrightnessChanged`。

### handleTextScaleFactorChanged

```dart
void handleTextScaleFactorChanged()
```

平台文本缩放系数发生变化时调用。

参见 `dart:ui.PlatformDispatcher.onTextScaleFactorChanged`。

### initMouseTracker

```dart
void initMouseTracker([MouseTracker? tracker])
```

创建一个 [MouseTracker]，用于管理当前已连接鼠标的状态，以支持悬停通知。

测试框架用它在测试之间重新初始化鼠标追踪器。

### removeRenderView

```dart
void removeRenderView(RenderView view)
```

从此绑定中移除此前通过 [addRenderView] 添加的 [RenderView]。

### resetFirstFrameSent

```dart
void resetFirstFrameSent()
```

调用此方法可假装尚未有任何帧被发送到引擎。

这对希望调用 [deferFirstFrame] 和 [allowFirstFrame] 的测试很有用，因为这两个方法只有在尚未有帧被发送到引擎时才会生效。
