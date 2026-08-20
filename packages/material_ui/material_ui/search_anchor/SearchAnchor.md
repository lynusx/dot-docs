---
title: SearchAnchor
slug: SearchAnchor-class
---

Manages a "search view" route that allows the user to select one of the suggested completions for a search query.

The search view's route can either be shown by creating a [SearchController] and then calling [SearchController.openView] or by tapping on an anchor. When the anchor is tapped or [SearchController.openView] is called, the search view either grows to a specific size, or grows to fill the entire screen. By default, the search view only shows full screen on mobile platforms. Use [SearchAnchor.isFullScreen] to override the default setting.

The search view is usually opened by a [SearchBar], an [IconButton] or an [Icon]. If [builder] returns an Icon, or any un-tappable widgets, we don't have to explicitly call [SearchController.openView].

The search view route will be popped if the window size is changed and the search view route is not in full-screen mode. However, if the search view route is in full-screen mode, changing the window size, such as rotating a mobile device from portrait mode to landscape mode, will not close the search view.

<callout-box>

This example shows how to use an IconButton to open a search view in a [SearchAnchor]. It also shows how to use [SearchController] to open or close the search view route.

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.2.dart#body}

</callout-box>

<callout-box>

This example shows how to set up a floating (or pinned) AppBar with a [SearchAnchor] for a title.

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.1.dart#body}

</callout-box>

<callout-box>

This example shows how to fetch the search suggestions from a remote API.

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.3.dart#body}

</callout-box>

<callout-box>

This example demonstrates fetching the search suggestions asynchronously and debouncing network calls.

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.4.dart#body}

</callout-box>

See also:

- [SearchBar], a widget that defines a search bar.
- [SearchBarTheme], a widget that overrides the default configuration of a search bar.
- [SearchViewTheme], a widget that overrides the default configuration of a search view.

## 构造函数

### new

```dart
const SearchAnchor({
  super.key,
  bool? isFullScreen,
  SearchController? searchController,
  ViewBuilder? viewBuilder,
  Widget? viewLeading,
  Iterable<Widget>? viewTrailing,
  String? viewHintText,
  Color? viewBackgroundColor,
  double? viewElevation,
  Color? viewSurfaceTintColor,
  BorderSide? viewSide,
  OutlinedBorder? viewShape,
  EdgeInsetsGeometry? viewBarPadding,
  double? headerHeight,
  TextStyle? headerTextStyle,
  TextStyle? headerHintStyle,
  Color? dividerColor,
  BoxConstraints? viewConstraints,
  EdgeInsetsGeometry? viewPadding,
  bool? shrinkWrap,
  TextCapitalization? textCapitalization,
  ValueChanged<String>? viewOnChanged,
  ValueChanged<String>? viewOnSubmitted,
  VoidCallback? viewOnClose,
  VoidCallback? viewOnOpen,
  required SearchAnchorChildBuilder builder,
  required SuggestionsBuilder suggestionsBuilder,
  TextInputAction? textInputAction,
  TextInputType? keyboardType,
  bool enabled = true,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
})
```

Creates a const [SearchAnchor].

The [builder] and [suggestionsBuilder] arguments are required.

### bar

```dart
SearchAnchor.bar({
  Widget? barLeading,
  Iterable<Widget>? barTrailing,
  String? barHintText,
  GestureTapCallback? onTap,
  ValueChanged<String>? onSubmitted,
  ValueChanged<String>? onChanged,
  VoidCallback? onClose,
  VoidCallback? onOpen,
  WidgetStateProperty<double?>? barElevation,
  WidgetStateProperty<Color?>? barBackgroundColor,
  WidgetStateProperty<Color?>? barOverlayColor,
  WidgetStateProperty<BorderSide?>? barSide,
  WidgetStateProperty<OutlinedBorder?>? barShape,
  WidgetStateProperty<EdgeInsetsGeometry?>? barPadding,
  EdgeInsetsGeometry? viewBarPadding,
  WidgetStateProperty<TextStyle?>? barTextStyle,
  WidgetStateProperty<TextStyle?>? barHintStyle,
  ViewBuilder? viewBuilder,
  Widget? viewLeading,
  Iterable<Widget>? viewTrailing,
  String? viewHintText,
  Color? viewBackgroundColor,
  double? viewElevation,
  BorderSide? viewSide,
  OutlinedBorder? viewShape,
  double? viewHeaderHeight,
  TextStyle? viewHeaderTextStyle,
  TextStyle? viewHeaderHintStyle,
  Color? dividerColor,
  BoxConstraints? constraints,
  BoxConstraints? viewConstraints,
  EdgeInsetsGeometry? viewPadding,
  bool? shrinkWrap,
  bool? isFullScreen,
  SearchController searchController,
  TextCapitalization textCapitalization,
  required SuggestionsBuilder suggestionsBuilder,
  TextInputAction? textInputAction,
  TextInputType? keyboardType,
  EdgeInsets scrollPadding,
  EditableTextContextMenuBuilder contextMenuBuilder,
  bool enabled,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
})
```

Create a [SearchAnchor] that has a [SearchBar] which opens a search view.

All the barX parameters are used to customize the anchor. Similarly, all the viewX parameters are used to override the view's defaults.

<callout-box>

This example shows how to use a [SearchAnchor.bar] which uses a default search bar to open a search view route.

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.0.dart#body}

</callout-box>

## 实例属性

### builder

Called to create a widget which can open a search view route when it is tapped.

The widget returned by this builder is faded out when it is tapped. At the same time a search view route is faded in.

### dividerColor

The color of the divider on the search view.

If this property is null, then [SearchViewThemeData.dividerColor] is used. If that is also null, the default value is [ColorScheme.outline].

### enabled

