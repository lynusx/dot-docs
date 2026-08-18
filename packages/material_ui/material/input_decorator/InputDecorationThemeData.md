---
title: InputDecorationThemeData
slug: InputDecorationThemeData-class
---

Defines the default appearance of [InputDecorator]s.

Descendant widgets obtain the current theme's [InputDecorationThemeData] using [InputDecorationTheme.of]. When a widget uses [InputDecorationTheme.of], it is automatically rebuilt if the theme later changes.

The [InputDecoration.applyDefaults] method is used to combine an input decoration theme with an [InputDecoration] object.

See also:

- [ThemeData.inputDecorationTheme], which specifies an input decoration theme as part of the overall Material theme.

## 构造函数

### new

```dart
const InputDecorationThemeData({
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  TextStyle? helperStyle,
  int? helperMaxLines,
  TextStyle? hintStyle,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior floatingLabelBehavior = FloatingLabelBehavior.auto,
  FloatingLabelAlignment floatingLabelAlignment =
      FloatingLabelAlignment.start,
  bool isDense = false,
  EdgeInsetsGeometry? contentPadding,
  bool isCollapsed = false,
  Color? iconColor,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  BoxConstraints? prefixIconConstraints,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  TextStyle? counterStyle,
  bool filled = false,
  Color? fillColor,
  BorderSide? activeIndicatorBorder,
  BorderSide? outlineBorder,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool alignLabelWithHint = false,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
})
```

Creates a [InputDecorationThemeData] that can be used to override default properties in a [InputDecorationTheme] widget.

## 实例属性

### activeIndicatorBorder

The borderSide of the UnderlineInputBorder with `color` and `weight`.

### alignLabelWithHint

Typically set to true when the [InputDecorator] contains a multiline [TextField] ([TextField.maxLines] is null or > 1) to override the default behavior of aligning the label with the center of the [TextField].

### border

The shape of the border to draw around the decoration's container.

If [border] is a [WidgetStateInputBorder], then the effective border can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

The decoration's container is the area which is filled if [filled] is true and bordered per the [border]. It's the area adjacent to [InputDecoration.icon] and above the widgets that contain [InputDecoration.helperText], [InputDecoration.errorText], and [InputDecoration.counterText].

The border's bounds, i.e. the value of `border.getOuterPath()`, define the area to be filled.

This property is only used when the appropriate one of [errorBorder], [focusedBorder], [focusedErrorBorder], [disabledBorder], or [enabledBorder] is not specified. This border's [InputBorder.borderSide] property is configured by the InputDecorator, depending on the values of [InputDecoration.errorText], [InputDecoration.enabled], [InputDecorator.isFocused] and the current [Theme].

Typically one of [UnderlineInputBorder] or [OutlineInputBorder]. If null, InputDecorator's default is `const UnderlineInputBorder()`.

See also:

- [InputBorder.none], which doesn't draw a border.
- [UnderlineInputBorder], which draws a horizontal line at the bottom of the input decorator's container.
- [OutlineInputBorder], an [InputDecorator] border which draws a rounded rectangle around the input decorator's container.

### constraints

Defines minimum and maximum sizes for the [InputDecorator].

Typically the decorator will fill the horizontal space it is given. For larger screens, it may be useful to have the maximum width clamped to a given value so it doesn't fill the whole screen. This property allows you to control how big the decorator will be in its available space.

If null, then the decorator will fill the available width with a default height based on text size.

See also:

- [InputDecoration.constraints], which can override this setting for a given decorator.

### contentPadding

The padding for the input decoration's container.

The decoration's container is the area which is filled if [InputDecoration.filled] is true and bordered per the [border]. It's the area adjacent to [InputDecoration.icon] and above the [InputDecoration.icon] and above the widgets that contain [InputDecoration.helperText], [InputDecoration.errorText], and [InputDecoration.counterText].

By default the [contentPadding] reflects [visualDensity], [isDense] and the type of the [border]. If [isCollapsed] is true then [contentPadding] is [EdgeInsets.zero].

### counterStyle

The style to use for the [InputDecoration.counterText].

If [counterStyle] is a [WidgetStateTextStyle], then the effective text style can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

If null, defaults to the [helperStyle].

### disabledBorder

The border to display when the [InputDecorator] is disabled and is not showing an error.

See also:

