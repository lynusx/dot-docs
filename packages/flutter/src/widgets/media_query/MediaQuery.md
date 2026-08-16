---
title: MediaQuery
slug: MediaQuery-class
---

建立一个子树，在其中媒体查询会解析为给定的数据。

例如，要获取当前视图的尺寸（例如，包含你的应用的 [FlutterView]），可以使用 [MediaQuery.sizeOf]：`MediaQuery.sizeOf(context)`。

使用特定的方法（例如 [MediaQuery.sizeOf] 或 [MediaQuery.paddingOf]）查询当前媒体数据，会使你的组件在该特定属性发生变化时自动重建。

{@template flutter.widgets.media_query.MediaQuery.useSpecific}
使用 [MediaQuery.of] 进行查询，会使你的组件在 [MediaQueryData] 的_任何_字段发生变化时（例如用户旋转设备时）都自动重建。因此，除非你关心的是整个 [MediaQueryData] 对象的变化，否则建议使用特定的方法（例如：[MediaQuery.sizeOf] 和 [MediaQuery.paddingOf]），因为这样重建效率更高。

如果作用域内没有 [MediaQuery]，那么 [MediaQuery.of] 以及类似 [MediaQuery.sizeOf] 的"...Of"方法都会抛出异常。作为替代，可以使用"maybe-"变体方法（例如 [MediaQuery.maybeOf] 和 [MediaQuery.maybeSizeOf]），当作用域内没有 [MediaQuery] 时，这些方法会返回 null，而不是抛出异常。
{@endtemplate}

{@youtube 560 315 https://www.youtube.com/watch?v=A3WrA4zAaPw}

另请参阅：

- [WidgetsApp] 和 [MaterialApp]，它们会引入一个 [MediaQuery]，并随着当前屏幕指标的变化保持其更新。
- [MediaQueryData]，表示这些指标的数据结构。

## 构造函数

### new

```dart
const MediaQuery({
  Key? key,
  required MediaQueryData data,
  required Widget child,
})
```

创建一个向其后代组件提供 [MediaQueryData] 的组件。

### removePadding

```dart
MediaQuery.removePadding({
  Key? key,
  required BuildContext context,
  bool removeLeft = false,
  bool removeTop = false,
  bool removeRight = false,
  bool removeBottom = false,
  required Widget child,
})
```

创建一个新的 [MediaQuery]，它继承自给定上下文中周围环境的 [MediaQuery]，但会移除指定的内边距。

当组件树中某个组件消费了 [MediaQuery] 的内边距，导致该内边距不再暴露给该组件的后代或同级组件时，应插入这个组件。

[context] 参数所在的作用域内必须存在 [MediaQuery]。

如果 `removeLeft`、`removeTop`、`removeRight` 和 `removeBottom` 这四个参数都为 false（默认值），那么返回的 [MediaQuery] 会原样复用周围环境的 [MediaQueryData]，这样做没有太大意义。

另请参阅：

- [SafeArea]，它既会从 [MediaQuery] 中移除内边距，也会添加一个 [Padding] 组件。
- [MediaQueryData.padding]，[MediaQueryData] 中受影响的属性。
- [MediaQuery.removeViewInsets]，作用相同，但针对的是 [MediaQueryData.viewInsets]。
- [MediaQuery.removeViewPadding]，作用相同，但针对的是 [MediaQueryData.viewPadding]。

### removeViewInsets

```dart
MediaQuery.removeViewInsets({
  Key? key,
  required BuildContext context,
  bool removeLeft = false,
  bool removeTop = false,
  bool removeRight = false,
  bool removeBottom = false,
  required Widget child,
})
```

创建一个新的 [MediaQuery]，它继承自给定上下文中周围环境的 [MediaQuery]，但会移除指定的视图内边距（view insets）。

当组件树中某个组件消费了 [MediaQuery] 的视图内边距，导致该视图内边距不再暴露给该组件的后代或同级组件时，应插入这个组件。

[context] 参数所在的作用域内必须存在 [MediaQuery]。

如果 `removeLeft`、`removeTop`、`removeRight` 和 `removeBottom` 这四个参数都为 false（默认值），那么返回的 [MediaQuery] 会原样复用周围环境的 [MediaQueryData]，这样做没有太大意义。

另请参阅：

- [MediaQueryData.viewInsets]，[MediaQueryData] 中受影响的属性。
- [MediaQuery.removePadding]，作用相同，但针对的是 [MediaQueryData.padding]。
- [MediaQuery.removeViewPadding]，作用相同，但针对的是 [MediaQueryData.viewPadding]。

### removeViewPadding

```dart
MediaQuery.removeViewPadding({
  Key? key,
  required BuildContext context,
  bool removeLeft = false,
  bool removeTop = false,
  bool removeRight = false,
  bool removeBottom = false,
  required Widget child,
})
```

创建一个新的 [MediaQuery]，它继承自给定上下文中周围环境的 [MediaQuery]，但会移除指定的视图内边距（view padding）。

当组件树中某个组件消费了 [MediaQuery] 的视图内边距，导致该视图内边距不再暴露给该组件的后代或同级组件时，应插入这个组件。

[context] 参数所在的作用域内必须存在 [MediaQuery]。

如果 `removeLeft`、`removeTop`、`removeRight` 和 `removeBottom` 这四个参数都为 false（默认值），那么返回的 [MediaQuery] 会原样复用周围环境的 [MediaQueryData]，这样做没有太大意义。

另请参阅：

- [MediaQueryData.viewPadding]，[MediaQueryData] 中受影响的属性。
- [MediaQuery.removePadding]，作用相同，但针对的是 [MediaQueryData.padding]。
- [MediaQuery.removeViewInsets]，作用相同，但针对的是 [MediaQueryData.viewInsets]。

## 静态方法

### accessibleNavigationOf

```dart
bool accessibleNavigationOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.accessibleNavigation]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.accessibleNavigation] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### alwaysUse24HourFormatOf

```dart
bool alwaysUse24HourFormatOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.alwaysUse24HourFormat]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.alwaysUse24HourFormat] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### applyTextStyleOverrides

