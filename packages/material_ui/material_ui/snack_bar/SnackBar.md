---
title: SnackBar
slug: SnackBar-class
---

一条轻量级消息，可选带一个操作按钮，短暂显示在屏幕底部。

要了解更多关于 [SnackBar] 的信息，请参阅 [Flutter YouTube 频道](https://www.youtube.com/watch?v=zpO6n_oZWw0)。

要显示 SnackBar，可调用 `ScaffoldMessenger.of(context).showSnackBar()`，并传入一个描述该消息的 [SnackBar] 实例。

要控制 [SnackBar] 保持可见的时长，可指定 [duration]。

当启用 TalkBack 或 VoiceOver 时，带操作按钮的 SnackBar 不会超时。这由 [AccessibilityFeatures.accessibleNavigation] 控制。

在页面转场期间，[SnackBar] 会平滑地过渡动画到它在另一个页面上的位置。例如，如果 [SnackBar.behavior] 设置为 [SnackBarBehavior.floating]，并且下一个页面有悬浮操作按钮而当前页面没有，[SnackBar] 会平滑地过渡动画到悬浮操作按钮上方。这在返回手势转场时同样适用。

<callout-box>

下面是一个使用 [SnackBarAction] 实现带 [action] 按钮的 [SnackBar] 示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/snack_bar/snack_bar.0.dart#body}

</callout-box>

<callout-box>

下面是一个自定义 [SnackBar] 的示例。它利用 [behavior]、[shape]、[padding]、[width] 和 [duration] 来自定义 [SnackBar] 的位置、外观以及可见时长。

{@macro material_ui.dartpad_guide}

{@example /example/lib/snack_bar/snack_bar.1.dart#body}

</callout-box>

<callout-box>

此示例展示了 [SnackBar] 组件的各个组成部分，包括一个可选图标，并分别以浮动或固定格式呈现。

{@macro material_ui.dartpad_guide}

{@example /example/lib/snack_bar/snack_bar.2.dart#body}

</callout-box>

另请参阅：

- [ScaffoldMessenger.of]，用于获取当前的 [ScaffoldMessengerState]，它负责管理 SnackBar 的显示和动画。
- [ScaffoldMessengerState.showSnackBar]，用于显示 [SnackBar]。
- [ScaffoldMessengerState.removeCurrentSnackBar]，会立即隐藏当前正在显示的 SnackBar（如果有的话），并允许下一个 SnackBar 显示。
- [SnackBarAction]，用于指定要在 SnackBar 上显示的 [action] 按钮。
- [SnackBarThemeData]，用于配置 [SnackBar] 组件的默认属性值。
- <https://material.io/design/components/snackbars.html>

## 构造函数

### new

```dart
const SnackBar({
  super.key,
  required Widget content,
  Color? backgroundColor,
  double? elevation,
  EdgeInsetsGeometry? margin,
  EdgeInsetsGeometry? padding,
  double? width,
  ShapeBorder? shape,
  HitTestBehavior? hitTestBehavior,
  SnackBarBehavior? behavior,
  SnackBarAction? action,
  double? actionOverflowThreshold,
  bool? showCloseIcon,
  Color? closeIconColor,
  Duration duration = _snackBarDisplayDuration,
  bool? persist,
  Animation<double>? animation,
  VoidCallback? onVisible,
  DismissDirection? dismissDirection,
  Clip clipBehavior = Clip.hardEdge,
})
```

创建一个 SnackBar。

[elevation]（阴影高度）必须为 null 或非负数。

## 静态方法

### createAnimationController

```dart
AnimationController createAnimationController({
  required TickerProvider vsync,
  Duration? duration,
  Duration? reverseDuration,
})
```

创建一个动画控制器，可用于驱动 SnackBar 的进入和退出动画。

## 实例属性

### action

（可选）用户可基于该 SnackBar 执行的操作。

例如，SnackBar 可能允许用户撤销触发该 SnackBar 的操作。每个 SnackBar 最多只能有一个操作按钮。

该操作不应是"关闭"或"取消"。

### actionOverflowThreshold

（可选）操作按钮组件宽度换行前的百分比阈值。

必须介于 0 到 1 之间。如果 [action] 的宽度除以 SnackBar 总宽度的比例大于此百分比，[action] 将显示在 [content] 下方。

当值为 0 时，操作按钮始终会换到新的一行。

默认值为 0.25。

### animation

驱动 SnackBar 进入和退出的动画。

### backgroundColor

SnackBar 的背景色。

如果未指定，则使用外围 [SnackBarThemeData.backgroundColor]。如果该值也未指定，浅色主题下默认使用 [ColorScheme.surface] 的深色变体，深色主题下默认使用 [ColorScheme.onSurface]。

### behavior

此属性定义 SnackBar 的行为和位置。

定义 [SnackBar] 应出现在 [Scaffold] 内的位置，以及当该 scaffold 同时包含 [FloatingActionButton] 或 [BottomNavigationBar] 时应如何调整其位置。

如果此属性为 null，则使用外围 [SnackBarThemeData.behavior]。如果该值也为 null，则默认使用 [SnackBarBehavior.fixed]。

如果此值为 [SnackBarBehavior.floating]，该 bar 的长度由 [width] 或 [margin] 决定。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### closeIconColor

关闭图标的可选颜色，当 [showCloseIcon] 为 true 时生效。

如果此属性为 null，则使用外围 [SnackBarThemeData.closeIconColor]。如果该值也为 null，则默认使用 inverse surface。

如果 [closeIconColor] 是 [WidgetStateColor]，则图标颜色会根据操作文本所处的 [WidgetState] 集合进行解析，从而可以为按下、悬停等不同状态设置不同的颜色。

### content

SnackBar 的主要内容。

通常是一个 [Text] 组件。

### dismissDirection

SnackBar 可被关闭的方向。

如果此属性为 null，则使用外围 [SnackBarThemeData.dismissDirection]。如果该值也为 null，则默认使用 [DismissDirection.down]。

### duration

该 SnackBar 应显示的时长。

默认值为 4.0 秒。

另请参阅：

- [ScaffoldMessengerState.removeCurrentSnackBar]，会立即隐藏当前正在显示的 SnackBar（如果有的话），并允许下一个 SnackBar 显示。
- <https://material.io/design/components/snackbars.html>

### elevation

放置该 SnackBar 所在的 z 轴坐标（阴影高度），用于控制 SnackBar 下方阴影的大小。

定义该卡片的 [Material.elevation]（阴影高度）。

如果此属性为 null，则使用外围 [SnackBarThemeData.elevation]。如果该值也为 null，则默认值为 6.0。

### hitTestBehavior

定义 SnackBar 区域（含外边距）在命中测试期间的行为。

如果此属性为 null，且 [margin] 不为 null，或外围 [SnackBarThemeData.insetPadding] 不为 null，则默认使用 [HitTestBehavior.deferToChild]。

关于每种行为的详细说明，请参阅 [HitTestBehavior]。

### margin

环绕该 SnackBar 的空白空间。

此属性仅在 [behavior] 为 [SnackBarBehavior.floating] 时使用。如果指定了 [width]，则不能使用此属性。

如果此属性为 null，则使用外围 [SnackBarThemeData.insetPadding]。如果该值也为 null，则默认值为 `EdgeInsets.fromLTRB(15.0, 5.0, 15.0, 10.0)`。

如果此属性不为 null 且 [hitTestBehavior] 为 null，则 [hitTestBehavior] 默认使用 [HitTestBehavior.deferToChild]。

### onVisible

当该 SnackBar 首次在 [Scaffold] 内可见时调用。

当多个 [Scaffold] 注册到同一个 [ScaffoldMessengerState] 时，[onVisible] 会为每个 scaffold 各调用一次。

另请参阅：

- [ScaffoldMessenger]，为 [Scaffold] 的后代组件管理 [SnackBar]。

### padding

应用于 SnackBar 内容及可选操作按钮的内边距量。

如果此属性为 null，默认内边距值如下：

- [content]
- 上下内边距均为 14。
- 当 [behavior] 为 [SnackBarBehavior.fixed] 时，左内边距为 24；为 [SnackBarBehavior.floating] 时，左内边距为 16。
- 如果没有 [action]，右内边距与起始内边距相同；否则为 0。
- [action]
- 上下内边距均为 14。
- 左右内边距均为 [content] 左内边距的一半。

如果此属性不为 null，内边距如下：

- [content]
- 左、上、下内边距按正常方式赋值。
- 如果没有 [action]，右内边距按正常方式赋值；否则为 0。
- [action]
- 左内边距替换为右内边距的一半。
- 上下内边距按正常方式赋值。
- 右内边距替换为右内边距的 1.5 倍。

### persist

SnackBar 在超时后是保持显示还是自动关闭。

如果为 true，即使超时后，该 SnackBar 仍会保持可见，直到用户点按操作按钮或关闭图标。

如果为 false，该 SnackBar 将在超时后关闭。

如果未提供此属性，但该 SnackBar 的 action 不为 null，该 SnackBar 同样会保持显示。

### shape

该 SnackBar 所在 [Material] 的形状。

定义该 SnackBar 的 [Material.shape]。

如果此属性为 null，则使用外围 [SnackBarThemeData.shape]。如果该值也为 null，则形状取决于 [SnackBarBehavior]。对于 [SnackBarBehavior.fixed]，不指定覆盖形状，因此该 [SnackBar] 为矩形。对于 [SnackBarBehavior.floating]，则使用圆角半径为 4.0 的 [RoundedRectangleBorder]。

### showCloseIcon

（可选）是否包含一个"关闭"图标组件。

点按该图标会关闭该 SnackBar。

### width

该 SnackBar 的宽度。

如果指定了宽度，该 SnackBar 会在可用空间中水平居中。此属性仅在 [behavior] 为 [SnackBarBehavior.floating] 时使用。如果指定了 [margin]，则不能使用此属性。

如果此属性为 null，则使用外围 [SnackBarThemeData.width]。如果该值也为 null，该 SnackBar 会占据除外边距外的全部设备宽度。

## 实例方法

### withAnimation

```dart
SnackBar withAnimation(
  Animation<double> newAnimation, {
  Key? fallbackKey,
})
```

创建此 SnackBar 的一个副本，但其动画已替换为给定的动画。

如果原始 SnackBar 没有 key，新创建的 SnackBar 会使用给定的后备 key。
