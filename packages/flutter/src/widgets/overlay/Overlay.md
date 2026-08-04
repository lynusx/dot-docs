---
title: Overlay
slug: Overlay-class
---

A stack of entries that can be managed independently.

Overlays let independent child widgets "float" visual elements on top of other widgets by inserting them into the overlay's stack. The overlay lets each of these widgets manage their participation in the overlay using [OverlayEntry] objects.

Although you can create an [Overlay] directly, it's most common to use the overlay created by the [Navigator] in a [WidgetsApp], [CupertinoApp] or a [MaterialApp]. The navigator uses its overlay to manage the visual appearance of its routes.

The [Overlay] widget uses a custom stack implementation, which is very similar to the [Stack] widget. The main use case of [Overlay] is related to navigation and being able to insert widgets on top of the pages in an app. For layout purposes unrelated to navigation, consider using [Stack] instead.

An [Overlay] widget requires a [Directionality] widget to be in scope, so that it can resolve direction-sensitive coordinates of any [Positioned.directional] children.

For widgets drawn in an [OverlayEntry], do not assume that the size of the [Overlay] is the size returned by [MediaQuery.sizeOf]. Nested overlays can have different sizes.

{@tool dartpad}
This example shows how to use the [Overlay] to highlight the [NavigationBar] destination.

** See code in examples/api/lib/widgets/overlay/overlay.0.dart **
{@end-tool}

See also:

- [OverlayEntry], the class that is used for describing the overlay entries.
- [OverlayState], which is used to insert the entries into the overlay.
- [WidgetsApp], which inserts an [Overlay] widget indirectly via its [Navigator].
- [MaterialApp], which inserts an [Overlay] widget indirectly via its [Navigator].
- [CupertinoApp], which inserts an [Overlay] widget indirectly via its [Navigator].
- [Stack], which allows directly displaying a stack of widgets.

## 构造函数

### new

```dart
const Overlay({
  Key? key,
  List<OverlayEntry> initialEntries = const <OverlayEntry>[],
  Clip clipBehavior = Clip.hardEdge,
  bool alwaysSizeToContent = false,
})
```

Creates an overlay.

The initial entries will be inserted into the overlay when its associated [OverlayState] is initialized.

Rather than creating an overlay, consider using the overlay that is created by the [Navigator] in a [WidgetsApp], [CupertinoApp], or a [MaterialApp] for the application.

## 静态方法

### maybeOf

```dart
OverlayState? maybeOf(
  BuildContext context, {
  bool rootOverlay = false,
})
```

The [OverlayState] from the closest instance of [Overlay] that encloses the given context within the closest [LookupBoundary], if any.

Typical usage is as follows:

```dart
OverlayState? overlay = Overlay.maybeOf(context);
```

{@macro flutter.widgets.Overlay.of}

See also:

- [Overlay.of] for a similar function that returns a non-nullable result and throws if an [Overlay] is not found.

### of

```dart
OverlayState of(
  BuildContext context, {
  bool rootOverlay = false,
  Widget? debugRequiredFor,
})
```

The [OverlayState] from the closest instance of [Overlay] that encloses the given context within the closest [LookupBoundary], and, in debug mode, will throw if one is not found.

In debug mode, if the `debugRequiredFor` argument is provided and an overlay isn't found, then this function will throw an exception containing the runtime type of the given widget in the error message. The exception attempts to explain that the calling [Widget] (the one given by the `debugRequiredFor` argument) needs an [Overlay] to be present to function. If `debugRequiredFor` is not supplied, then the error message is more generic.

Typical usage is as follows:

```dart
OverlayState overlay = Overlay.of(context);
```

{@template flutter.widgets.Overlay.of}
If `rootOverlay` is set to true, the state from the furthest instance of this class is given instead. Useful for installing overlay entries above all subsequent instances of [Overlay].
{@endtemplate}

See also:

- [Overlay.maybeOf] for a similar function that returns null if an [Overlay] is not found.

### wrap

```dart
Widget wrap({
  Key? key,
  Clip clipBehavior = Clip.hardEdge,
  bool alwaysSizeToContent = false,
  required Widget child,
})
```

Wrap the provided `child` in an [Overlay] to allow other visual elements (packed in [OverlayEntry]s) to float on top of the child.

This is a convenience method over the regular [Overlay] constructor: It creates an [Overlay] and puts the provided `child` in an [OverlayEntry] at the bottom of that newly created Overlay.

## 实例属性

### alwaysSizeToContent
Determines that the overlay should always size itself to content.

Normally overlay will only size itself to content if the incoming constraints are infinite and there is a [OverlayEntry] that can size the overlay. Setting this to `true` will force this behavior even for finite (but possibly loose) constraints.

Setting this to true requires an [OverlayEntry] that can size the overlay based on itself ([OverlayEntry.canSizeOverlay] set to true). If not provided an exception is thrown.

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### initialEntries
The entries to include in the overlay initially.

These entries are only used when the [OverlayState] is initialized. If you are providing a new [Overlay] description for an overlay that's already in the tree, then the new entries are ignored.

To add entries to an [Overlay] that is already in the tree, use [Overlay.of] to obtain the [OverlayState] (or assign a [GlobalKey] to the [Overlay] widget and obtain the [OverlayState] via [GlobalKey.currentState]), and then use [OverlayState.insert] or [OverlayState.insertAll].

To remove an entry from an [Overlay], use [OverlayEntry.remove].

