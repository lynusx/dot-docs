---
title: CupertinoSheetRoute
slug: CupertinoSheetRoute-class
---

Route for displaying an iOS sheet styled page.

Learn more about [CupertinoSheetRoute] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=5H-WvH5O29I).

The `CupertinoSheetRoute` will slide up from the bottom of the screen and stop below the top of the screen. If the previous route is a non-sheet route, then it will animate downwards to stack behind the new sheet. If the previous route is a sheet route, then it will animate slightly upwards to look like it is laying on top of the previous stack of sheets.

Typically called by [showCupertinoSheet], which provides some boilerplate for pushing the `CupertinoSheetRoute` to the root navigator and providing simple nested navigation.

The sheet will be dismissed by dragging downwards on the screen, or a call to [CupertinoSheetRoute.popSheet].

Any time a CupertinoSheetRoute contains a large scrollable that might conflict with the dismiss drag gesture, pass the provided [ScrollController] from `scrollableBuilder` to the scrollable. A scrollable widget used within the sheet that does not use this [ScrollController] will still scroll in response to user gestures, but the drag to dismiss behavior of the sheet will not trigger. If there is no scrollable area within the sheet, this parameter can be ignored. See below for an example.

<callout-box>

This example shows how to navigate to [CupertinoSheetRoute] by using it the same as a regular route.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/sheet/cupertino_sheet.0.dart#body}

</callout-box>

<callout-box>

This example shows how to show a Cupertino Sheet with nested navigation manually set up in order to enable restorable state.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/sheet/cupertino_sheet.2.dart#body}

</callout-box>

<callout-box>

This example shows how to show a Cupertino Sheet with scrollable content.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/sheet/cupertino_sheet.3.dart#body}

</callout-box>

See also:

- [showCupertinoSheet], which is a convenience method for pushing a `CupertinoSheetRoute`, with optional nested navigation built in.

## 构造函数

### new

```dart
CupertinoSheetRoute({
  super.settings,
  WidgetBuilder? builder,
  ScrollableWidgetBuilder? scrollableBuilder,
  bool enableDrag = true,
  bool showDragHandle = false,
  double? topGap,
})
```

Creates a page route that displays an iOS styled sheet.

## 静态方法

### hasParentSheet

```dart
bool hasParentSheet(BuildContext context)
```

Checks if a Cupertino sheet view exists in the widget tree above the current context.

### popSheet

```dart
void popSheet(BuildContext context)
```

Pops the entire [CupertinoSheetRoute], if a sheet route exists in the stack.

Used if to pop an entire sheet at once, if there is nested navigation within that sheet.

## 实例属性

### builder

Builds the primary contents of the sheet route.

### scrollableBuilder

Builds the primary contents of the sheet route with a provided [ScrollController].

If the scrollable content built by this builder uses the provided [ScrollController], then when a downward drag is applied to the scrollable area while the content is scrolled to the top, the drag to dismiss behavior of the sheet will be triggered.

<callout-box>

This example shows how to show a Cupertino Sheet with scrollable content.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/sheet/cupertino_sheet.3.dart#body}

</callout-box>

### showDragHandle

Shows a drag handle at the top of the sheet.

Defaults to false.
