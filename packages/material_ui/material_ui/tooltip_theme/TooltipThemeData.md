---
title: TooltipThemeData
slug: TooltipThemeData-class
---

Defines default property values for descendant [Tooltip] widgets.

Descendant widgets obtain the current [TooltipThemeData] object using [TooltipTheme.of]. Instances of [TooltipThemeData] can be customized with [TooltipThemeData.copyWith].

Typically a [TooltipThemeData] is specified as part of the overall [Theme] with [ThemeData.tooltipTheme].

See also:

- [TooltipTheme], a widget which overrides the tooltip theme for a subtree.
- [ThemeData.tooltipTheme], which specifies a tooltip theme as part of an overall theme.
- [MaterialApp.theme], which specifies a theme for the whole application.

## 构造函数

### new

```dart
const TooltipThemeData({
  double? height,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? margin,
  double? verticalOffset,
  bool? preferBelow,
  bool? excludeFromSemantics,
  Decoration? decoration,
  TextStyle? textStyle,
  TextAlign? textAlign,
  Duration? waitDuration,
  Duration? showDuration,
  Duration? exitDuration,
  TooltipTriggerMode? triggerMode,
  bool? enableFeedback,
})
```

Creates the set of properties used to configure [Tooltip]s.

## 静态方法

### lerp

```dart
TooltipThemeData? lerp(
  TooltipThemeData? a,
  TooltipThemeData? b,
  double t,
)
```

Linearly interpolate between two tooltip themes.

If both arguments are null, then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### constraints

Constrains the size of the [Tooltip]'s message.

### decoration

The [Tooltip]'s shape and background color.

### enableFeedback

Whether the tooltip should provide acoustic and/or haptic feedback.

For example, on Android a tap will produce a clicking sound and a long-press will produce a short vibration, when feedback is enabled.

This value is used if [Tooltip.enableFeedback] is null. If this value is null, the default is true.

See also:

- [Feedback], for providing platform-specific feedback to certain actions.

### excludeFromSemantics

Whether the [Tooltip.message] should be excluded from the semantics tree.

By default, [Tooltip]s will add a [Semantics] label that is set to [Tooltip.message]. Set this property to true if the app is going to provide its own custom semantics label.

### exitDuration

The length of time that a pointer must have stopped hovering over a tooltip's widget before the tooltip will be hidden.

### height

The minimum height of the [Tooltip]'s message.

### margin

If provided, the amount of empty space to surround the [Tooltip].

### padding

If provided, the amount of space by which to inset the [Tooltip]'s message.

### preferBelow

Whether the tooltip is displayed below its widget by default.

If there is insufficient space to display the tooltip in the preferred direction, the tooltip will be displayed in the opposite direction.

Applying `false` for the entire app is recommended to avoid having a finger or cursor hide a tooltip.

### showDuration

The length of time that the tooltip will be shown once it has appeared.

### textAlign

The [TextAlign] to use for the message of [Tooltip]s.

### textStyle

The style to use for the message of [Tooltip]s.

### triggerMode

The [TooltipTriggerMode] that will show the tooltip.

### verticalOffset

The vertical gap between the widget and the displayed tooltip.

When [preferBelow] is set to true and tooltips have sufficient space to display themselves, this property defines how much vertical space tooltips will position themselves under their corresponding widgets. Otherwise, tooltips will position themselves above their corresponding widgets with the given offset.

### waitDuration

The length of time that a pointer must hover over a tooltip's widget before the tooltip will be shown.

## 实例方法

### copyWith

```dart
TooltipThemeData copyWith({
  @Deprecated(
    'Use TooltipThemeData.constraints instead. '
    'This feature was deprecated after v3.30.0-0.1.pre.',
  )
  double? height,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? margin,
  double? verticalOffset,
  bool? preferBelow,
  bool? excludeFromSemantics,
  Decoration? decoration,
  TextStyle? textStyle,
  TextAlign? textAlign,
  Duration? waitDuration,
  Duration? showDuration,
  Duration? exitDuration,
  TooltipTriggerMode? triggerMode,
  bool? enableFeedback,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
