---
title: SchedulerBinding
slug: SchedulerBinding-mixin
---

用于调度运行以下内容的调度器：

- **瞬态回调（transient callbacks）**，由系统的 [dart:ui.PlatformDispatcher.onBeginFrame] 回调触发，用于将应用的行为与系统显示同步。例如，[Ticker] 和 [AnimationController] 就是通过这些回调触发的。

- **持久回调（persistent callbacks）**，由系统的 [dart:ui.PlatformDispatcher.onDrawFrame] 回调触发，用于在瞬态回调执行完毕后更新系统显示。例如，渲染层用它来驱动自己的渲染管线。

- **帧后回调（post-frame callbacks）**，在持久回调之后运行，就在从 [dart:ui.PlatformDispatcher.onDrawFrame] 回调返回之前执行。

- 非渲染任务，在帧与帧之间运行。这些任务被赋予一个优先级，并按照 [schedulingStrategy] 所定的优先级顺序执行。

## 静态属性

### instance

无 setter
当前的 [SchedulerBinding]（如果已创建）。

提供对此 mixin 所暴露功能的访问。使用此 getter 之前必须先初始化该 binding，通常通过调用 [runApp] 或 [WidgetsFlutterBinding.ensureInitialized] 来完成。

## 静态方法

### debugPrintTransientCallbackRegistrationStack

```dart
void debugPrintTransientCallbackRegistrationStack()
```

打印当前瞬态回调注册位置的调用堆栈。

瞬态帧回调是指用 [scheduleFrameCallback] 注册的回调。

在调试模式下、且处于瞬态回调上下文中调用此函数时，会打印出当前瞬态回调的注册位置（即它第一次调用 [scheduleFrameCallback] 的位置）的调用堆栈。

在调试模式下的其他上下文中调用此函数时，会打印一条消息，说明此函数并非在瞬态回调的上下文中被调用。

在发布模式下，此函数不执行任何操作。

要调用此函数，请使用以下代码：

```dart
SchedulerBinding.debugPrintTransientCallbackRegistrationStack();
```

## 实例属性

### currentFrameTimeStamp

无 setter
当前正在处理的帧的时间戳。

此值仅在 [handleBeginFrame] 开始到相应的 [handleDrawFrame] 结束这段期间有效，即仅在一帧正在生成的过程中有效。

### currentSystemFrameTimeStamp

无 setter
引擎为当前正在处理的帧传给 [dart:ui.PlatformDispatcher.onBeginFrame] 的原始时间戳。

与 [currentFrameTimeStamp] 不同，此时间戳既未按纪元（epoch）起始时间做偏移调整，也未按当前纪元中的 [timeDilation] 做缩放。

在大多数平台上，此值或多或少是任意的，通常应当忽略。在 Fuchsia 上，此值对应系统提供的呈现时间（presentation time），可用于确保运行在不同进程中的动画保持同步。

### endOfFrame

无 setter
返回一个在帧完成后完成的 Future。

如果在帧与帧之间调用此属性，必要时会立即调度一帧。如果在帧处理过程中调用此属性，返回的 Future 会在当前帧结束后完成。

如果设备屏幕当前处于关闭状态，此调用可能会等待很长时间，因为屏幕关闭期间不会调度帧。

### framesEnabled

无 setter
调用 [scheduleFrame] 时，当前是否会调度帧。

此值取决于 [lifecycleState] 的值。

### hasScheduledFrame

无 setter
此调度器是否已请求尽快调用 [handleBeginFrame]。

### lifecycleState

无 setter
应用当前是否可见，若可见，当前是否处于可交互状态。

此值由 [handleAppLifecycleStateChanged] 在 [SystemChannels.lifecycle] 通知分发时设置。

监听此值变化的推荐方式是使用 [WidgetsBindingObserver.didChangeAppLifecycleState]，或通过 [AppLifecycleListener] 对象。

### schedulerPhase

无 setter
调度器当前所处的运行阶段。

### schedulingStrategy

用于决定是否运行某个任务的策略。

默认值为 [defaultSchedulingStrategy]。

### transientCallbackCount

无 setter
当前已调度的瞬态帧回调数量。

在一帧开始时，此值会在所有当前已调度的瞬态回调被调用之前重置为零。

暴露此数字主要是为了让测试能够验证：在测试的资源被妥善释放后，不再有意外遗留的瞬态回调仍处于注册状态。

## 实例方法

### addPersistentFrameCallback