- [InputDecoration.enabled], which is false if the [InputDecorator] is disabled.
- [InputDecoration.errorText], the error shown by the [InputDecorator], if non-null.
- [border], for a description of where the [InputDecorator] border appears.
- [UnderlineInputBorder], an [InputDecorator] border which draws a horizontal line at the bottom of the input decorator's container.
- [OutlineInputBorder], an [InputDecorator] border which draws a rounded rectangle around the input decorator's container.
- [InputBorder.none], which doesn't draw a border.
- [errorBorder], displayed when [InputDecorator.isFocused] is false and [InputDecoration.errorText] is non-null.
- [focusedBorder], displayed when [InputDecorator.isFocused] is true and [InputDecoration.errorText] is null.
- [focusedErrorBorder], displayed when [InputDecorator.isFocused] is true and [InputDecoration.errorText] is non-null.
- [enabledBorder], displayed when [InputDecoration.enabled] is true and [InputDecoration.errorText] is null.

### enabledBorder

The border to display when the [InputDecorator] is enabled and is not showing an error.

See also:

- [InputDecoration.enabled], which is false if the [InputDecorator] is disabled.
- [InputDecoration.errorText], the error shown by the [InputDecorator], if non-null.
- [border], for a description of where the [InputDecorator] border appears.
- [UnderlineInputBorder], an [InputDecorator] border which draws a horizontal line at the bottom of the input decorator's container.
- [OutlineInputBorder], an [InputDecorator] border which draws a rounded rectangle around the input decorator's container.
- [InputBorder.none], which doesn't draw a border.
- [errorBorder], displayed when [InputDecorator.isFocused] is false and [InputDecoration.errorText] is non-null.
- [focusedBorder], displayed when [InputDecorator.isFocused] is true and [InputDecoration.errorText] is null.
- [focusedErrorBorder], displayed when [InputDecorator.isFocused] is true and [InputDecoration.errorText] is non-null.
- [disabledBorder], displayed when [InputDecoration.enabled] is false and [InputDecoration.errorText] is null.

### errorBorder

The border to display when the [InputDecorator] does not have the focus and is showing an error.

See also:

- [InputDecorator.isFocused], which is true if the [InputDecorator]'s child has the focus.
- [InputDecoration.errorText], the error shown by the [InputDecorator], if non-null.
- [border], for a description of where the [InputDecorator] border appears.
- [UnderlineInputBorder], an [InputDecorator] border which draws a horizontal line at the bottom of the input decorator's container.
- [OutlineInputBorder], an [InputDecorator] border which draws a rounded rectangle around the input decorator's container.
- [InputBorder.none], which doesn't draw a border.
- [focusedBorder], displayed when [InputDecorator.isFocused] is true and [InputDecoration.errorText] is null.
- [focusedErrorBorder], displayed when [InputDecorator.isFocused] is true and [InputDecoration.errorText] is non-null.
- [disabledBorder], displayed when [InputDecoration.enabled] is false and [InputDecoration.errorText] is null.
- [enabledBorder], displayed when [InputDecoration.enabled] is true and [InputDecoration.errorText] is null.

### errorMaxLines

The maximum number of lines the [InputDecoration.errorText] can occupy.

Defaults to null, which means that the [InputDecoration.errorText] will be limited to a single line with [TextOverflow.ellipsis].

This value is passed along to the [Text.maxLines] attribute of the [Text] widget used to display the error.

See also:

- [helperMaxLines], the equivalent but for the [InputDecoration.helperText].

### errorStyle

{@macro flutter.material.inputDecoration.errorStyle}

### fillColor

The color to fill the decoration's container with, if [filled] is true.

By default the fillColor is based on the current [Theme].

The decoration's container is the area, defined by the border's [InputBorder.getOuterPath], which is filled if [filled] is true and bordered per the [border].

### filled

If true the decoration's container is filled with [fillColor].

Typically this field set to true if [border] is an [UnderlineInputBorder].

The decoration's container is the area, defined by the border's [InputBorder.getOuterPath], which is filled if [filled] is true and bordered per the [border].

This property is false by default.

### floatingLabelAlignment

{@macro flutter.material.inputDecoration.floatingLabelAlignment}

Defaults to [FloatingLabelAlignment.start].

### floatingLabelBehavior

{@macro flutter.material.inputDecoration.floatingLabelBehavior}

Defaults to [FloatingLabelBehavior.auto].

### floatingLabelStyle

