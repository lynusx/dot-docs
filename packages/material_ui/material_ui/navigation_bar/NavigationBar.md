---
title: NavigationBar
slug: NavigationBar-class
---

Material 3 Navigation Bar component.

Learn more about [NavigationBar] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=DVGYddFaLv0).

Navigation bars offer a persistent and convenient way to switch between primary destinations in an app.

This widget does not adjust its size with the [ThemeData.visualDensity].

The [MediaQueryData.textScaler] does not adjust the size of this widget but rather the size of the [Tooltip]s displayed on long presses of the destinations.

The style for the icons and text are not affected by parent [DefaultTextStyle]s or [IconTheme]s but rather controlled by parameters or the [NavigationBarThemeData].

This widget holds a collection of destinations (usually [NavigationDestination]s).

<callout-box>

This example shows a [NavigationBar] as it is used within a [Scaffold] widget. The [NavigationBar] has three [NavigationDestination] widgets and the initial [selectedIndex] is set to index 0. The [onDestinationSelected] callback changes the selected item's index and displays a corresponding widget in the body of the [Scaffold].

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_bar/navigation_bar.0.dart#body}

</callout-box>

<callout-box>

This example showcases [NavigationBar] label behaviors. When tapping on one of the label behavior options, the [labelBehavior] of the [NavigationBar] will be updated.

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_bar/navigation_bar.1.dart#body}

</callout-box>

<callout-box>

This example shows a [NavigationBar] within a main [Scaffold] widget that's used to control the visibility of destination pages. Each destination has its own scaffold and a nested navigator that provides local navigation. The example's [NavigationBar] has four [NavigationDestination] widgets with different color schemes. Its [onDestinationSelected] callback changes the selected destination's index and displays a corresponding page with its own local navigator and scaffold - all within the body of the main scaffold. The destination pages are organized in a [Stack] and switching destinations fades out the current page and fades in the new one. Destinations that aren't visible or animating are kept [Offstage].

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_bar/navigation_bar.2.dart#body}

</callout-box>

See also:

- [NavigationDestination]
- [BottomNavigationBar]
- <https://api.flutter.dev/flutter/material/NavigationDestination-class.html>
- <https://m3.material.io/components/navigation-bar>

## 构造函数

### new

```dart
NavigationBar({
  super.key,
  Duration? animationDuration,
  int selectedIndex = 0,
  required List<Widget> destinations,
  ValueChanged<int>? onDestinationSelected,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  double? height,
  NavigationDestinationLabelBehavior? labelBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  EdgeInsetsGeometry? labelPadding,
  bool maintainBottomViewPadding = false,
})
```

Creates a Material 3 Navigation Bar component.

The value of [destinations] must be a list of two or more [NavigationDestination] values.

## 实例属性

### animationDuration

Determines the transition time for each destination as it goes between selected and unselected.

### backgroundColor

The color of the [NavigationBar] itself.

If null, [NavigationBarThemeData.backgroundColor] is used. If that is also null, then if [ThemeData.useMaterial3] is true, the value is [ColorScheme.surfaceContainer]. If that is false, the default blends [ColorScheme.surface] and [ColorScheme.onSurface] using an [ElevationOverlay].

### destinations

The list of destinations (usually [NavigationDestination]s) in this [NavigationBar].

When [selectedIndex] is updated, the destination from this list at [selectedIndex] will animate from 0 (unselected) to 1.0 (selected). When the animation is increasing or completed, the destination is considered selected, when the animation is decreasing or dismissed, the destination is considered unselected.

### elevation

The elevation of the [NavigationBar] itself.

If null, [NavigationBarThemeData.elevation] is used. If that is also null, then if [ThemeData.useMaterial3] is true then it will be 3.0 otherwise 0.0.

### height

The height of the [NavigationBar] itself.

If this is used in [Scaffold.bottomNavigationBar] and the scaffold is full-screen, the safe area padding is also added to the height automatically.

