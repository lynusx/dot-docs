---
title: WidgetStatesController
slug: WidgetStatesController-class
---

管理一组 [WidgetState] 并在其变化时通知监听器。

供暴露其内部状态的组件使用，以便扩展能够添加对其他状态的支持。参见 [TextButton] 的示例。

该控制器的 [value] 是其当前的状态集合。每当 [value] 发生变化时，都会通知监听器。[value] 只应通过 [update] 修改，不应直接修改。

该控制器的 [value] 表示组件的视觉属性（通常是 [WidgetStateProperty] 值）据以解析的状态集合，它*并不是*组件的内在状态。组件需要自行确保控制器的 [value] 与其内在状态保持一致。例如，不能通过向控制器添加 [WidgetState.focused] 来为组件请求键盘焦点。当组件获得或失去焦点时，它会 [update] 其控制器的 [value] 并通知监听器状态已变化。

在 [WidgetStatesController] 的监听器中调用 `setState` 时，应使用 [SchedulerBinding.addPostFrameCallback] 将该调用延迟到帧渲染完成之后。通常建议使用 [SchedulerBinding.addPostFrameCallback]，因为一些依赖 [WidgetStatesController] 的组件可能会在其 build 方法中调用 [update]。在这种情况下，若监听器在构建阶段调用 `setState` 会导致错误。

另请参阅：

- [MaterialStatesController]，`WidgetStatesController` 的 Material 专用版本。

## 构造函数

### new

```dart
WidgetStatesController([Set<WidgetState>? value])
```

创建一个 WidgetStatesController。

## 实例方法

### update

```dart
void update(WidgetState state, bool add)
```

若 [add] 为 true，则将 [state] 添加到 [value] 中，否则将其移除；若 [value] 发生变化则通知监听器。
