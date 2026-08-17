---
title: UiKitViewGestureBlockingPolicy
slug: UiKitViewGestureBlockingPolicy-enum
---

如何阻塞平台视图的触摸事件回调和手势识别器。

此枚举取代了引擎中 `FlutterPlugin.h` 里的 `FlutterPlatformViewGestureRecognizersBlockingPolicy` 枚举。

在 iOS 中，手势识别器（`UIGestureRecognizer`）是一个对象，它把识别一系列触摸动作（如点按、捏合或滑动）的逻辑与对该识别结果做出响应的逻辑解耦开来。

当 Flutter 应用嵌入一个 iOS 平台视图（如 `WKWebView`）时，Flutter 框架和原生 iOS 视图都会收到触摸事件。为了避免两个系统同时响应同一次触摸（例如一个滚动手势同时滚动了 Flutter 的 `ListView` 和原生的 `UIScrollView`），当 Flutter 判定应由自身框架处理该手势时，需要一种机制来“阻塞”原生视图的手势识别器。

Flutter 使用两种机制来实现这一点：1. **同步阻塞（命中测试）：** 在触摸初始阶段（`UIResponder.touchesBegan`），Flutter 会执行一次同步命中测试。如果触摸落在视觉上位于该平台视图之上的 Flutter 组件上，Flutter 会立即阻止原生视图接收该触摸。2. **异步阻塞（手势竞技场）：** 如果触摸直接落在平台视图上，Flutter 和原生视图都会开始跟踪该手势。Flutter 的手势竞技场（gesture arena）会判定由哪一方获胜。如果 Flutter 获胜（例如用户正在滚动一个包含该平台视图的 Flutter `ListView`），Flutter 会异步取消原生视图的手势识别器。

默认策略（[fallbackToPluginDefault]，通常会解析为 [eager]）适用于大多数使用场景。但是，一些原生视图（无论来自 Apple 还是第三方）可能存在缺陷：如果被 Flutter 的异步阻塞机制强行取消，其内部手势识别器会卡在一个过期状态里。在这些特定情况下，可能需要把策略改为 [doNotBlockGesture] 或 [waitUntilTouchesEnded]，以规避原生视图的这类缺陷。

更多细节请参见：https://flutter.dev/go/ios-platform-view-touch-gesture-blocking。

## 枚举值

### eager

一旦 Flutter 判定应当阻塞平台视图上的所有 UIGestureRecognizer，就会立即阻塞它们。

此策略采用双重阻塞方案：通过 hitTest 结果实现同步阻塞，并通过框架的手势竞技场实现异步阻塞。使用此策略时，只能保证所有 UIGestureRecognizer 的 `touchesBegan` 方法一定会被调用。

### waitUntilTouchesEnded

Flutter 只在 touchesEnded 被调用之后，才阻塞平台视图上的所有 UIGestureRecognizer。

这会导致平台视图的 UIGestureRecognizer 能看到完整的触摸序列，但永远无法识别出手势（也永远不会触发相应动作）。使用此策略可能导致平台视图错误地接收到本应被阻塞的触摸事件。

### doNotBlockGesture

如果 iOS 引擎判定该命中测试不应由 Flutter 框架处理，则会阻塞平台视图上的所有 UIGestureRecognizer。

与 [eager] 不同，此策略不依赖 Flutter 的手势竞技场。这是为解决平台视图手势识别器卡在过期状态的若干缺陷而采取的变通方案，详见：https://github.com/flutter/flutter/issues/175099。使用此策略可能导致平台视图错误地识别出本应被阻塞的手势。

### fallbackToPluginDefault

回退使用 FlutterPlugin.h 中 `registerViewFactory` 引擎 API 所设置的策略。
