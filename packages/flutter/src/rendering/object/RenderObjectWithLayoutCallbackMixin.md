---
title: RenderObjectWithLayoutCallbackMixin
slug: RenderObjectWithLayoutCallbackMixin-mixin
---

用于管理带有 [layoutCallback] 的 [RenderObject] 的 mixin：如果通过 [scheduleLayoutCallback] 进行了调度，[layoutCallback] 将在此 [RenderObject] 的布局过程中被调用。

布局回调通常是一个在 [RenderObject] 布局过程中修改该 [RenderObject] 渲染子树的回调。当祖先 [RenderObject] 在其 [performLayout] 实现中选择跳过对此 [RenderObject] 的布局时（例如出于性能考虑，[Overlay] 可能会跳过对处于离屏状态的 [OverlayEntry] 的布局，同时仍将其保留在树中），由于不会调用 [layout] 方法，通常也就不会调用 [layoutCallback]。当 [layoutCallback] 涉及重建脏组件时（最典型的是 [LayoutBuilder] 组件），这种情况并不理想。与渲染子树不同，组件树中所有脏组件（即使是屏幕外的）通常都必须被重建。此 mixin 确保一旦完成调度，即使被祖先 [RenderObject] 跳过，[layoutCallback] 方法仍会被调用，除非此 [RenderObject] 从未进行过布局。

子类不得直接调用布局回调，而应在 [performLayout] 实现中调用 [runLayoutCallback]。

另请参阅：

- 使用此 mixin 的 [LayoutBuilder] 和 [SliverLayoutBuilder]。

## 实例方法

### layoutCallback

```dart
void layoutCallback()
```

在 [performLayout] 期间调用的布局回调。

不应直接调用此方法，而应在 [performLayout] 实现中调用 [runLayoutCallback]。此回调会通过 [invokeLayoutCallback] 被调用。

### runLayoutCallback

```dart
void runLayoutCallback()
```

通过 [invokeLayoutCallback] 调用 [layoutCallback]。

必须在 [performLayout] 中调用此方法，通常应尽早在执行任何布局工作之前调用，以避免重新弄脏任何子 [RenderObject]。

### scheduleLayoutCallback

```dart
void scheduleLayoutCallback()
```

通知框架布局回调已更新，必须在此 [RenderObject] 准备好进行布局时再次调用，即使祖先 [RenderObject] 选择跳过对此渲染子树的布局也是如此。
