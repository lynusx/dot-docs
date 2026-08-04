---
title: MediaQuery
slug: MediaQuery-class
---

Establishes a subtree in which media queries resolve to the given data.

For example, to learn the size of the current view (e.g., the [FlutterView] containing your app), you can use [MediaQuery.sizeOf]: `MediaQuery.sizeOf(context)`.

Querying the current media using specific methods (for example, [MediaQuery.sizeOf] or [MediaQuery.paddingOf]) will cause your widget to rebuild automatically whenever that specific property changes.

{@template flutter.widgets.media_query.MediaQuery.useSpecific}
Querying using [MediaQuery.of] will cause your widget to rebuild automatically whenever _any_ field of the [MediaQueryData] changes (e.g., if the user rotates their device). Therefore, unless you are concerned with the entire [MediaQueryData] object changing, prefer using the specific methods (for example: [MediaQuery.sizeOf] and [MediaQuery.paddingOf]), as it will rebuild more efficiently.

If no [MediaQuery] is in scope then [MediaQuery.of] and the "...Of" methods similar to [MediaQuery.sizeOf] will throw an exception. Alternatively, the "maybe-" variant methods (such as [MediaQuery.maybeOf] and [MediaQuery.maybeSizeOf]) can be used, which return null, instead of throwing, when no [MediaQuery] is in scope.
{@endtemplate}

{@youtube 560 315 https://www.youtube.com/watch?v=A3WrA4zAaPw}

See also:

- [WidgetsApp] and [MaterialApp], which introduce a [MediaQuery] and keep it up to date with the current screen metrics as they change.
- [MediaQueryData], the data structure that represents the metrics.

## 构造函数

### new

```dart
const MediaQuery({
  Key? key,
  required MediaQueryData data,
  required Widget child,
})
```

Creates a widget that provides [MediaQueryData] to its descendants.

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

Creates a new [MediaQuery] that inherits from the ambient [MediaQuery] from the given context, but removes the specified padding.

This should be inserted into the widget tree when the [MediaQuery] padding is consumed by a widget in such a way that the padding is no longer exposed to the widget's descendants or siblings.

The [context] argument must have a [MediaQuery] in scope.

If all four of the `removeLeft`, `removeTop`, `removeRight`, and `removeBottom` arguments are false (the default), then the returned [MediaQuery] reuses the ambient [MediaQueryData] unmodified, which is not particularly useful.

See also:

- [SafeArea], which both removes the padding from the [MediaQuery] and adds a [Padding] widget.
- [MediaQueryData.padding], the affected property of the [MediaQueryData].
- [MediaQuery.removeViewInsets], the same thing but for [MediaQueryData.viewInsets].
- [MediaQuery.removeViewPadding], the same thing but for [MediaQueryData.viewPadding].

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

Creates a new [MediaQuery] that inherits from the ambient [MediaQuery] from the given context, but removes the specified view insets.

This should be inserted into the widget tree when the [MediaQuery] view insets are consumed by a widget in such a way that the view insets are no longer exposed to the widget's descendants or siblings.

The [context] argument must have a [MediaQuery] in scope.

If all four of the `removeLeft`, `removeTop`, `removeRight`, and `removeBottom` arguments are false (the default), then the returned [MediaQuery] reuses the ambient [MediaQueryData] unmodified, which is not particularly useful.

See also:

- [MediaQueryData.viewInsets], the affected property of the [MediaQueryData].
- [MediaQuery.removePadding], the same thing but for [MediaQueryData.padding].
- [MediaQuery.removeViewPadding], the same thing but for [MediaQueryData.viewPadding].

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

Creates a new [MediaQuery] that inherits from the ambient [MediaQuery] from the given context, but removes the specified view padding.

This should be inserted into the widget tree when the [MediaQuery] view padding is consumed by a widget in such a way that the view padding is no longer exposed to the widget's descendants or siblings.

The [context] argument must have a [MediaQuery] in scope.

If all four of the `removeLeft`, `removeTop`, `removeRight`, and `removeBottom` arguments are false (the default), then the returned [MediaQuery] reuses the ambient [MediaQueryData] unmodified, which is not particularly useful.

See also:

- [MediaQueryData.viewPadding], the affected property of the [MediaQueryData].
- [MediaQuery.removePadding], the same thing but for [MediaQueryData.padding].
- [MediaQuery.removeViewInsets], the same thing but for [MediaQueryData.viewInsets].

## 静态方法

### accessibleNavigationOf

```dart
bool accessibleNavigationOf(BuildContext context)
```

Returns [MediaQueryData.accessibleNavigation] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.accessibleNavigation] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### alwaysUse24HourFormatOf

