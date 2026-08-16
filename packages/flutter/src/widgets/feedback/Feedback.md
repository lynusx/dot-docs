---
title: Feedback
slug: Feedback-class
---

为特定操作提供特定于平台的声音和/或触觉反馈。

例如，要在按钮被点击时播放 Android 上典型的点击音效，可调用 [forTap]。要在长按某个元素时触发 Android 特有的振动效果，可调用 [forLongPress]。另外，你也可以将 [GestureDetector.onTap] 或 [GestureDetector.onLongPress] 回调用 [wrapForTap] 或 [wrapForLongPress] 包裹起来，以达到相同效果（见下方示例代码）。

由于必须提供 [BuildContext]，该类中的所有方法通常都是从 [StatelessWidget.build] 方法内部，或从某个 [State] 的方法中调用的。

{@tool snippet}

要在执行实际回调之前触发特定于平台的反馈：

```dart
class WidgetWithWrappedHandler extends StatelessWidget {
  const WidgetWithWrappedHandler({super.key});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: Feedback.wrapForTap(_onTapHandler, context),
      onLongPress: Feedback.wrapForLongPress(_onLongPressHandler, context),
      child: const Text('X'),
    );
  }

  void _onTapHandler() {
    // Respond to tap.
  }

  void _onLongPressHandler() {
    // Respond to long press.
  }
}
```

{@end-tool}
{@tool snippet}

另外，你也可以直接在点击或长按处理函数中调用 [forTap] 或 [forLongPress]：

```dart
class WidgetWithExplicitCall extends StatelessWidget {
  const WidgetWithExplicitCall({super.key});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: () {
        // Do some work (e.g. check if the tap is valid)
        Feedback.forTap(context);
        // Do more work (e.g. respond to the tap)
      },
      onLongPress: () {
        // Do some work (e.g. check if the long press is valid)
        Feedback.forLongPress(context);
        // Do more work (e.g. respond to the long press)
      },
      child: const Text('X'),
    );
  }
}
```

{@end-tool}

## 静态方法

### forLongPress

```dart
Future<void> forLongPress(BuildContext context)
```

为长按操作提供特定于平台的反馈。

在 Android 上会触发该平台典型的振动。在 iOS 上会触发一次重触觉反馈（heavy-impact haptic feedback），并伴随系统点击音效——这是在运行 iOS 17.5 版本的实体 iPhone 15 Pro 上观察到的默认行为。

另请参阅：

- [wrapForLongPress]，用于在执行 [GestureLongPressCallback] 之前触发特定于平台的反馈。

### forTap

```dart
Future<void> forTap(BuildContext context)
```

为点击操作提供特定于平台的反馈。

在 Android 上会播放系统点击音效。在 iOS 上此操作为空操作（no-op）。

另请参阅：

- [wrapForTap]，用于在执行 [GestureTapCallback] 之前触发特定于平台的反馈。

### wrapForLongPress

```dart
GestureLongPressCallback? wrapForLongPress(
  GestureLongPressCallback? callback,
  BuildContext context,
)
```

包裹一个 [GestureLongPressCallback]，使其在执行所提供的回调之前，先为长按操作提供特定于平台的反馈。

在 Android 上会触发该平台典型的振动。在 iOS 上会触发一次重触觉反馈，并伴随系统点击音效——这是在运行 iOS 17.5 版本的实体 iPhone 15 Pro 上观察到的默认行为。

另请参阅：

- [forLongPress]，仅触发特定于平台的反馈，而不包裹 [GestureLongPressCallback]。

### wrapForTap

```dart
GestureTapCallback? wrapForTap(
  GestureTapCallback? callback,
  BuildContext context,
)
```

包裹一个 [GestureTapCallback]，使其在执行所提供的回调之前，先为点击操作提供特定于平台的反馈。

在 Android 上会播放该平台典型的系统点击音效。在 iOS 上此操作为空操作，因为该平台通常不为点击操作提供反馈。

另请参阅：

- [forTap]，仅触发特定于平台的反馈，而不包裹 [GestureTapCallback]。
