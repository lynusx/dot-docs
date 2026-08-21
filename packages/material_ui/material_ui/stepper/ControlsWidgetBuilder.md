---
title: ControlsWidgetBuilder
slug: ControlsWidgetBuilder-typedef
---

```dart
typedef ControlsWidgetBuilder =
    Widget Function(BuildContext context, ControlsDetails details)
```

根据 `onStepContinue` 和 `onStepCancel` 这两个回调创建一个组件的构建器。

由 [Stepper.controlsBuilder] 使用。

另请参阅：

- [WidgetBuilder]，与它类似，但只接受一个 [BuildContext]。
