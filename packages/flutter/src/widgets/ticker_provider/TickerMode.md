---
title: TickerMode
slug: TickerMode-class
---

Enables or disables tickers (and thus animation controllers) in the widget subtree.

This only works if [AnimationController] objects are created using widget-aware ticker providers. For example, using a [TickerProviderStateMixin] or a [SingleTickerProviderStateMixin].

## 构造函数

### new

```dart
const TickerMode({
  Key? key,
  required bool enabled,
  required Widget child,
  bool forceFrames = false,
})
```

Creates a widget that enables or disables tickers and optionally forces frames.

## 静态方法

### getNotifier

```dart
ValueListenable<bool> getNotifier(BuildContext context)
```

Obtains a [ValueListenable] from the [TickerMode] surrounding the `context`, which indicates whether tickers are enabled in the given subtree.

When that [TickerMode] enables or disables tickers, the listenable notifies its listeners.

While the [ValueListenable] is stable for the lifetime of the surrounding [TickerMode], calling this method does not establish a dependency between the `context` and the [TickerMode] and the widget owning the `context` does not rebuild when the ticker mode changes from true to false or vice versa. This is preferable when the ticker mode does not impact what is currently rendered on screen, e.g. because it is only used to mute/unmute a [Ticker]. Since no dependency is established, the widget owning the `context` is also not informed when it is moved to a new location in the tree where it may have a different [TickerMode] ancestor. When this happens, the widget must manually unsubscribe from the old listenable, obtain a new one from the new ancestor [TickerMode] by calling this method again, and re-subscribe to it. [StatefulWidget]s can, for example, do this in [State.activate], which is called after the widget has been moved to a new location.

Alternatively, [of] can be used instead of this method to create a dependency between the provided `context` and the ancestor [TickerMode]. In this case, the widget automatically rebuilds when the ticker mode changes or when it is moved to a new [TickerMode] ancestor, which simplifies the management cost in the widget at the expense of some potential unnecessary rebuilds.

In the absence of a [TickerMode] widget, this function returns a [ValueListenable], whose [ValueListenable.value] is always true.

### getValuesNotifier

```dart
ValueListenable<TickerModeData> getValuesNotifier(
  BuildContext context,
)
```

Obtains a [ValueListenable] from the [TickerMode] surrounding the `context`, which indicates whether tickers are enabled in the given subtree.

When that [TickerMode] enabled or disabled tickers, the listenable notifies its listeners.

While the [ValueListenable] is stable for the lifetime of the surrounding [TickerMode], calling this method does not establish a dependency between the `context` and the [TickerMode] and the widget owning the `context` does not rebuild when the ticker mode data changes. This is preferable when the ticker mode does not impact what is currently rendered on screen, e.g. because it is only used to mute/unmute a [Ticker]. Since no dependency is established, the widget owning the `context` is also not informed when it is moved to a new location in the tree where it may have a different [TickerMode] ancestor. When this happens, the widget must manually unsubscribe from the old listenable, obtain a new one from the new ancestor [TickerMode] by calling this method again, and re-subscribe to it. [StatefulWidget]s can, for example, do this in [State.activate], which is called after the widget has been moved to a new location.

Alternatively, [of] can be used instead of this method to create a dependency between the provided `context` and the ancestor [TickerMode]. In this case, the widget automatically rebuilds when the ticker mode changes or when it is moved to a new [TickerMode] ancestor, which simplifies the management cost in the widget at the expensive of some potential unnecessary rebuilds.

In the absence of a [TickerMode] widget, this function returns a [ValueListenable], whose [ValueListenable.value] is [TickerModeData.fallback].

### merge

```dart
Widget merge({
  Key? key,
  bool? enabled,
  bool? forceFrames,
  required Widget child,
})
```

Creates a [TickerMode] that overrides the ambient ticker mode values.

The given `enabled` and `forceFrames` override the ambient values when not null; otherwise the ambient values are preserved.

### of

```dart
bool of(BuildContext context)
```

Whether tickers in the given subtree should be enabled or disabled.

This is used automatically by [TickerProviderStateMixin] and [SingleTickerProviderStateMixin] to decide if their tickers should be enabled or disabled.

In the absence of a [TickerMode] widget, this function defaults to true.

Typical usage is as follows:

```dart
// ignore: deprecated_member_use
bool tickingEnabled = TickerMode.of(context);
```

### valuesOf

```dart
TickerModeData valuesOf(BuildContext context)
```

Returns the requested ticker mode values for this subtree and establishes a dependency on the ancestor [TickerMode], if any.

This is used automatically by [TickerProviderStateMixin] and [SingleTickerProviderStateMixin] to decide if their tickers should be enabled or disabled.

In the absence of a [TickerMode] widget, this defaults to enabled tickers that don't force frames.

Typical usage is as follows:

```dart
bool tickingEnabled = TickerMode.valuesOf(context).enabled;
```

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### enabled
The requested ticker mode for this subtree.

The effective ticker mode of this subtree may differ from this value if there is an ancestor [TickerMode] with this field set to false.

If true and all ancestor [TickerMode]s are also enabled, then tickers in this subtree will tick.

If false, then tickers in this subtree will not tick regardless of any ancestor [TickerMode]s. Animations driven by such tickers are not paused, they just don't call their callbacks. Time still elapses.

### forceFrames
If true, tickers in this subtree will force frames even if frames would normally not be scheduled (e.g. even if the device's screen is turned off).

Use sparingly as this will cause significantly higher battery usage when the device should be idle.

