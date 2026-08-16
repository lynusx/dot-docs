---
title: StretchingOverscrollIndicator
slug: StretchingOverscrollIndicator-class
---

一种 Material Design 风格的直观视觉提示，表示滚动视图已发生过度滚动。

[StretchingOverscrollIndicator] 会监听 [ScrollNotification]，以此对 [Scrollable] 的内容进行拉伸。这些通知通常由 [ScrollView]（例如 [ListView] 或 [GridView]）生成。

触发时，[StretchingOverscrollIndicator] 会在显示过度滚动提示之前生成一个 [OverscrollIndicatorNotification]。要阻止该提示显示，可以在该通知上调用 [OverscrollIndicatorNotification.disallowIndicator]。

当 [ThemeData.useMaterial3] 为 true 时，在通常使用这种过度滚动提示的平台（例如 Android）上，会由 [MaterialScrollBehavior.buildOverscrollIndicator] 创建。否则，当 [ThemeData.useMaterial3] 为 false 时，则会改用 [GlowingOverscrollIndicator]。

另请参阅：

- [OverscrollIndicatorNotification]，可用于完全阻止拉伸效果的应用。
- [NotificationListener]，用于监听 [OverscrollIndicatorNotification]。
- [GlowingOverscrollIndicator]，[TargetPlatform.android] 和 [TargetPlatform.fuchsia] 的默认过度滚动提示。

## 构造函数

### new

```dart
const StretchingOverscrollIndicator({
  Key? key,
  required AxisDirection axisDirection,
  ScrollNotificationPredicate notificationPredicate =
      defaultScrollNotificationPredicate,
  Clip clipBehavior = Clip.hardEdge,
  Widget? child,
})
```

创建一个直观的视觉提示，通过对内容应用拉伸变换来表示滚动视图已发生过度滚动。

为使该组件能够显示过度滚动提示，[child] 组件中必须包含一个能生成 [ScrollNotification] 的组件，例如 [ListView] 或 [GridView]。

## 实例属性

### axis

无 setter
{@macro flutter.overscroll.axis}

### axisDirection

{@macro flutter.overscroll.axisDirection}

### child

组件树中位于该组件之下的组件。

过度滚动提示会对该子组件应用拉伸效果。该子组件（及其子树）应当包含 [ScrollNotification] 通知的来源。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### notificationPredicate

{@macro flutter.overscroll.notificationPredicate}