```dart
Widget applyTextStyleOverrides({
  Key? key,
  required double? lineHeightScaleFactorOverride,
  required double? letterSpacingOverride,
  required double? wordSpacingOverride,
  required double? paragraphSpacingOverride,
  required Widget child,
})
```

将 `child` 包裹在一个 [MediaQuery] 中，并将其 [MediaQueryData.lineHeightScaleFactorOverride]、[MediaQueryData.letterSpacingOverride]、[MediaQueryData.wordSpacingOverride]、[MediaQueryData.paragraphSpacingOverride] 设置为指定的值。

如果某个文本样式覆盖参数为 null（默认值），则更新后的 [MediaQueryData] 中对应的覆盖值会被设为 null。

返回的组件必须插入到已有 [MediaQuery] 组件之下的组件树中。

另请参阅：

- [MediaQueryData.lineHeightScaleFactorOverride]、[MediaQueryData.letterSpacingOverride]、[MediaQueryData.wordSpacingOverride]、[MediaQueryData.paragraphSpacingOverride]，[MediaQueryData] 中受影响的属性。

### boldTextOf

```dart
bool boldTextOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.boldText] 无障碍设置；如果不存在这样的祖先，则返回 false。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.boldText] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### devicePixelRatioOf

```dart
double devicePixelRatioOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.devicePixelRatio]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.devicePixelRatio] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### disableAnimationsOf

```dart
bool disableAnimationsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.disableAnimations]；如果不存在这样的祖先，则返回 false。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.disableAnimations] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### displayCornerRadiiOf

```dart
BorderRadius? displayCornerRadiiOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.displayCornerRadii]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.displayCornerRadii] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### displayFeaturesOf

