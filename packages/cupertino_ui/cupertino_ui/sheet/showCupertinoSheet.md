---
title: showCupertinoSheet
slug: showCupertinoSheet-function
---

```dart
Future<T?> showCupertinoSheet({
  required BuildContext context,
  @Deprecated(
    'Use scrollableBuilder instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  WidgetBuilder? pageBuilder,
  @Deprecated(
    'Use scrollableBuilder instead. '
    'This feature was deprecated after v3.40.0-0.2.pre.',
  )
  WidgetBuilder? builder,
  ScrollableWidgetBuilder? scrollableBuilder,
  bool useNestedNavigation = false,
  bool enableDrag = true,
  RouteSettings? settings,
  double? topGap,
  bool showDragHandle = false,
})
```

Shows a Cupertino-style sheet widget that slides up from the bottom of the screen and stacks the previous route behind the new sheet.

Learn more about [CupertinoSheetRoute] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=5H-WvH5O29I).

This is a convenience method for displaying [CupertinoSheetRoute] for most use cases. The Widget returned from `scrollableBuilder` will be used to display the content on the [CupertinoSheetRoute]. If the content of the sheet has a scrollable view, the [ScrollController] provided by `scrollableBuilder` can be used to enable the drag-to-dimiss gesture to work with the scrolling of the content. See [CupertinoSheetRoute.scrollableBuilder] for an example.

`useNestedNavigation` allows new routes to be pushed inside of a [CupertinoSheetRoute] by adding a new [Navigator] inside of the [CupertinoSheetRoute].

When `useNestedNavigation` is set to `true`, any route pushed to the stack from within the context of the [CupertinoSheetRoute] will display within that sheet. System back gestures and programmatic pops on the initial route in a sheet will also be intercepted to pop the whole [CupertinoSheetRoute]. If a custom [Navigator] setup is needed, like for example to enable named routes or the pages API, then it is recommended to directly push a [CupertinoSheetRoute] to the stack with whatever configuration needed. See [CupertinoSheetRoute] for an example that manually sets up nested navigation.

The whole sheet can be popped at once by either dragging down on the sheet, or calling [CupertinoSheetRoute.popSheet].

When `enableDrag` is set to `true` (the default), users can dismiss the sheet by dragging it down or by calling [CupertinoSheetRoute.popSheet]. When `enableDrag` is `false`, users cannot dismiss the sheet by dragging, and it can only be closed by calling [CupertinoSheetRoute.popSheet].

The `topGap` parameter can be used to customize the gap between the top of the screen and the top of the sheet as a ratio of the screen height. It should be a value between 0.0 and 0.9, where 0.0 means no gap and 0.9 means the sheet takes up only the bottom 10% of the screen. If not provided, defaults to 0.08 (8% of screen height).

When `showDragHandle` is set to `true`, then a drag handle will be placed at the top of the sheet. This flag will default to false.

iOS sheet widgets are generally designed to be tightly coupled to the context of the widget that opened the sheet. As such, it is not recommended to push a non-sheet route that covers the sheet without first popping the sheet. If necessary however, it can be done by pushing to the root [Navigator].

If `useNestedNavigation` is `false` (the default), then a [CupertinoSheetRoute] will be shown with no [Navigator] widget. Multiple calls to `showCupertinoSheet` can still be made to show multiple stacked sheets, if desired.

`showCupertinoSheet` always pushes the [CupertinoSheetRoute] to the root [Navigator]. This is to ensure the previous route animates correctly.

Returns a [Future] that resolves to the value (if any) that was passed to [Navigator.pop] when the sheet was closed.

<callout-box>

This example shows how to navigate to use [showCupertinoSheet] to display a Cupertino sheet widget with nested navigation.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/sheet/cupertino_sheet.1.dart#body}

</callout-box>

See also:

- [CupertinoSheetRoute] the basic route version of the sheet view.
- [showCupertinoDialog] which displays an iOS-styled dialog.
- <https://developer.apple.com/design/human-interface-guidelines/sheets>
