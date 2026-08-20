---
title: Tooltip
slug: Tooltip-class
---

A Material Design tooltip.

Tooltips provide text labels which help explain the function of a button or other user interface action. Wrap the button in a [Tooltip] widget and provide a message which will be shown when the widget is long pressed.

Many widgets, such as [IconButton], [FloatingActionButton], and [PopupMenuButton] have a `tooltip` property that, when non-null, causes the widget to include a [Tooltip] in its build.

Tooltips improve the accessibility of visual widgets by proving a textual representation of the widget, which, for example, can be vocalized by a screen reader.

Learn more about [Tooltip] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=EeEfD5fI-5Q).

<callout-box>

This example show a basic [Tooltip] which has a [Text] as child. [message] contains your label to be shown by the tooltip when the child that Tooltip wraps is hovered over on web or desktop. On mobile, the tooltip is shown when the widget is long pressed.

This tooltip will default to showing above the [Text] instead of below because its ambient [TooltipThemeData.preferBelow] is false. (See the use of [MaterialApp.theme].) Setting that piece of theme data is recommended to avoid having a finger or cursor hide the tooltip. For other ways to set that piece of theme data see:

- [Theme.data], [ThemeData.tooltipTheme]
- [TooltipTheme.data]

or it can be set directly on each tooltip with [Tooltip.preferBelow].

{@macro material_ui.dartpad_guide}