```dart
List<ui.DisplayFeature> displayFeaturesOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.displayFeatures]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.displayFeatures] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### fromView

```dart
Widget fromView({
  Key? key,
  required FlutterView view,
  required Widget child,
})
```

将 [child] 包裹在一个使用给定 [view] 的数据构建的 [MediaQuery] 中。

这个 [MediaQuery] 是使用周围环境 [MediaQuery] 中与平台相关的数据，以及给定 [view] 中与视图相关的数据构造出来的。如果不存在周围环境的 [MediaQuery]，则会根据给定 [view] 关联的 [PlatformDispatcher] 生成与平台相关的数据。任何通过 [PlatformDispatcher] 暴露的信息都被视为与平台相关。直接暴露在 [FlutterView] 上的数据（不包括其 [FlutterView.platformDispatcher] 属性）被视为与视图相关。

当用于构造该 [MediaQuery] 的任何数据发生变化时，注入的 [MediaQuery] 会自动更新。

### fromWindow

```dart
Widget fromWindow({Key? key, required Widget child})
```

已弃用。请改用 [MediaQuery.fromView]。

这个构造函数是基于单一窗口的假设运作的。为了准备迎接 Flutter 即将推出的多窗口支持，它已被弃用。

由 [MediaQuery.fromView] 取代，后者要求指定构造该 [MediaQuery] 所用的 [FlutterView]。例如，可以通过 [View.of] 从上下文中获取 [FlutterView]，也可以从 [PlatformDispatcher.views] 获取。

### gestureSettingsOf

```dart
DeviceGestureSettings gestureSettingsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.gestureSettings]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.gestureSettings] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### heightOf

```dart
double heightOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.size] 的高度；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.size] 属性的高度发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### highContrastOf

```dart
bool highContrastOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.highContrast]；如果不存在这样的祖先，则返回 false。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.highContrast] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### invertColorsOf

```dart
bool invertColorsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.invertColors]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.invertColors] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### maybeAccessibleNavigationOf

```dart
bool? maybeAccessibleNavigationOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.accessibleNavigation]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.accessibleNavigation] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeAlwaysUse24HourFormatOf

```dart
bool? maybeAlwaysUse24HourFormatOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.alwaysUse24HourFormat]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.alwaysUse24HourFormat] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeBoldTextOf

```dart
bool? maybeBoldTextOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.boldText] 无障碍设置；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.boldText] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeDevicePixelRatioOf

```dart
double? maybeDevicePixelRatioOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.devicePixelRatio]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.devicePixelRatio] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeDisableAnimationsOf

```dart
bool? maybeDisableAnimationsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.disableAnimations]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.disableAnimations] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeDisplayCornerRadiiOf

```dart
BorderRadius? maybeDisplayCornerRadiiOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.displayCornerRadii]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.displayCornerRadii] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeDisplayFeaturesOf

```dart
List<ui.DisplayFeature>? maybeDisplayFeaturesOf(
  BuildContext context,
)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.displayFeatures]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.displayFeatures] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeGestureSettingsOf

```dart
DeviceGestureSettings? maybeGestureSettingsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.gestureSettings]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.gestureSettings] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeHeightOf

```dart
double? maybeHeightOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.size] 的高度；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.size] 属性的高度发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeHighContrastOf

```dart
bool? maybeHighContrastOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.highContrast]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.highContrast] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeInvertColorsOf

```dart
bool? maybeInvertColorsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.invertColors]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.invertColors] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeLetterSpacingOverrideOf

```dart
double? maybeLetterSpacingOverrideOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.letterSpacingOverride]；如果不存在这样的祖先，或平台未指定覆盖值，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.letterSpacingOverride] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeLineHeightScaleFactorOverrideOf

```dart
double? maybeLineHeightScaleFactorOverrideOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.lineHeightScaleFactorOverride]；如果不存在这样的祖先，或平台未指定覆盖值，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.lineHeightScaleFactorOverride] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeNavigationModeOf

```dart
NavigationMode? maybeNavigationModeOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.navigationMode]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.navigationMode] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeOf

```dart
MediaQueryData? maybeOf(BuildContext context)
```

来自最靠近给定上下文的该类实例的数据（如果存在）。

如果你希望允许作用域内没有 [MediaQuery] 的情况，请使用此函数。在通常预期媒体查询一定存在的场景下，建议使用 [MediaQuery.of]。

如果作用域内没有 [MediaQuery]，此函数将返回 null。

你可以使用此函数查询当前 [MediaQueryData] 对象中保存的整套数据。当其中任何信息发生变化时，你的组件都会被安排重建，从而保持组件是最新的。

由于组件通常只需要 [MediaQueryData] 对象属性中的一个子集，建议使用更具体的方法（例如：[MediaQuery.maybeSizeOf] 和 [MediaQuery.maybePaddingOf]），因为这些方法不会在无关属性更新时导致组件重建。

典型用法如下：

```dart
MediaQueryData? mediaQuery = MediaQuery.maybeOf(context);
if (mediaQuery == null) {
  // Do something else instead.
}
```

另请参阅：

- [of]，如果找不到 [MediaQuery] 祖先，它会抛出异常，而不是返回 null。
- [maybeSizeOf] 以及其他用于获取特定值并依赖其变化的特定方法。

### maybeOnOffSwitchLabelsOf

```dart
bool? maybeOnOffSwitchLabelsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.onOffSwitchLabels]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.onOffSwitchLabels] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeOrientationOf

