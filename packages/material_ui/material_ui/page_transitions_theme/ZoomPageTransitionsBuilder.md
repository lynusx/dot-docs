---
title: ZoomPageTransitionsBuilder
slug: ZoomPageTransitionsBuilder-class
---

Used by [PageTransitionsTheme] to define a zooming [MaterialPageRoute] page transition animation that looks like the default page transition used on Android Q.

See also:

- [FadeUpwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android O.
- [OpenUpwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android P.
- [CupertinoPageTransitionsBuilder], which defines a horizontal page transition that matches native iOS page transitions.
- [PredictiveBackPageTransitionsBuilder], which defines a page transition that allows peeking behind the current route on Android.
- [FadeForwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android U.

## 构造函数

### new

```dart
const ZoomPageTransitionsBuilder({
  bool allowSnapshotting = true,
  bool allowEnterRouteSnapshotting = true,
  Color? backgroundColor,
})
```

Constructs a page transition animation that matches the transition used on Android Q.

## 实例属性

### allowEnterRouteSnapshotting

Whether to enable snapshotting on the entering route during the transition animation.

If not specified, defaults to true. If false, the route snapshotting will not be applied to the route being animating into, e.g. when transitioning from route A to route B, B will not be snapshotted.

### allowSnapshotting

Whether zoom page transitions will prefer to animate a snapshot of the entering and exiting routes.

If not specified, defaults to true.

When this value is true, zoom page transitions will snapshot the entering and exiting routes. These snapshots are then animated in place of the underlying widgets to improve performance of the transition.

Generally this means that animations that occur on the entering/exiting route while the route animation plays may appear frozen - unless they are a hero animation or something that is drawn in a separate overlay.

<callout-box>

This example shows a [MaterialApp] that disables snapshotting for the zoom transitions on Android.

{@macro material_ui.dartpad_guide}

{@example /example/lib/page_transitions_theme/page_transitions_theme.1.dart#body}

</callout-box>

See also:

- [PageRoute.allowSnapshotting], which enables or disables snapshotting on a per route basis.

### backgroundColor

The color of the scrim (background) that fades in and out during the transition.

If not provided, defaults to current theme's [ColorScheme.surface] color.