{@example /example/lib/tooltip/tooltip.0.dart#body}

</callout-box>

<callout-box>

This example covers most of the attributes available in Tooltip. `decoration` has been used to give a gradient and borderRadius to Tooltip. `constraints` has been used to set the minimum width of the Tooltip. `preferBelow` is true; the tooltip will prefer showing below [Tooltip]'s child widget. However, it may show the tooltip above if there's not enough space below the widget. `textStyle` has been used to set the font size of the 'message'. `showDuration` accepts a Duration to continue showing the message after the long press has been released or the mouse pointer exits the child widget. `waitDuration` accepts a Duration for which a mouse pointer has to hover over the child widget before the tooltip is shown.

{@macro material_ui.dartpad_guide}

{@example /example/lib/tooltip/tooltip.1.dart#body}

</callout-box>

<callout-box>

This example shows a rich [Tooltip] that specifies the [richMessage] parameter instead of the [message] parameter (only one of these may be non-null. Any [InlineSpan] can be specified for the [richMessage] attribute, including [WidgetSpan].

{@macro material_ui.dartpad_guide}

{@example /example/lib/tooltip/tooltip.2.dart#body}

</callout-box>

<callout-box>

This example shows how [Tooltip] can be shown manually with [TooltipTriggerMode.manual] by calling the [TooltipState.ensureTooltipVisible] function.

{@macro material_ui.dartpad_guide}

{@example /example/lib/tooltip/tooltip.3.dart#body}

</callout-box>

See also:

- <https://material.io/design/components/tooltips.html>
- [TooltipTheme] or [ThemeData.tooltipTheme]
- [TooltipVisibility]

## 构造函数

### new

```dart
const Tooltip({
  super.key,
  String? message,
  InlineSpan? richMessage,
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
  bool enableTapToDismiss = true,
  TooltipTriggerMode? triggerMode,
  bool? enableFeedback,
  TooltipTriggeredCallback? onTriggered,
  MouseCursor? mouseCursor,
  bool? ignorePointer,
  TooltipPositionDelegate? positionDelegate,
  Widget? child,
})
```

Creates a tooltip.

By default, tooltips should adhere to the [Material specification](https://material.io/design/components/tooltips.html#spec). If the optional constructor parameters are not defined, the values provided by [TooltipTheme.of] will be used if a [TooltipTheme] is present or specified in [ThemeData].

All parameters that are defined in the constructor will override the default values _and_ the values in [TooltipTheme.of].

Only one of [message] and [richMessage] may be non-null.

## 静态方法

### dismissAllToolTips

```dart
bool dismissAllToolTips()
```

{@macro flutter.widgets.RawTooltip.dismissAllToolTips}

## 实例属性

### child

The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### constraints

Constrains the size of the [Tooltip]'s message.

If null, then the [TooltipThemeData.constraints] of the ambient [ThemeData.tooltipTheme] will be used. If that is also null, then a default value will be picked based on the current platform. For desktop platforms, the default value is `BoxConstraints(minHeight: 24.0)`, while for mobile platforms the default value is `BoxConstraints(minHeight: 32.0)`.

### decoration

Specifies the tooltip's shape and background color.

The tooltip shape defaults to a rounded rectangle with a border radius of 4.0. Tooltips will also default to an opacity of 90% and with the color [Colors.grey]\[700\] if [ThemeData.brightness] is [Brightness.light], and [Colors.white] if it is [Brightness.dark].

### enableFeedback

{@macro flutter.widgets.RawTooltip.enableFeedback}

### enableTapToDismiss

{@macro flutter.widgets.RawTooltip.enableTapToDismiss}

### excludeFromSemantics

Whether the tooltip's [message] or [richMessage] should be excluded from the semantics tree.

Defaults to false. A tooltip will add a [Semantics] label that is set to [Tooltip.message] if non-null, or the plain text value of [Tooltip.richMessage] otherwise. Set this property to true if the app is going to provide its own custom semantics label.

### exitDuration

{@macro flutter.widgets.RawTooltip.dismissDelay}

See also:

- [showDuration], which allows configuring the length of time that a tooltip will be visible after touch events are released.

### height

The minimum height of the [Tooltip]'s message.

### ignorePointer

Whether this tooltip should be invisible to hit testing.

If no value is passed, pointer events are ignored unless the tooltip has a [richMessage] instead of a [message].

See also:

- [IgnorePointer], for more information about how pointer events are handled or ignored.

### margin

The empty space that surrounds the tooltip.

Defines the tooltip's outer [Container.margin]. By default, a long tooltip will span the width of its window. If long enough, a tooltip might also span the window's height. This property allows one to define how much space the tooltip must be inset from the edges of their display window.

If this property is null, then [TooltipThemeData.margin] is used. If [TooltipThemeData.margin] is also null, the default margin is 0.0 logical pixels on all sides.

See also:

- [constraints], which allow setting an explicit size for the tooltip.

### message

The text to display in the tooltip.

Only one of [message] and [richMessage] may be non-null.

### mouseCursor

The cursor for a mouse pointer when it enters or is hovering over the widget.

If this property is null, [MouseCursor.defer] will be used.

### onTriggered

{@macro flutter.widgets.RawTooltip.onTriggered}

### padding

The amount of space by which to inset the [Tooltip]'s message.

On mobile, defaults to 16.0 logical pixels horizontally and 4.0 vertically. On desktop, defaults to 8.0 logical pixels horizontally and 4.0 vertically.

### positionDelegate

{@macro flutter.widgets.RawTooltip.positionDelegate}

### preferBelow

Whether the tooltip defaults to being displayed below the widget.

If there is insufficient space to display the tooltip in the preferred direction, the tooltip will be displayed in the opposite direction.

If this property is null, then [TooltipThemeData.preferBelow] is used. If that is also null, the default value is true.

Applying [TooltipThemeData.preferBelow]: `false` for the entire app is recommended to avoid having a finger or cursor hide a tooltip.

### richMessage

The rich text to display in the tooltip.

Only one of [message] and [richMessage] may be non-null.

### showDuration

{@macro flutter.widgets.RawTooltip.touchDelay}

See also:

- [exitDuration], which allows configuring the time until a pointer disappears when hovering.

### textAlign

How the message of the tooltip is aligned horizontally.

If this property is null, then [TooltipThemeData.textAlign] is used. If [TooltipThemeData.textAlign] is also null, the default value is [TextAlign.start].

### textStyle

The style to use for the message of the tooltip.

If null, the message's [TextStyle] will be determined based on [ThemeData]. If [ThemeData.brightness] is set to [Brightness.dark], [TextTheme.bodyMedium] of [ThemeData.textTheme] will be used with [Colors.white]. Otherwise, if [ThemeData.brightness] is set to [Brightness.light], [TextTheme.bodyMedium] of [ThemeData.textTheme] will be used with [Colors.black].

### triggerMode

{@macro flutter.widgets.RawTooltip.triggerMode}

If this property is null, then [TooltipThemeData.triggerMode] is used. If [TooltipThemeData.triggerMode] is also null, the default mode is [TooltipTriggerMode.longPress].

### verticalOffset

The vertical gap between the widget and the displayed tooltip.

When [preferBelow] is set to true and tooltips have sufficient space to display themselves, this property defines how much vertical space tooltips will position themselves under their corresponding widgets. Otherwise, tooltips will position themselves above their corresponding widgets with the given offset.

### waitDuration

{@macro flutter.widgets.RawTooltip.hoverDelay}