```dart
bool alwaysUse24HourFormatOf(BuildContext context)
```

Returns [MediaQueryData.alwaysUse24HourFormat] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.alwaysUse24HourFormat] property of the ancestor [MediaQuery] changes.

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

Wraps the `child` in a [MediaQuery] with its [MediaQueryData.lineHeightScaleFactorOverride], [MediaQueryData.letterSpacingOverride], [MediaQueryData.wordSpacingOverride], [MediaQueryData.paragraphSpacingOverride] set to the specified values.

If a text style override argument is null (the default), then the corresponding override in the updated [MediaQueryData] is set to null.

The returned widget must be inserted in a widget tree below an existing [MediaQuery] widget.

See also:

- [MediaQueryData.lineHeightScaleFactorOverride], [MediaQueryData.letterSpacingOverride], [MediaQueryData.wordSpacingOverride], [MediaQueryData.paragraphSpacingOverride], the affected properties of the [MediaQueryData].

### boldTextOf

```dart
bool boldTextOf(BuildContext context)
```

Returns the [MediaQueryData.boldText] accessibility setting for the nearest [MediaQuery] ancestor or false, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.boldText] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### devicePixelRatioOf

```dart
double devicePixelRatioOf(BuildContext context)
```

Returns [MediaQueryData.devicePixelRatio] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.devicePixelRatio] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### disableAnimationsOf

```dart
bool disableAnimationsOf(BuildContext context)
```

Returns [MediaQueryData.disableAnimations] for the nearest [MediaQuery] ancestor or false, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.disableAnimations] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### displayCornerRadiiOf

```dart
BorderRadius? displayCornerRadiiOf(BuildContext context)
```

Returns [MediaQueryData.displayCornerRadii] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.displayCornerRadii] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### displayFeaturesOf

```dart
List<ui.DisplayFeature> displayFeaturesOf(BuildContext context)
```

Returns [MediaQueryData.displayFeatures] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.displayFeatures] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### fromView

```dart
Widget fromView({
  Key? key,
  required FlutterView view,
  required Widget child,
})
```

Wraps the [child] in a [MediaQuery] which is built using data from the provided [view].

The [MediaQuery] is constructed using the platform-specific data of the surrounding [MediaQuery] and the view-specific data of the provided [view]. If no surrounding [MediaQuery] exists, the platform-specific data is generated from the [PlatformDispatcher] associated with the provided [view]. Any information that's exposed via the [PlatformDispatcher] is considered platform-specific. Data exposed directly on the [FlutterView] (excluding its [FlutterView.platformDispatcher] property) is considered view-specific.

The injected [MediaQuery] automatically updates when any of the data used to construct it changes.

### fromWindow

```dart
Widget fromWindow({Key? key, required Widget child})
```

Deprecated. Use [MediaQuery.fromView] instead.

This constructor was operating on a single window assumption. In preparation for Flutter's upcoming multi-window support, it has been deprecated.

Replaced by [MediaQuery.fromView], which requires specifying the [FlutterView] the [MediaQuery] is constructed for. The [FlutterView] can, for example, be obtained from the context via [View.of] or from [PlatformDispatcher.views].

### gestureSettingsOf

```dart
DeviceGestureSettings gestureSettingsOf(BuildContext context)
```

Returns [MediaQueryData.gestureSettings] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.gestureSettings] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### heightOf

```dart
double heightOf(BuildContext context)
```

Returns height of [MediaQueryData.size] from the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the height of [MediaQueryData.size] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### highContrastOf

```dart
bool highContrastOf(BuildContext context)
```

Returns [MediaQueryData.highContrast] for the nearest [MediaQuery] ancestor or false, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.highContrast] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### invertColorsOf

```dart
bool invertColorsOf(BuildContext context)
```

Returns [MediaQueryData.invertColors] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.invertColors] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### maybeAccessibleNavigationOf

```dart
bool? maybeAccessibleNavigationOf(BuildContext context)
```

Returns [MediaQueryData.accessibleNavigation] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.accessibleNavigation] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeAlwaysUse24HourFormatOf