{@macro flutter.material.inputDecoration.floatingLabelStyle}

### focusColor

The color to blend with the decoration's [fillColor] with, if [filled] is true and the container has the input focus.

By default the [focusColor] is based on the current [Theme].

The decoration's container is the area, defined by the border's [InputBorder.getOuterPath], which is filled if [filled] is true and bordered per the [border].

### focusedBorder

The border to display when the [InputDecorator] has the focus and is not showing an error.

See also:

- [InputDecorator.isFocused], which is true if the [InputDecorator]'s child has the focus.
- [InputDecoration.errorText], the error shown by the [InputDecorator], if non-null.
- [border], for a description of where the [InputDecorator] border appears.
- [UnderlineInputBorder], an [InputDecorator] border which draws a horizontal line at the bottom of the input decorator's container.
- [OutlineInputBorder], an [InputDecorator] border which draws a rounded rectangle around the input decorator's container.
- [InputBorder.none], which doesn't draw a border.
- [errorBorder], displayed when [InputDecorator.isFocused] is false and [InputDecoration.errorText] is non-null.
- [focusedErrorBorder], displayed when [InputDecorator.isFocused] is true and [InputDecoration.errorText] is non-null.
- [disabledBorder], displayed when [InputDecoration.enabled] is false and [InputDecoration.errorText] is null.
- [enabledBorder], displayed when [InputDecoration.enabled] is true and [InputDecoration.errorText] is null.

### focusedErrorBorder

The border to display when the [InputDecorator] has the focus and is showing an error.

See also:

- [InputDecorator.isFocused], which is true if the [InputDecorator]'s child has the focus.
- [InputDecoration.errorText], the error shown by the [InputDecorator], if non-null.
- [border], for a description of where the [InputDecorator] border appears.
- [UnderlineInputBorder], an [InputDecorator] border which draws a horizontal line at the bottom of the input decorator's container.
- [OutlineInputBorder], an [InputDecorator] border which draws a rounded rectangle around the input decorator's container.
- [InputBorder.none], which doesn't draw a border.
- [errorBorder], displayed when [InputDecorator.isFocused] is false and [InputDecoration.errorText] is non-null.
- [focusedBorder], displayed when [InputDecorator.isFocused] is true and [InputDecoration.errorText] is null.
- [disabledBorder], displayed when [InputDecoration.enabled] is false and [InputDecoration.errorText] is null.
- [enabledBorder], displayed when [InputDecoration.enabled] is true and [InputDecoration.errorText] is null.

### helperMaxLines

The maximum number of lines the [InputDecoration.helperText] can occupy.

Defaults to null, which means that the [InputDecoration.helperText] will be limited to a single line with [TextOverflow.ellipsis].

This value is passed along to the [Text.maxLines] attribute of the [Text] widget used to display the helper.

See also:

- [errorMaxLines], the equivalent but for the [InputDecoration.errorText].

### helperStyle

The style to use for [InputDecoration.helperText].

If [helperStyle] is a [WidgetStateTextStyle], then the effective text style can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

### hintFadeDuration

The duration of the [InputDecoration.hintText] fade in and fade out animations.

### hintMaxLines

The maximum number of lines the [InputDecoration.hintText] can occupy.

Defaults to null, which means that the [InputDecoration.hintText] will be limited to a single line with [TextOverflow.ellipsis].

This value is passed along to the [Text.maxLines] attribute of the [Text] widget used to display the hint text.

### hintStyle

The style to use for the [InputDecoration.hintText].

If [hintStyle] is a [WidgetStateTextStyle], then the effective text style can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

Also used for the [InputDecoration.labelText] when the [InputDecoration.labelText] is displayed on top of the input field (i.e., at the same location on the screen where text may be entered in the input field).

If null, defaults to a value derived from the base [TextStyle] for the input field and the current [Theme].

### hoverColor

The color to blend with the decoration's [fillColor] with, if the decoration is being hovered over by a mouse pointer.

By default the [hoverColor] is based on the current [Theme].

The decoration's container is the area, defined by the border's [InputBorder.getOuterPath], which is filled if [filled] is true and bordered per the [border].

The container will be filled when hovered over even if [filled] is false.

### iconColor

The Color to use for the [InputDecoration.icon].

If [iconColor] is a [WidgetStateColor], then the effective color can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

If null, defaults to the [ColorScheme.primary].

### isCollapsed

