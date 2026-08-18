---
title: DrawerController
slug: DrawerController-class
---

Provides interactive behavior for [Drawer] widgets.

Rarely used directly. Drawer controllers are typically created automatically by [Scaffold] widgets.

The drawer controller provides the ability to open and close a drawer, either via an animation or via user interaction. When closed, the drawer collapses to a translucent gesture detector that can be used to listen for edge swipes.

See also:

- [Drawer], a container with the default width of a drawer.
- [Scaffold.drawer], the [Scaffold] slot for showing a drawer.

## 构造函数

### new

```dart
const DrawerController({
  GlobalKey? key,
  required Widget child,
  required DrawerAlignment alignment,
  bool isDrawerOpen = false,
  DrawerCallback? drawerCallback,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  Color? scrimColor,
  double? edgeDragWidth,
  bool enableOpenDragGesture = true,
  bool drawerBarrierDismissible = true,
})
```

Creates a controller for a [Drawer].

Rarely used directly.

The [child] argument is typically a [Drawer].

## 静态方法

### maybeOf

```dart
DrawerController? maybeOf(BuildContext context)
```

The closest instance of [DrawerController] that encloses the given context, or null if none is found.

{@tool snippet} Typical usage is as follows:

```dart
DrawerController? controller = DrawerController.maybeOf(context);
```

{@end-tool}

Calling this method will create a dependency on the closest [DrawerController] in the [context], if there is one.

See also:

- [DrawerController.of], which is similar to this method, but asserts if no [DrawerController] ancestor is found.

### of

```dart
DrawerController of(BuildContext context)
```

The closest instance of [DrawerController] that encloses the given context.

If no instance is found, this method will assert in debug mode and throw an exception in release mode.

Calling this method will create a dependency on the closest [DrawerController] in the [context].

{@tool snippet} Typical usage is as follows:

```dart
DrawerController controller = DrawerController.of(context);
```

{@end-tool}

## 实例属性

### alignment

The alignment of the [Drawer].

This controls the direction in which the user should swipe to open and close the drawer.

### child

The widget below this widget in the tree.

Typically a [Drawer].

### dragStartBehavior

{@template flutter.material.DrawerController.dragStartBehavior}
Determines the way that drag start behavior is handled.

If set to [DragStartBehavior.start], the drag behavior used for opening and closing a drawer will begin at the position where the drag gesture won the arena. If set to [DragStartBehavior.down] it will begin at the position where a down event is first detected.

In general, setting this to [DragStartBehavior.start] will make drag animation smoother and setting it to [DragStartBehavior.down] will make drag behavior feel slightly more reactive.

By default, the drag start behavior is [DragStartBehavior.start].

See also:

- [DragGestureRecognizer.dragStartBehavior], which gives an example for the different behaviors.

{@endtemplate}

### drawerBarrierDismissible

Whether tapping the barrier behind the [Drawer] dismisses it.

Defaults to true.

If false, tapping the barrier will not dismiss the drawer.

### drawerCallback

Optional callback that is called when a [Drawer] is opened or closed.

### edgeDragWidth

The width of the area within which a horizontal swipe will open the drawer.

By default, the value used is 20.0 added to the padding edge of `MediaQuery.paddingOf(context)` that corresponds to [alignment]. This ensures that the drag area for notched devices is not obscured. For example, if [alignment] is set to [DrawerAlignment.start] and `TextDirection.of(context)` is set to [TextDirection.ltr], 20.0 will be added to `MediaQuery.paddingOf(context).left`.

### enableOpenDragGesture

Determines if the [Drawer] can be opened with a drag gesture.

By default, the drag gesture is enabled.

### isDrawerOpen

Whether or not the drawer is opened or closed.

This parameter is primarily used by the state restoration framework to restore the drawer's animation controller to the open or closed state depending on what was last saved to the target platform before the application was killed.

### scrimColor

The color to use for the scrim that obscures the underlying content while a drawer is open.

If this is null, then [DrawerThemeData.scrimColor] is used. If that is also null, then it defaults to [Colors.black54].
