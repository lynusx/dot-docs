---
title: RenderAbstractLayoutBuilderMixin
slug: RenderAbstractLayoutBuilderMixin-mixin
---

为具有相同 `LayoutInfoType` 的 [AbstractLayoutBuilder] 所创建的 [RenderObject] 提供的通用 mixin。

提供了 [layoutCallback] 的实现，该实现会在需要时调用 [AbstractLayoutBuilder] 的 builder 回调。

实现者可以重写 [layoutInfo] 的实现，返回一个可以在 [layoutCallback]（该方法在 [performLayout] 中被调用）里安全访问的值。默认的 [layoutInfo] 会返回传入的 [Constraints]。

该 mixin 用于取代 [RenderConstrainedLayoutBuilder]。

## 实例属性

### layoutInfo

无 setter
调用 [AbstractLayoutBuilder.builder] 回调时所使用的信息。

这通常是仅在 [performLayout] 中才能获取到的信息，常规的 [Builder] 组件无法访问这类信息，例如作为默认值的、传入的 [Constraints]。

## 实例方法

### layoutCallback

```dart
void layoutCallback()
```

重写
调用通过 [AbstractLayoutBuilder] 提供的 builder 回调，并在需要时重建 [AbstractLayoutBuilder] 的组件树。

如果自上次调用该方法以来 [layoutInfo] 没有发生变化，并且组件重建时 [AbstractLayoutBuilder.updateShouldRebuild] 返回了 `false`，则不会执行任何进一步操作。

该方法通常应在类的 [performLayout] 实现中尽早调用，即在进行任何布局工作之前调用。