Whether the decoration is the same size as the input field.

A collapsed decoration cannot have [InputDecoration.labelText], [InputDecoration.errorText], or an [InputDecoration.icon].

### isDense

Whether the input decorator's child is part of a dense form (i.e., uses less vertical space).

Defaults to false.

### labelStyle

{@macro flutter.material.inputDecoration.labelStyle}

### outlineBorder

The borderSide of the OutlineInputBorder with `color` and `weight`.

### prefixIconColor

The Color to use for the [InputDecoration.prefixIcon].

If [prefixIconColor] is a [WidgetStateColor], then the effective color can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

If null, defaults to the [ColorScheme.primary].

### prefixIconConstraints

The constraints to use for [InputDecoration.prefixIconConstraints].

This can be used to modify the [BoxConstraints] surrounding [InputDecoration.prefixIcon].

This property is particularly useful for getting the decoration's height less than the minimum tappable height (which is 48px when the visual density is set to [VisualDensity.standard]). This can be achieved by setting [isDense] to true and setting the constraints' minimum height and width to a value lower than the minimum tappable size.

If null, [BoxConstraints] with a minimum width and height of 48px is used.

### prefixStyle

The style to use for the [InputDecoration.prefixText].

If [prefixStyle] is a [WidgetStateTextStyle], then the effective text style can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

If null, defaults to the [hintStyle].

### suffixIconColor

The Color to use for the [InputDecoration.suffixIcon].

If [suffixIconColor] is a [WidgetStateColor], then the effective color can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

If null, defaults to the [ColorScheme.primary].

### suffixIconConstraints

The constraints to use for [InputDecoration.suffixIconConstraints].

This can be used to modify the [BoxConstraints] surrounding [InputDecoration.suffixIcon].

This property is particularly useful for getting the decoration's height less than the minimum tappable height (which is 48px when the visual density is set to [VisualDensity.standard]). This can be achieved by setting [isDense] to true and setting the constraints' minimum height and width to a value lower than the minimum tappable size.

If null, [BoxConstraints] with a minimum width and height of 48px is used.

### suffixStyle

The style to use for the [InputDecoration.suffixText].

If [suffixStyle] is a [WidgetStateTextStyle], then the effective color can depend on the [WidgetState.focused] state, i.e. if the [TextField] is focused or not.

If null, defaults to the [hintStyle].

### visualDensity

Defines how compact the decoration's layout will be.

The vertical aspect of the default or user-specified [contentPadding] is adjusted automatically based on [visualDensity].

When the visual density is [VisualDensity.compact], the vertical aspect of [contentPadding] is reduced by 8 pixels.

When the visual density is [VisualDensity.comfortable], the vertical aspect of [contentPadding] is reduced by 4 pixels.

When the visual density is [VisualDensity.standard] vertical aspect of [contentPadding] is not changed.

If null, defaults to [ThemeData.visualDensity].

See also:

- [ThemeData.visualDensity], which specifies the [visualDensity] for all widgets within a [Theme].
- [InputDecoration.visualDensity], which can override this setting for a given decorator.

## 实例方法

### copyWith

```dart
InputDecorationThemeData copyWith({
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  TextStyle? helperStyle,
  int? helperMaxLines,
  TextStyle? hintStyle,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior? floatingLabelBehavior,
  FloatingLabelAlignment? floatingLabelAlignment,
  bool? isDense,
  EdgeInsetsGeometry? contentPadding,
  bool? isCollapsed,
  Color? iconColor,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  BoxConstraints? prefixIconConstraints,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  TextStyle? counterStyle,
  bool? filled,
  Color? fillColor,
  BorderSide? activeIndicatorBorder,
  BorderSide? outlineBorder,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool? alignLabelWithHint,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
})
```

Creates a copy of this object but with the given fields replaced with the new values.

### merge

```dart
InputDecorationThemeData merge(InputDecorationThemeData? other)
```

Returns a copy of this InputDecorationThemeData where the non-null fields in the given InputDecorationThemeData override the corresponding nullable fields in this InputDecorationThemeData.

The non-nullable fields of InputDecorationThemeData, such as [floatingLabelBehavior], [isDense], [isCollapsed], [filled], and [alignLabelWithHint] cannot be overridden.

In other words, the fields of the provided [InputDecorationThemeData] are used to fill in the unspecified and nullable fields of this InputDecorationThemeData.