```dart
bool? maybeAlwaysUse24HourFormatOf(BuildContext context)
```

Returns [MediaQueryData.alwaysUse24HourFormat] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.alwaysUse24HourFormat] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeBoldTextOf

```dart
bool? maybeBoldTextOf(BuildContext context)
```

Returns the [MediaQueryData.boldText] accessibility setting for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.boldText] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeDevicePixelRatioOf

```dart
double? maybeDevicePixelRatioOf(BuildContext context)
```

Returns [MediaQueryData.devicePixelRatio] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.devicePixelRatio] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeDisableAnimationsOf

```dart
bool? maybeDisableAnimationsOf(BuildContext context)
```

Returns [MediaQueryData.disableAnimations] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.disableAnimations] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeDisplayCornerRadiiOf

```dart
BorderRadius? maybeDisplayCornerRadiiOf(BuildContext context)
```

Returns [MediaQueryData.displayCornerRadii] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.displayCornerRadii] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeDisplayFeaturesOf

```dart
List<ui.DisplayFeature>? maybeDisplayFeaturesOf(
  BuildContext context,
)
```

Returns [MediaQueryData.displayFeatures] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.displayFeatures] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeGestureSettingsOf

```dart
DeviceGestureSettings? maybeGestureSettingsOf(BuildContext context)
```

Returns [MediaQueryData.gestureSettings] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.gestureSettings] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeHeightOf

```dart
double? maybeHeightOf(BuildContext context)
```

Returns height of [MediaQueryData.size] from the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the height of [MediaQueryData.size] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeHighContrastOf

```dart
bool? maybeHighContrastOf(BuildContext context)
```

Returns [MediaQueryData.highContrast] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.highContrast] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeInvertColorsOf

```dart
bool? maybeInvertColorsOf(BuildContext context)
```

Returns [MediaQueryData.invertColors] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.invertColors] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeLetterSpacingOverrideOf

```dart
double? maybeLetterSpacingOverrideOf(BuildContext context)
```

Returns the [MediaQueryData.letterSpacingOverride] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists or if the platform has not specified an override.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.letterSpacingOverride] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeLineHeightScaleFactorOverrideOf

```dart
double? maybeLineHeightScaleFactorOverrideOf(BuildContext context)
```

Returns the [MediaQueryData.lineHeightScaleFactorOverride] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists or if the platform has not specified an override.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.lineHeightScaleFactorOverride] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeNavigationModeOf

```dart
NavigationMode? maybeNavigationModeOf(BuildContext context)
```

Returns [MediaQueryData.navigationMode] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.navigationMode] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeOf

```dart
MediaQueryData? maybeOf(BuildContext context)
```

The data from the closest instance of this class that encloses the given context, if any.

Use this function if you want to allow situations where no [MediaQuery] is in scope. Prefer using [MediaQuery.of] in situations where a media query is always expected to exist.

If there is no [MediaQuery] in scope, then this function will return null.

You can use this function to query the entire set of data held in the current [MediaQueryData] object. When any of that information changes, your widget will be scheduled to be rebuilt, keeping your widget up-to-date.

Since it is typical that the widget only requires a subset of properties of the [MediaQueryData] object, prefer using the more specific methods (for example: [MediaQuery.maybeSizeOf] and [MediaQuery.maybePaddingOf]), as those methods will not cause a widget to rebuild when unrelated properties are updated.

Typical usage is as follows:

```dart
MediaQueryData? mediaQuery = MediaQuery.maybeOf(context);
if (mediaQuery == null) {
  // Do something else instead.
}
```

See also:

- [of], which will throw if it doesn't find a [MediaQuery] ancestor, instead of returning null.
- [maybeSizeOf] and other specific methods for retrieving and depending on changes of a specific value.

### maybeOnOffSwitchLabelsOf

```dart
bool? maybeOnOffSwitchLabelsOf(BuildContext context)
```

Returns [MediaQueryData.onOffSwitchLabels] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.onOffSwitchLabels] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeOrientationOf

```dart
Orientation? maybeOrientationOf(BuildContext context)
```

Returns [MediaQueryData.orientation] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.orientation] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybePaddingOf

```dart
EdgeInsets? maybePaddingOf(BuildContext context)
```

Returns [MediaQueryData.padding] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.padding] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeParagraphSpacingOverrideOf

```dart
double? maybeParagraphSpacingOverrideOf(BuildContext context)
```

Returns the [MediaQueryData.paragraphSpacingOverride] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists or if the platform has not specified an override.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.paragraphSpacingOverride] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybePlatformBrightnessOf

```dart
Brightness? maybePlatformBrightnessOf(BuildContext context)
```

Returns [MediaQueryData.platformBrightness] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.platformBrightness] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeSizeOf

```dart
Size? maybeSizeOf(BuildContext context)
```

Returns [MediaQueryData.size] from the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.size] property of the ancestor [MediaQuery] changes.

{@template flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}
Prefer using this function over getting the attribute directly from the [MediaQueryData] returned from [maybeOf], because using this function will only rebuild the `context` when this specific attribute changes, not when _any_ attribute changes.
{@endtemplate}

### maybeSupportsAnnounceOf

```dart
bool? maybeSupportsAnnounceOf(BuildContext context)
```

Returns the [MediaQueryData.supportsAnnounce] accessibility setting for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.supportsAnnounce] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeSupportsShowingSystemContextMenu

```dart
bool? maybeSupportsShowingSystemContextMenu(BuildContext context)
```

Returns [MediaQueryData.supportsShowingSystemContextMenu] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.supportsShowingSystemContextMenu] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeSystemGestureInsetsOf

```dart
EdgeInsets? maybeSystemGestureInsetsOf(BuildContext context)
```

Returns [MediaQueryData.systemGestureInsets] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.systemGestureInsets] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeTextScaleFactorOf

```dart
double? maybeTextScaleFactorOf(BuildContext context)
```

Deprecated. Will be removed in a future version of Flutter. Use [maybeTextScalerOf] instead.

Returns [MediaQueryData.textScaleFactor] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.textScaleFactor] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeTextScalerOf

```dart
TextScaler? maybeTextScalerOf(BuildContext context)
```

Returns the [MediaQueryData.textScaler] for the nearest [MediaQuery] ancestor or null if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.textScaler] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeViewInsetsOf

```dart
EdgeInsets? maybeViewInsetsOf(BuildContext context)
```

Returns [MediaQueryData.viewInsets] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.viewInsets] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeViewPaddingOf

```dart
EdgeInsets? maybeViewPaddingOf(BuildContext context)
```

Returns [MediaQueryData.viewPadding] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.viewPadding] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeWidthOf

```dart
double? maybeWidthOf(BuildContext context)
```

Returns width of [MediaQueryData.size] from the nearest [MediaQuery] ancestor or null, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the width of [MediaQueryData.size] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### maybeWordSpacingOverrideOf

```dart
double? maybeWordSpacingOverrideOf(BuildContext context)
```

Returns the [MediaQueryData.wordSpacingOverride] for the nearest [MediaQuery] ancestor or null, if no such ancestor exists or if the platform has not specified an override.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.wordSpacingOverride] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseMaybeOf}

### navigationModeOf

```dart
NavigationMode navigationModeOf(BuildContext context)
```

Returns [MediaQueryData.navigationMode] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.navigationMode] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### of

```dart
MediaQueryData of(BuildContext context)
```

The data from the closest instance of this class that encloses the given context.

You can use this function to query the entire set of data held in the current [MediaQueryData] object. When any of that information changes, your widget will be scheduled to be rebuilt, keeping your widget up-to-date.

Since it is typical that the widget only requires a subset of properties of the [MediaQueryData] object, prefer using the more specific methods (for example: [MediaQuery.sizeOf] and [MediaQuery.paddingOf]), as those methods will not cause a widget to rebuild when unrelated properties are updated.

Typical usage is as follows:

```dart
MediaQueryData media = MediaQuery.of(context);
```

If there is no [MediaQuery] in scope, this method will throw a [TypeError] exception in release builds, and throw a descriptive [FlutterError] in debug builds.

See also:

- [maybeOf], which doesn't throw or assert if it doesn't find a [MediaQuery] ancestor. It returns null instead.
- [sizeOf] and other specific methods for retrieving and depending on changes of a specific value.

### onOffSwitchLabelsOf

```dart
bool onOffSwitchLabelsOf(BuildContext context)
```

Returns [MediaQueryData.onOffSwitchLabels] for the nearest [MediaQuery] ancestor or false, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.onOffSwitchLabels] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### orientationOf