```dart
void addPersistentFrameCallback(FrameCallback callback)
```

添加一个持久帧回调。

持久回调在瞬态（非持久）帧回调之后被调用。

此方法**不会**请求新的一帧。从概念上讲，持久帧回调是"开始帧"（begin frame）事件的观察者。由于它们在瞬态帧回调之后执行，因此可以用来驱动渲染管线。

持久帧回调无法取消注册。一旦注册，它们会在应用的整个生命周期内每帧都被调用。

另请参阅：

- [WidgetsBinding.drawFrame]，讲解了使用 Flutter 组件的应用每一帧所经历的各个阶段（以及持久帧回调在这些阶段中所处的位置）。

### addPostFrameCallback

```dart
void addPostFrameCallback(
  FrameCallback callback, {
  String debugLabel = 'callback',
})
```

为此帧的结束调度一个回调。

提供的回调会在一帧结束后立即运行，紧跟在持久帧回调之后（此时主渲染管线已经刷新完毕）。

此方法**不会**请求新的一帧。如果一帧已经在处理中、且帧后回调的执行尚未开始，那么注册的回调会在当前帧结束时执行；否则，注册的回调会在下一帧之后执行（如果确实会有下一帧的话）。

这些回调按照添加的顺序执行。

帧后回调无法取消注册，且只会被调用一次。