```dart
Orientation? maybeOrientationOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.orientation]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.orientation] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybePaddingOf

```dart
EdgeInsets? maybePaddingOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.padding]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.padding] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeParagraphSpacingOverrideOf

```dart
double? maybeParagraphSpacingOverrideOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.paragraphSpacingOverride]；如果不存在这样的祖先，或平台未指定覆盖值，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.paragraphSpacingOverride] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybePlatformBrightnessOf

```dart
Brightness? maybePlatformBrightnessOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.platformBrightness]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.platformBrightness] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeSizeOf

```dart
Size? maybeSizeOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.size]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.size] 属性发生变化时重建。

{@template flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}
建议使用此函数，而不是直接从 [maybeOf] 返回的 [MediaQueryData] 中获取该属性，因为使用此函数只会在这个特定属性发生变化时才重建 `context`，而不是在_任何_属性发生变化时都重建。
{@endtemplate}

### maybeSupportsAnnounceOf

```dart
bool? maybeSupportsAnnounceOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.supportsAnnounce] 无障碍设置；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.supportsAnnounce] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeSupportsShowingSystemContextMenu

```dart
bool? maybeSupportsShowingSystemContextMenu(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.supportsShowingSystemContextMenu]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.supportsShowingSystemContextMenu] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeSystemGestureInsetsOf

```dart
EdgeInsets? maybeSystemGestureInsetsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.systemGestureInsets]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.systemGestureInsets] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeTextScaleFactorOf

```dart
double? maybeTextScaleFactorOf(BuildContext context)
```

已弃用。将在未来的 Flutter 版本中移除。请改用 [maybeTextScalerOf]。

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.textScaleFactor]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.textScaleFactor] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeTextScalerOf

```dart
TextScaler? maybeTextScalerOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.textScaler]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.textScaler] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeViewInsetsOf

```dart
EdgeInsets? maybeViewInsetsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.viewInsets]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.viewInsets] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeViewPaddingOf

```dart
EdgeInsets? maybeViewPaddingOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.viewPadding]；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.viewPadding] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeWidthOf

```dart
double? maybeWidthOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.size] 的宽度；如果不存在这样的祖先，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.size] 属性的宽度发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeWordSpacingOverrideOf

```dart
double? maybeWordSpacingOverrideOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.wordSpacingOverride]；如果不存在这样的祖先，或平台未指定覆盖值，则返回 null。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.wordSpacingOverride] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### navigationModeOf

```dart
NavigationMode navigationModeOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.navigationMode]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.navigationMode] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### of

```dart
MediaQueryData of(BuildContext context)
```

来自最靠近给定上下文的该类实例的数据。

你可以使用此函数查询当前 [MediaQueryData] 对象中保存的整套数据。当其中任何信息发生变化时，你的组件都会被安排重建，从而保持组件是最新的。

由于组件通常只需要 [MediaQueryData] 对象属性中的一个子集，建议使用更具体的方法（例如：[MediaQuery.sizeOf] 和 [MediaQuery.paddingOf]），因为这些方法不会在无关属性更新时导致组件重建。

典型用法如下：

```dart
MediaQueryData media = MediaQuery.of(context);
```

如果作用域内没有 [MediaQuery]，此方法在发布版本中会抛出 [TypeError] 异常，在调试版本中会抛出一个描述性的 [FlutterError]。

另请参阅：

- [maybeOf]，如果找不到 [MediaQuery] 祖先，它不会抛出异常或触发断言，而是返回 null。
- [sizeOf] 以及其他用于获取特定值并依赖其变化的特定方法。

