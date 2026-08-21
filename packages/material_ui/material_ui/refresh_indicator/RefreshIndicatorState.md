---
title: RefreshIndicatorState
slug: RefreshIndicatorState-class
---

包含 [RefreshIndicator] 的状态。此类可用于以编程方式显示刷新指示器，详见 [show] 方法。

## 实例方法

### show

```dart
Future<void> show({bool atTop = true})
```

显示刷新指示器，并像交互式启动一样运行刷新回调。如果在刷新回调运行期间调用此方法，将静默地不做任何操作。

使用 [GlobalKey<RefreshIndicatorState>] 创建 [RefreshIndicator]，即可引用该 [RefreshIndicatorState]。

此方法返回的 future 会在 [RefreshIndicator.onRefresh] 回调的 future 完成时完成。

如果在 [State] 中等待此函数返回的 future，应在调用 [setState] 之前检查该 state 是否仍处于 [mounted] 状态。

以此方式启动时，刷新指示器与任何实际的滚动视图无关。默认会在顶部显示指示器。若要在底部显示，请将 `atTop` 设置为 false。