Whether or not this widget is currently interactive.

When false, the widget will ignore taps and appear dimmed.

Defaults to true.

### headerHeight

The height of the search field on the search view.

If null, the value of [SearchViewThemeData.headerHeight] will be used. If this is also null, the default value is 56.0.

### headerHintStyle

The style to use for the [viewHintText] on the search view.

If null, the value of [SearchViewThemeData.headerHintStyle] will be used. If this is also null, the value of [headerTextStyle] will be used. If this is also null, defaults to the `bodyLarge` text style from the current [Theme]. The default text color is [ColorScheme.onSurfaceVariant].

### headerTextStyle

The style to use for the text being edited on the search view.

If null, defaults to the `bodyLarge` text style from the current [Theme]. The default text color is [ColorScheme.onSurface].

### isFullScreen

Whether the search view grows to fill the entire screen when the [SearchAnchor] is tapped.

By default, the search view is full-screen on mobile devices. On other platforms, the search view only grows to a specific size that is determined by the anchor and the default size.

### keyboardType

The type of action button to use for the keyboard.

Defaults to the default value specified in [TextField].

### searchController

An optional controller that allows opening and closing of the search view from other widgets.

If this is null, one internal search controller is created automatically and it is used to open the search view when the user taps on the anchor.

### shrinkWrap

Whether the search view should shrink-wrap its contents.

Has no effect if the search view is full-screen.

If null, the value of [SearchViewThemeData.shrinkWrap] will be used. If this is also null, then the default value is `false`.

### smartDashesType

Configures how smart dashes are handled in the text field used by this [SearchAnchor].

For example, when enabled, double hyphens (`--`) may be automatically replaced with an em dash (`—`) on iOS.

Defaults to [SmartDashesType.enabled].

See also:

- [TextField.smartDashesType], which provides the same configuration option on a standalone [TextField].

### smartQuotesType

Configures how smart quotes are handled in the text field used by this [SearchAnchor].

For example, when enabled, straight quotes (`"`) may be automatically replaced with curly quotes (`“ ”`) on iOS.

Defaults to [SmartQuotesType.enabled].

See also:

- [TextField.smartQuotesType], which provides the same configuration option on a standalone [TextField].

### suggestionsBuilder

Called to get the suggestion list for the search view.

This builder is called once when the search view is first displayed, and subsequently every time the search text changes.

By default, the list returned by this builder is laid out in a [ListView]. To get a different layout, use [viewBuilder] to override.

### textCapitalization

{@macro flutter.widgets.editableText.textCapitalization}

### textInputAction

{@macro material_ui.TextField.textInputAction}

### viewBackgroundColor

The search view's background fill color.

If null, the value of [SearchViewThemeData.backgroundColor] will be used. If this is also null, then the default value is [ColorScheme.surfaceContainerHigh].

### viewBarPadding

The padding to use for the search view's search bar.

If null, then the default value is 8.0 horizontally.

### viewBuilder

Optional callback to obtain a widget to lay out the suggestion list of the search view.

Default view uses a [ListView] with a vertical scroll direction.

### viewConstraints

Optional size constraints for the search view.

By default, the search view has the same width as the anchor and is 2/3 the height of the screen. If the width and height of the view are within the [viewConstraints], the view will show its default size. Otherwise, the size of the view will be constrained by this property.

If null, the value of [SearchViewThemeData.constraints] will be used. If this is also null, then the constraints defaults to:

```dart
const BoxConstraints(minWidth: 360.0, minHeight: 240.0)
```

### viewElevation

The elevation of the search view's [Material].

If null, the value of [SearchViewThemeData.elevation] will be used. If this is also null, then default value is 6.0.

### viewHintText

Text that is displayed when the search bar's input field is empty.

### viewLeading

An optional widget to display before the text input field when the search view is open.

Typically the [viewLeading] widget is an [Icon] or an [IconButton].

Defaults to a back button which pops the view.

### viewOnChanged

Called each time the user modifies the search view's text field.

See also:

- [viewOnSubmitted], which is called when the user indicates that they are done editing the search view's text field.

### viewOnClose

Called when the search view is closed.

### viewOnOpen

Called when the search view is opened.

### viewOnSubmitted

Called when the user indicates that they are done editing the text in the text field of a search view. Typically this is called when the user presses the enter key.

See also:

- [viewOnChanged], which is called when the user modifies the text field of the search view.

### viewPadding

The padding to use for the search view.

Has no effect if the search view is full-screen.

If null, the value of [SearchViewThemeData.padding] will be used.

### viewShape

The shape of the search view's underlying [Material].

This shape is combined with [viewSide] to create a shape decorated with an outline.

If null, the value of [SearchViewThemeData.shape] will be used. If this is also null, then the default value is a rectangle shape for full-screen mode and a [RoundedRectangleBorder] shape with a 28.0 radius otherwise.

### viewSide

The color and weight of the search view's outline.

This value is combined with [viewShape] to create a shape decorated with an outline. This will be ignored if the view is full-screen.

If null, the value of [SearchViewThemeData.side] will be used. If this is also null, the search view doesn't have a side by default.

### viewSurfaceTintColor

The surface tint color of the search view's [Material].

This is not recommended for use. [Material 3 spec](https://m3.material.io/styles/color/the-color-system/color-roles) introduced a set of tone-based surfaces and surface containers in its [ColorScheme], which provide more flexibility. The intention is to eventually remove surface tint color from the framework.

If null, the value of [SearchViewThemeData.surfaceTintColor] will be used. If this is also null, then the default value is [ColorScheme.surfaceTint].

### viewTrailing

An optional widget list to display after the text input field when the search view is open.

Typically the [viewTrailing] widget list only has one or two widgets.

Defaults to an icon button which clears the text in the input field.