在调试模式下，如果 [debugTracePostFrameCallbacks] 设为 true，注册的回调会出现在时间线事件图表中，可以在 [DevTools](https://docs.flutter.dev/tools/devtools) 中查看。此时，`debugLabel` 参数指定该回调在时间线中显示的名称。在性能分析（profile）和发布构建中，帧后回调永远不会被追踪，`debugLabel` 参数会被忽略。

另请参阅：

- [scheduleFrameCallback]，为下一帧的开始注册一个回调。
- [WidgetsBinding.drawFrame]，讲解了使用 Flutter 组件的应用每一帧所经历的各个阶段（以及帧后回调在这些阶段中所处的位置）。

### addTimingsCallback

```dart
void addTimingsCallback(TimingsCallback callback)
```

添加一个 [TimingsCallback]，用于接收引擎发出的 [FrameTiming]。

此 API 使应用能够监控自身的图形性能。来自引擎的数据会被批量打包成 [FrameTiming] 对象的列表：在发布构建中大约每秒上报一次，在调试和性能分析构建中大约每 100ms 上报一次。列表按时间先后升序排列（最早的帧排在最前）。第一帧的时序数据会立即发送，不会被批量打包。

返回的数据可用于捕获丢帧情况（通过检查 [FrameTiming.buildDuration] 或 [FrameTiming.rasterDuration] 是否超出帧预算，例如 60Hz 下的 16ms），也可用于捕获高延迟情况（通过检查 [FrameTiming.totalSpan] 是否超出帧预算）。在 Flutter 引擎对图形更新进行流水线处理（pipelining）的情况下，有可能不丢帧却仍产生超过一帧的延迟，例如因为 [FrameTiming.buildDuration] 与 [FrameTiming.rasterDuration] 之和超出了帧预算。在这种情况下，动画依然流畅，但触摸输入会显得更迟滞。

相比直接使用 [dart:ui.PlatformDispatcher.onReportTimings]，更推荐使用 [addTimingsCallback]，因为 [dart:ui.PlatformDispatcher.onReportTimings] 这个 API 只允许设置一个回调，导致多个库无法同时注册监听器；而此 API 则允许独立注册多个回调。

此 API 是基于 [dart:ui.PlatformDispatcher.onReportTimings] 实现的。在发布构建中，如果没有任何库注册使用此 API，[dart:ui.PlatformDispatcher.onReportTimings] 回调就不会被设置，从而禁用性能追踪，将运行时开销降到几乎为零。当注册了一个或多个回调（即启用状态）时，性能追踪带来的开销大约为每秒 0.01% 的 CPU 占用（在 iPhone 6s 上测得）。

在调试和性能分析构建中，[SchedulerBinding] 自身会注册一个时序回调以更新 [Timeline]。

如果同一个回调被添加两次，它会被执行两次。

另请参阅：

- [removeTimingsCallback]，用于移除通过此方法添加的回调。

### cancelFrameCallbackWithId

```dart
void cancelFrameCallbackWithId(int id)
```

取消具有给定 [id] 的瞬态帧回调。

将给定的回调从帧回调列表中移除。如果已经请求过一帧，此操作不会连带取消那次请求。

瞬态帧回调是指使用 [scheduleFrameCallback] 注册的回调。

### debugAssertNoPendingPerformanceModeRequests

```dart
bool debugAssertNoPendingPerformanceModeRequests(String reason)
```

在调试模式下断言不存在待处理的性能模式请求。

如果存在待处理的性能模式请求，会抛出 [FlutterError]，因为这表明可能存在内存泄漏。

### debugAssertNoTimeDilation

```dart
bool debugAssertNoTimeDilation(String reason)
```

在调试模式下断言不存在人为的时间膨胀（time dilation）。

如果存在这种膨胀，会抛出 [FlutterError]，因为这会导致后续测试也受到影响，从而使测试结果变得不稳定（flaky）。

### debugAssertNoTransientCallbacks

```dart
bool debugAssertNoTransientCallbacks(String reason)
```

断言不存在已注册的瞬态回调；如果存在，会打印它们的注册位置并抛出异常。

瞬态帧回调是指用 [scheduleFrameCallback] 注册的回调。

此方法预期在测试结束时调用（在通常情况下，flutter_test 框架会自动完成这一调用）。

当你预期不应有任何瞬态回调处于注册状态时，可以在 assert 语句中调用此方法，并附带一条希望在检测到瞬态回调时打印的消息：

```dart
assert(SchedulerBinding.instance.debugAssertNoTransientCallbacks(
  'A leak of transient callbacks was detected while doing foo.'
));
```

如果断言被禁用，此方法不做任何事。此方法始终返回 true。

### debugGetRequestedPerformanceMode

```dart
DartPerformanceMode? debugGetRequestedPerformanceMode()
```

返回当前请求的 [DartPerformanceMode]；如果未发起任何请求，则返回 `null`。

此功能仅在调试模式和性能分析模式下受支持，在发布模式下返回 `null`。

### ensureFrameCallbacksRegistered

```dart
void ensureFrameCallbacksRegistered()
```

确保 [PlatformDispatcher.onBeginFrame] 和 [PlatformDispatcher.onDrawFrame] 的回调已注册。

### ensureVisualUpdate

```dart
void ensureVisualUpdate()
```

如果此对象当前不在生成帧，就使用 [scheduleFrame] 调度新的一帧。

调用此方法可确保 [handleDrawFrame] 最终会被调用，除非它已经在进行中。

如果 [schedulerPhase] 为 [SchedulerPhase.transientCallbacks] 或 [SchedulerPhase.midFrameMicrotasks]（因为此时已经在准备一帧），或为 [SchedulerPhase.persistentCallbacks]（因为此时正在实际渲染一帧），此方法不会产生任何效果。如果 [schedulerPhase] 为 [SchedulerPhase.idle]（帧与帧之间）或 [SchedulerPhase.postFrameCallbacks]（一帧结束之后），此方法会调度一帧。

### handleAppLifecycleStateChanged

```dart
void handleAppLifecycleStateChanged(AppLifecycleState state)
```

在应用生命周期状态发生变化时调用。

使用 [WidgetsBindingObserver.didChangeAppLifecycleState] 通知所有观察者。

此方法暴露了来自 [SystemChannels.lifecycle] 的通知。

### handleBeginFrame

```dart
void handleBeginFrame(Duration? rawTimeStamp)
```

由引擎调用，用于让框架准备生成新的一帧。

此函数会调用所有由 [scheduleFrameCallback] 注册的瞬态帧回调，然后返回；接着运行所有已调度的微任务（例如被瞬态帧回调解析的 [Future] 的处理程序），随后调用 [handleDrawFrame] 以继续处理该帧。

如果传入的时间戳为 null，会复用上一帧的时间戳。

要在调试模式下于每帧开始时显示一条横幅信息，可将 [debugPrintBeginFrameBanner] 设为 true。该横幅会通过 [debugPrint] 打印到控制台，内容包含帧编号（每帧递增一）和该帧的时间戳。如果传入的时间戳为 null，则会显示字符串"warm-up frame"（预热帧）而不是时间戳。这样可以区分出框架主动提前推送的帧和引擎响应操作系统"Vsync"信号而请求的帧。

你也可以通过将 [debugPrintEndFrameBanner] 设为 true，在每帧结束时显示一条横幅信息。这样可以区分帧内打印的日志语句和帧间打印的日志语句（例如响应事件或定时器时打印的日志）。

### handleDrawFrame

```dart
void handleDrawFrame()
```

由引擎调用，用于生成新的一帧。

此方法在 [handleBeginFrame] 之后立即被调用。它会调用所有由 [addPersistentFrameCallback] 注册的回调（这些回调通常用于驱动渲染管线），然后调用所有由 [addPostFrameCallback] 注册的回调。

有关处理帧回调时可能有用的调试钩子的讨论，请参阅 [handleBeginFrame]。

### handleEventLoopCallback

```dart
bool handleEventLoopCallback()
```

如果优先级足够高，执行优先级最高的任务。

如果调度器处于 [locked] 状态，或没有剩余任务，返回 false。

其他情况下返回 true，包括因优先级过低而未执行任何任务的情况。

### removeTimingsCallback

```dart
void removeTimingsCallback(TimingsCallback callback)
```

移除此前通过 [addTimingsCallback] 添加的回调。

### requestPerformanceMode

```dart
PerformanceModeRequestHandle? requestPerformanceMode(
  DartPerformanceMode mode,
)
```

请求特定的 [DartPerformanceMode]。

如果因性能模式请求冲突而请求失败，返回 `null`。当两个请求的 [DartPerformanceMode] 类型不同、且此前已经发起过一次明确的性能模式请求时，就认为这两个请求存在冲突。

请求方负责在不再需要该性能模式时调用 [PerformanceModeRequestHandle.dispose]。

### resetEpoch

```dart
void resetEpoch()
```

为时间戳计算方式的一次非单调变化做准备。

从调度器接收到的回调都假定其时间戳是单调递增的。传给 [handleBeginFrame] 的原始时间戳本身是单调的，但调度器可能会为体现 [timeDilation] 而调整这些时间戳。如果不加小心处理，这些调整可能导致时间看起来在倒流。

[resetEpoch] 函数通过将未来时间戳调整所使用的基准时间戳重置为当前值，来确保时间戳保持单调。举例来说，如果 [timeDilation] 减小，[resetEpoch] 不会对自纪元起始以来的整个 [Duration] 进行缩放，而是只对 [resetEpoch] 被调用之后的这段时长进行缩放。

设置 [timeDilation] 会自动调用 [resetEpoch]，你无需自行调用 [resetEpoch]。

### resetInternalState

```dart
void resetInternalState()
```

允许测试框架将生命周期状态和 framesEnabled 重置回它们的初始值。

### scheduleForcedFrame

```dart
void scheduleForcedFrame()
```

通过调用 [dart:ui.PlatformDispatcher.scheduleFrame] 调度新的一帧。

此方法调用后，引擎会调用 [handleBeginFrame]，即使按 [scheduleFrame] 的通常逻辑不会调度帧也是如此（例如即使设备屏幕已关闭）。

框架用此方法在手机旋转时强制以正确的尺寸渲染一帧，以便屏幕重新点亮时能立即呈现尺寸正确的画面。

要在此函数每次调度一帧时都向控制台打印堆栈跟踪，可将 [debugPrintScheduleFrameStacks] 设为 true。

除非确有必要立即调度一帧，否则应优先使用 [scheduleFrame]，因为使用 [scheduleForcedFrame] 会在设备本应空闲时显著增加电量消耗。

如果目标是尽快更新渲染内容（例如应用启动时），可以考虑改用 [scheduleWarmUpFrame]。

### scheduleFrame

```dart
void scheduleFrame()
```

如有必要，通过调用 [dart:ui.PlatformDispatcher.scheduleFrame] 调度新的一帧。

此方法调用后，引擎（最终）会调用 [handleBeginFrame]（此调用可能会被延迟，例如如果设备屏幕已关闭，通常会延迟到屏幕点亮且应用可见时）。在一帧处理过程中调用此方法，会强制调度另一帧，即使当前帧尚未完成也是如此。

已调度的帧会在操作系统发出"Vsync"信号触发时被处理。"Vsync"信号，即垂直同步信号，历史上与显示刷新有关——当时的硬件是通过在两次显示更新之间物理地纵向扫描电子束来实现的。现代硬件的工作原理已经更加精细复杂，但概念上的"Vsync"刷新信号仍然沿用下来，用于指示应用何时应当更新其渲染内容。

要在此函数每次调度一帧时都向控制台打印堆栈跟踪，可将 [debugPrintScheduleFrameStacks] 设为 true。

另请参阅：

- [scheduleForcedFrame]，调度帧时会忽略 [lifecycleState]。
- [scheduleWarmUpFrame]，完全忽略"Vsync"信号，立即触发一帧。

### scheduleFrameCallback

```dart
int scheduleFrameCallback(
  FrameCallback callback, {
  bool rescheduling = false,
  bool scheduleNewFrame = true,
})
```

调度给定的瞬态帧回调。

将给定的回调添加到帧回调列表中，并在 `scheduleNewFrame` 参数为 true 时确保调度一帧。

`scheduleNewFrame` 参数决定是否应调用 [scheduleFrame] 来确保产生新的一帧，默认值为 true。

如果在帧的动画阶段（瞬态帧回调仍在被调用期间）调用此方法，`callback` 会在下一帧被调用，而不是在当前帧。

如果这是一次性注册，可以忽略 `rescheduling` 参数。

如果这是一个每次触发后都会重新注册的回调，那么在重新注册该回调时，应将 `rescheduling` 参数设为 true。此参数在发布构建中没有任何效果，但在调试构建中，它可以确保为该回调保存的堆栈跟踪是回调**首次**注册时的原始堆栈跟踪，而不是回调重新注册时的堆栈跟踪，这样便于追溯某个回调最初被调用的原因。如果 `rescheduling` 为 true，此调用必须处于帧回调的上下文中。

用此方法注册的回调可以用 [cancelFrameCallbackWithId] 取消。

另请参阅：

- [WidgetsBinding.drawFrame]，讲解了使用 Flutter 组件的应用每一帧所经历的各个阶段（以及瞬态帧回调在这些阶段中所处的位置）。

### scheduleTask

```dart
Future<T> scheduleTask(
  TaskCallback<T> task,
  Priority priority, {
  String? debugLabel,
  Flow? flow,
})
```

以给定的 `priority` 调度给定的 `task`。

如果 `task` 返回一个 future，[scheduleTask] 返回的 future 会在前一个 future 被调度完成后完成。否则，[scheduleTask] 返回的 future 会在 `task` 被调度执行后，以 `task` 返回的同一个值完成。

`debugLabel` 和 `flow` 用于向 [Timeline] 上报此任务，以便在性能分析时使用。

## 处理模型

任务会在帧与帧之间按优先级顺序执行，被当前 [schedulingStrategy] 跳过的任务除外。任务应当耗时很短（大约一毫秒以内），以免拖延常规的帧回调。

如果有动画正在运行——例如，一个 [ProgressIndicator] 用来指示有任务待处理——那么优先级低于 [Priority.animation] 的任务将不会运行（至少在使用 [defaultSchedulingStrategy] 的情况下如此；这一行为可以通过 [schedulingStrategy] 配置）。

### scheduleWarmUpFrame

```dart
void scheduleWarmUpFrame()
```

调度一帧尽快运行，而不是等待引擎响应系统的"Vsync"信号来请求帧。

此方法用于应用启动期间，让第一帧（很可能开销较大）多获得几毫秒的运行时间。

在已调度的帧完成之前，会锁定事件分发。

如果已经通过 [scheduleFrame] 或 [scheduleForcedFrame] 调度过一帧，此调用可能会延迟那一帧的处理。

如果已调度的帧已经开始处理，或者已经调用过另一次 [scheduleWarmUpFrame]，此调用会被忽略。

在正常运行中更新显示时，应优先使用 [scheduleFrame]。

## 设计讨论

Flutter 引擎会在收到操作系统的请求时（历史上称为 vsync）提示框架生成帧。但是，在应用启动后（或热重载后）的最初若干毫秒内，这种请求可能还不会发生。为了利用组件树首次配置完成到引擎请求更新之间的这段时间，框架会调度一个**预热帧（warm-up frame）**。

预热帧可能实际上永远不会被渲染出来（因为引擎并未请求它，因此没有有效的绘制上下文），但它会促使框架走完构建、布局、绘制这几个步骤，这些步骤合起来可能耗费数毫秒。这样一来，当引擎真正请求一帧时，大部分工作已经完成，框架只需付出极少的额外工作即可生成该帧。

预热帧会在启动时由 [runApp] 调度，也会在热重载期间由 [RendererBinding.performReassemble] 调度。

当框架因调用 [RendererBinding.allowFirstFrame]（对应此前调用 [RendererBinding.deferFirstFrame] 阻塞了渲染）而被解除阻塞时，也会调度预热帧。
