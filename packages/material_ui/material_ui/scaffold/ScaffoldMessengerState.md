---
title: ScaffoldMessengerState
slug: ScaffoldMessengerState-class
---

State for a [ScaffoldMessenger].

A [ScaffoldMessengerState] object can be used to [showSnackBar] or [showMaterialBanner] for every registered [Scaffold] that is a descendant of the associated [ScaffoldMessenger]. Scaffolds will register to receive [SnackBar]s and [MaterialBanner]s from their closest ScaffoldMessenger ancestor.

Typically obtained via [ScaffoldMessenger.of].

## 实例方法

### clearMaterialBanners

```dart
void clearMaterialBanners()
```

Removes all the [MaterialBanner]s currently in queue by clearing the queue and running normal exit animation on the current [MaterialBanner].

### clearSnackBars

```dart
void clearSnackBars()
```

Removes all the snackBars currently in queue by clearing the queue and running normal exit animation on the current snackBar.

### hideCurrentMaterialBanner

```dart
void hideCurrentMaterialBanner({
  MaterialBannerClosedReason reason = MaterialBannerClosedReason.hide,
})
```

Removes the current [MaterialBanner] by running its normal exit animation.

The closed completer is called after the animation is complete.

### hideCurrentSnackBar

```dart
void hideCurrentSnackBar({
  SnackBarClosedReason reason = SnackBarClosedReason.hide,
})
```

Removes the current [SnackBar] by running its normal exit animation.

The closed completer is called after the animation is complete.

### removeCurrentMaterialBanner

```dart
void removeCurrentMaterialBanner({
  MaterialBannerClosedReason reason = MaterialBannerClosedReason.remove,
})
```

Removes the current [MaterialBanner] (if any) immediately from registered [Scaffold]s.

The removed material banner does not run its normal exit animation. If there are any queued material banners, they begin their entrance animation immediately.

### removeCurrentSnackBar

```dart
void removeCurrentSnackBar({
  SnackBarClosedReason reason = SnackBarClosedReason.remove,
})
```

Removes the current [SnackBar] (if any) immediately from registered [Scaffold]s.

The removed snack bar does not run its normal exit animation. If there are any queued snack bars, they begin their entrance animation immediately.

### showMaterialBanner

```dart
ScaffoldFeatureController<MaterialBanner, MaterialBannerClosedReason>
showMaterialBanner(MaterialBanner materialBanner)
```

Shows a [MaterialBanner] across all registered [Scaffold]s. Scaffolds register to receive material banners from their closest [ScaffoldMessenger] ancestor. If there are several registered scaffolds the material banner is shown simultaneously on all of them.

A scaffold can show at most one material banner at a time. If this function is called while another material banner is already visible, the given material banner will be added to a queue and displayed after the earlier material banners have closed.

To remove the [MaterialBanner] with an exit animation, use [hideCurrentMaterialBanner] or call [ScaffoldFeatureController.close] on the returned [ScaffoldFeatureController]. To remove a [MaterialBanner] suddenly (without an animation), use [removeCurrentMaterialBanner].

See [ScaffoldMessenger.of] for information about how to obtain the [ScaffoldMessengerState].

<callout-box>

Here is an example of showing a [MaterialBanner] when the user presses a button.

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_material_banner.0.dart#body}

</callout-box>

### showSnackBar

```dart
ScaffoldFeatureController<SnackBar, SnackBarClosedReason>
showSnackBar(SnackBar snackBar, {AnimationStyle? snackBarAnimationStyle})
```

Shows a [SnackBar] across all registered [Scaffold]s. Scaffolds register to receive snack bars from their closest [ScaffoldMessenger] ancestor. If there are several registered scaffolds the snack bar is shown simultaneously on all of them.

A scaffold can show at most one snack bar at a time. If this function is called while another snack bar is already visible, the given snack bar will be added to a queue and displayed after the earlier snack bars have closed.

To control how long a [SnackBar] remains visible, use [SnackBar.duration].

To remove the [SnackBar] with an exit animation, use [hideCurrentSnackBar] or call [ScaffoldFeatureController.close] on the returned [ScaffoldFeatureController]. To remove a [SnackBar] suddenly (without an animation), use [removeCurrentSnackBar].

See [ScaffoldMessenger.of] for information about how to obtain the [ScaffoldMessengerState].

<callout-box>

Here is an example of showing a [SnackBar] when the user presses a button.

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_snack_bar.0.dart#body}

</callout-box>

## Relative positioning of floating SnackBars

A [SnackBar] with [SnackBar.behavior] set to [SnackBarBehavior.floating] is positioned above the widgets provided to [Scaffold.floatingActionButton], [Scaffold.persistentFooterButtons], and [Scaffold.bottomNavigationBar]. If some or all of these widgets take up enough space such that the SnackBar would not be visible when positioned above them, an error will be thrown. In this case, consider constraining the size of these widgets to allow room for the SnackBar to be visible.

<callout-box>

Here is an example showing how to display a [SnackBar] with [showSnackBar]

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_snack_bar.0.dart#body}

</callout-box>

<callout-box>

Here is an example showing that a floating [SnackBar] appears above [Scaffold.floatingActionButton].

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_snack_bar.1.dart#body}

</callout-box>

If [AnimationStyle.duration] is provided in the [snackBarAnimationStyle] parameter, it will be used to override the snackbar show animation duration. Otherwise, defaults to 250ms.

If [AnimationStyle.reverseDuration] is provided in the [snackBarAnimationStyle] parameter, it will be used to override the snackbar hide animation duration. Otherwise, defaults to 250ms.

To disable the snackbar animation, use [AnimationStyle.noAnimation].

<callout-box>

This sample showcases how to override [SnackBar] show and hide animation duration using [AnimationStyle] in [ScaffoldMessengerState.showSnackBar].

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_snack_bar.2.dart#body}

</callout-box>