The height does not adjust with [ThemeData.visualDensity] or [MediaQueryData.textScaler] as this component loses usability at larger and smaller sizes due to the truncating of labels or smaller tap targets.

If null, [NavigationBarThemeData.height] is used. If that is also null, the default is 80.

### indicatorColor

The color of the [indicatorShape] when this destination is selected.

If null, [NavigationBarThemeData.indicatorColor] is used. If that is also null and [ThemeData.useMaterial3] is true, [ColorScheme.secondaryContainer] is used. Otherwise, [ColorScheme.secondary] with an opacity of 0.24 is used.

### indicatorShape

The shape of the selected indicator.

If null, [NavigationBarThemeData.indicatorShape] is used. If that is also null and [ThemeData.useMaterial3] is true, [StadiumBorder] is used. Otherwise, [RoundedRectangleBorder] with a circular border radius of 16 is used.

### labelBehavior

Defines how the [destinations]' labels will be laid out and when they'll be displayed.

Can be used to show all labels, show only the selected label, or hide all labels.

If null, [NavigationBarThemeData.labelBehavior] is used. If that is also null, the default is [NavigationDestinationLabelBehavior.alwaysShow].

### labelPadding

The padding around the [NavigationDestination.label] widget.

When [labelPadding] is null, [NavigationBarThemeData.labelPadding] is used. If that is also null, the default padding is 4 pixels on the top.

### labelTextStyle

The text style of the label.

If null, [NavigationBarThemeData.labelTextStyle] is used. If that is also null, the default text style is [TextTheme.labelMedium] with [ColorScheme.onSurface] when the destination is selected, and [ColorScheme.onSurfaceVariant] when the destination is unselected, and [ColorScheme.onSurfaceVariant] with an opacity of 0.38 when the destination is disabled.

If [ThemeData.useMaterial3] is false, then the default text style is [TextTheme.labelSmall] with [ColorScheme.onSurface].

### maintainBottomViewPadding

Specifies whether the underlying [SafeArea] should maintain the bottom [MediaQueryData.viewPadding] instead of the bottom [MediaQueryData.padding].

When true, this will prevent the [NavigationBar] from shifting when opening a software keyboard due to the change in the padding value, especially when the app uses [SystemUiMode.edgeToEdge], which renders the system bars over the application instead of outside it.

Defaults to false.

See also:

- [SafeArea.maintainBottomViewPadding], which specifies whether the [SafeArea] should maintain the bottom [MediaQueryData.viewPadding].
- [SystemUiMode.edgeToEdge], which sets a fullscreen display with status and navigation elements rendered over the application.

### onDestinationSelected

Called when one of the [destinations] is selected.

This callback usually updates the int passed to [selectedIndex].

Upon updating [selectedIndex], the [NavigationBar] will be rebuilt.

### overlayColor

The highlight color that's typically used to indicate that the [NavigationDestination] is focused, hovered, or pressed.

### selectedIndex

Determines which one of the [destinations] is currently selected.

When this is updated, the destination (from [destinations]) at [selectedIndex] goes from unselected to selected.

### shadowColor

The color used for the drop shadow to indicate elevation.

If null, [NavigationBarThemeData.shadowColor] is used. If that is also null, the default value is [Colors.transparent] which indicates that no drop shadow will be displayed.

See [Material.shadowColor] for more details on drop shadows.

### surfaceTintColor

The color used as an overlay on [backgroundColor] to indicate elevation.

This is not recommended for use. [Material 3 spec](https://m3.material.io/styles/color/the-color-system/color-roles) introduced a set of tone-based surfaces and surface containers in its [ColorScheme], which provide more flexibility. The intention is to eventually remove surface tint color from the framework.

If null, [NavigationBarThemeData.surfaceTintColor] is used. If that is also null, the default value is [Colors.transparent].

See [Material.surfaceTintColor] for more details on how this overlay is applied.