```dart
Orientation orientationOf(BuildContext context)
```

Returns [MediaQueryData.orientation] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.orientation] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### paddingOf

```dart
EdgeInsets paddingOf(BuildContext context)
```

Returns [MediaQueryData.padding] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.padding] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### platformBrightnessOf

```dart
Brightness platformBrightnessOf(BuildContext context)
```

Returns [MediaQueryData.platformBrightness] for the nearest [MediaQuery] ancestor or [Brightness.light], if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.platformBrightness] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### sizeOf

```dart
Size sizeOf(BuildContext context)
```

Returns [MediaQueryData.size] from the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.size] property of the ancestor [MediaQuery] changes.

{@template flutter.widgets.media_query.MediaQuery.dontUseOf}
Prefer using this function over getting the attribute directly from the [MediaQueryData] returned from [of], because using this function will only rebuild the `context` when this specific attribute changes, not when _any_ attribute changes.
{@endtemplate}

### supportsAnnounceOf

```dart
bool supportsAnnounceOf(BuildContext context)
```

Returns the [MediaQueryData.supportsAnnounce] accessibility setting for the nearest [MediaQuery] ancestor or false, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.supportsAnnounce] property of the ancestor [MediaQuery] changes. This is especially important for supportsAnnounce because supportsAnnounce has a low frequency change rate. The performance difference between rebuilding for all media query data changes and only rebuilding for supportsAnnounce is a dramatic difference.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### supportsShowingSystemContextMenu

```dart
bool supportsShowingSystemContextMenu(BuildContext context)
```

Returns [MediaQueryData.supportsShowingSystemContextMenu] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.supportsShowingSystemContextMenu] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### systemGestureInsetsOf

```dart
EdgeInsets systemGestureInsetsOf(BuildContext context)
```

Returns [MediaQueryData.systemGestureInsets] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.systemGestureInsets] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### textScaleFactorOf

```dart
double textScaleFactorOf(BuildContext context)
```

Deprecated. Will be removed in a future version of Flutter. Use [maybeTextScalerOf] instead.

Returns [MediaQueryData.textScaleFactor] for the nearest [MediaQuery] ancestor or 1.0, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.textScaleFactor] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### textScalerOf

```dart
TextScaler textScalerOf(BuildContext context)
```

Returns the [MediaQueryData.textScaler] for the nearest [MediaQuery] ancestor or [TextScaler.noScaling] if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.textScaler] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### viewInsetsOf

```dart
EdgeInsets viewInsetsOf(BuildContext context)
```

Returns [MediaQueryData.viewInsets] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.viewInsets] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### viewPaddingOf

```dart
EdgeInsets viewPaddingOf(BuildContext context)
```

Returns [MediaQueryData.viewPadding] for the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the [MediaQueryData.viewPadding] property of the ancestor [MediaQuery] changes.

{@macro flutter.widgets.media_query.MediaQuery.dontUseOf}

### widthOf

```dart
double widthOf(BuildContext context)
```

Returns width of [MediaQueryData.size] from the nearest [MediaQuery] ancestor or throws an exception, if no such ancestor exists.

Use of this method will cause the given [context] to rebuild any time that the width of [MediaQueryData.size] property of the ancestor [MediaQuery] changes.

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

Wraps the `child` in a [MediaQuery] and applies [TextScaler.clamp] on the current [MediaQueryData.textScaler].

The returned widget must be inserted in a widget tree below an existing [MediaQuery] widget.

This is a convenience function to restrict the range of the scaled text size to `[minScaleFactor * fontSize, maxScaleFactor * fontSize]` (to prevent excessive text scaling that would break the UI, for example). When `minScaleFactor` equals `maxScaleFactor`, the scaler becomes `TextScaler.linear(minScaleFactor)`.

### withNoTextScaling

```dart
Widget withNoTextScaling({Key? key, required Widget child})
```

Wraps the `child` in a [MediaQuery] with its [MediaQueryData.textScaler] set to [TextScaler.noScaling].

The returned widget must be inserted in a widget tree below an existing [MediaQuery] widget.

This can be used to prevent, for example, icon fonts from scaling as the user adjusts the platform's text scaling value.

## 实例属性

### data
Contains information about the current media.

For example, the [MediaQueryData.size] property contains the width and height of the current window.

