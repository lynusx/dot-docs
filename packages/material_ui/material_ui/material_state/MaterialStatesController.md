---
title: MaterialStatesController
slug: MaterialStatesController-typedef
---

```dart
@Deprecated(
  'Use WidgetStatesController instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStatesController = WidgetStatesController
```

管理一组 [MaterialState]，并在发生变化时通知监听器。

供那些为了让扩展能够支持额外状态而暴露其内部状态的组件使用。示例请参阅 [TextButton]。

控制器的 [value] 是其当前的状态集合。每当 [value] 发生变化时，都会通知监听器。应始终通过 [update] 来更改 [value]，不应直接修改它。

控制器的 [value] 表示组件的可视属性（通常是 [MaterialStateProperty] 值）据以解析的状态集合。它并 _不是_ 组件的固有状态。组件自身负责确保控制器的 [value] 能够跟踪其固有状态。例如，不能通过向控制器添加 [WidgetState.focused] 来为组件请求键盘焦点。当组件获得或失去焦点时，它会 [update] 其控制器的 [value] 并通知监听器发生了变化。

在 [MaterialStatesController] 的监听器中调用 `setState` 时，应使用 [SchedulerBinding.addPostFrameCallback] 将该调用延迟到当前帧渲染完成之后。通常建议使用 [SchedulerBinding.addPostFrameCallback]，因为某些依赖 [MaterialStatesController] 的组件可能会在其 build 方法中调用 [update]。在这种情况下，如果监听器在构建阶段调用 `setState`，就会引发错误。

另请参阅：

- [WidgetStatesController]，非 Material 版本，可与 `MaterialStatesController` 互换使用。