### onOffSwitchLabelsOf

```dart
bool onOffSwitchLabelsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.onOffSwitchLabels]；如果不存在这样的祖先，则返回 false。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.onOffSwitchLabels] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### orientationOf

```dart
Orientation orientationOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.orientation]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.orientation] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### paddingOf

```dart
EdgeInsets paddingOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.padding]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.padding] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### platformBrightnessOf

```dart
Brightness platformBrightnessOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.platformBrightness]；如果不存在这样的祖先，则返回 [Brightness.light]。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.platformBrightness] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### sizeOf

```dart
Size sizeOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.size]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.size] 属性发生变化时重建。

{@template flutter.widgets.media_query.MediaQuery.dontUseOf}
建议使用此函数，而不是直接从 [of] 返回的 [MediaQueryData] 中获取该属性，因为使用此函数只会在这个特定属性发生变化时才重建 `context`，而不是在_任何_属性发生变化时都重建。
{@endtemplate}

### supportsAnnounceOf

```dart
bool supportsAnnounceOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.supportsAnnounce] 无障碍设置；如果不存在这样的祖先，则返回 false。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.supportsAnnounce] 属性发生变化时重建。这对 supportsAnnounce 来说尤其重要，因为 supportsAnnounce 的变化频率很低。在所有媒体查询数据变化时都重建，与只在 supportsAnnounce 变化时重建，两者之间的性能差异非常显著。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### supportsShowingSystemContextMenu

```dart
bool supportsShowingSystemContextMenu(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.supportsShowingSystemContextMenu]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.supportsShowingSystemContextMenu] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### systemGestureInsetsOf

```dart
EdgeInsets systemGestureInsetsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.systemGestureInsets]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.systemGestureInsets] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### textScaleFactorOf

```dart
double textScaleFactorOf(BuildContext context)
```

已弃用。将在未来的 Flutter 版本中移除。请改用 [maybeTextScalerOf]。

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.textScaleFactor]；如果不存在这样的祖先，则返回 1.0。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.textScaleFactor] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### textScalerOf

```dart
TextScaler textScalerOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.textScaler]；如果不存在这样的祖先，则返回 [TextScaler.noScaling]。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.textScaler] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### viewInsetsOf

```dart
EdgeInsets viewInsetsOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.viewInsets]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.viewInsets] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### viewPaddingOf

```dart
EdgeInsets viewPaddingOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.viewPadding]；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.viewPadding] 属性发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### widthOf

```dart
double widthOf(BuildContext context)
```

返回最近的 [MediaQuery] 祖先的 [MediaQueryData.size] 的宽度；如果不存在这样的祖先，则抛出异常。

使用此方法会使给定的 [context] 在祖先 [MediaQuery] 的 [MediaQueryData.size] 属性的宽度发生变化时重建。

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### withClampedTextScaling

```dart
Widget withClampedTextScaling({
  Key? key,
  double minScaleFactor = 0.0,
  double maxScaleFactor = double.infinity,
  required Widget child,
})
```

将 `child` 包裹在一个 [MediaQuery] 中，并对当前的 [MediaQueryData.textScaler] 应用 [TextScaler.clamp]。

返回的组件必须插入到已有 [MediaQuery] 组件之下的组件树中。

这是一个便捷函数，用于将缩放后的文本大小限制在 `[minScaleFactor * fontSize, maxScaleFactor * fontSize]` 范围内（例如，用于防止过度的文本缩放破坏 UI）。当 `minScaleFactor` 等于 `maxScaleFactor` 时，scaler 会变为 `TextScaler.linear(minScaleFactor)`。

### withNoTextScaling

```dart
Widget withNoTextScaling({Key? key, required Widget child})
```

将 `child` 包裹在一个 [MediaQuery] 中，并将其 [MediaQueryData.textScaler] 设置为 [TextScaler.noScaling]。

返回的组件必须插入到已有 [MediaQuery] 组件之下的组件树中。

这可以用于防止例如图标字体随用户调整平台文本缩放值而缩放。

## 实例属性

### data

包含关于当前媒体的信息。

例如，[MediaQueryData.size] 属性包含当前窗口的宽度和高度。
