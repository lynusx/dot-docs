---
title: FlutterView
slug: FlutterView-class
---

A view into which a Flutter [Scene] is drawn.

Each [FlutterView] has its own layer tree that is rendered whenever [render] is called on it with a [Scene].

References to [FlutterView] objects are obtained via the [PlatformDispatcher].

## Insets and Padding

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/widgets/window_padding.mp4}

In this illustration, the black areas represent system UI that the app cannot draw over. The red area represents view padding that the view may not be able to detect gestures in and may not want to draw in. The grey area represents the system keyboard, which can cover over the bottom view padding when visible.

The [viewInsets] are the physical pixels which the operating system reserves for system UI, such as the keyboard, which would fully obscure any content drawn in that area.

The [viewPadding] are the physical pixels on each side of the display that may be partially obscured by system UI or by physical intrusions into the display, such as an overscan region on a television or a "notch" on a phone. Unlike the insets, these areas may have portions that show the user view-painted pixels without being obscured, such as a notch at the top of a phone that covers only a subset of the area. Insets, on the other hand, either partially or fully obscure the window, such as an opaque keyboard or a partially translucent status bar, which cover an area without gaps.

The [padding] property is computed from both [viewInsets] and [viewPadding]. It will allow a view inset to consume view padding where appropriate, such as when a phone's keyboard is covering the bottom view padding and so "absorbs" it.

Clients that want to position elements relative to the view padding regardless of the view insets should use the [viewPadding] property, e.g. if you wish to draw a widget at the center of the screen with respect to the iPhone "safe area" regardless of whether the keyboard is showing.

[padding] is useful for clients that want to know how much padding should be accounted for without concern for the current inset(s) state, e.g. determining whether a gesture should be considered for scrolling purposes. This value varies based on the current state of the insets. For example, a visible keyboard will consume all gestures in the bottom part of the [viewPadding] anyway, so there is no need to account for that in the [padding], which is always safe to use for such calculations.

## 实例属性

### devicePixelRatio
no setter
The number of device pixels for each logical pixel for the screen this view is displayed on.

This number might not be a power of two. Indeed, it might not even be an integer. For example, the Nexus 6 has a device pixel ratio of 3.5.

Device pixels are also referred to as physical pixels. Logical pixels are also referred to as device-independent or resolution-independent pixels.

By definition, there are roughly 38 logical pixels per centimeter, or about 96 logical pixels per inch, of the physical display. The value returned by [devicePixelRatio] is ultimately obtained either from the hardware itself, the device drivers, or a hard-coded value stored in the operating system or firmware, and may be inaccurate, sometimes by a significant margin.

The Flutter framework operates in logical pixels, so it is rarely necessary to directly deal with this property.

When this changes, [PlatformDispatcher.onMetricsChanged] is called. When using the Flutter framework, using [MediaQuery.of] to obtain the device pixel ratio (via [MediaQueryData.devicePixelRatio]), instead of directly obtaining the [devicePixelRatio] from a [FlutterView], will automatically cause any widgets dependent on this value to rebuild when it changes, without having to listen to [PlatformDispatcher.onMetricsChanged].

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.
- [Display.devicePixelRatio], which reports the DPR of the display. The value here is equal to the value exposed on [display].

### display
no setter
The [Display] this view is drawn in.

### displayCornerRadii
no setter
The radii of the display corners in physical pixels.

This is currently populated only on Android API 31+. On earlier Android versions, iOS, and other platforms, this value is `null`.

### displayFeatures
no setter
{@template dart.ui.ViewConfiguration.displayFeatures}
Areas of the display that are obstructed by hardware features.

This list is populated only on Android. If the device has no display features, this list is empty.

The coordinate space in which the [DisplayFeature.bounds] are defined spans across the screens currently in use. This means that the space between the screens is virtually part of the Flutter view space, with the [DisplayFeature.bounds] of the display feature as an obstructed area. The [DisplayFeature.type] can be used to determine if this display feature obstructs the screen or not. For example, [DisplayFeatureType.hinge] and [DisplayFeatureType.cutout] both obstruct the display, while [DisplayFeatureType.fold] is a crease in the display.

Folding [DisplayFeature]s like the [DisplayFeatureType.hinge] and [DisplayFeatureType.fold] also have a [DisplayFeature.state] which can be used to determine the posture the device is in.
{@endtemplate}

When this changes, [PlatformDispatcher.onMetricsChanged] is called.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.
- [MediaQuery.of], a simpler mechanism to access this data.

### gestureSettings
no setter
Additional configuration for touch gestures performed on this view.

For example, the touch slop defined in physical pixels may be provided by the gesture settings and should be preferred over the framework touch slop constant.

### padding
no setter
The number of physical pixels on each side of the display rectangle into which the view can render, but which may be partially obscured by system UI (such as the system notification area), or physical intrusions in the display (e.g. overscan regions on television screens or phone sensor housings).

This value is calculated by taking `max(0.0, FlutterView.viewPadding - FlutterView.viewInsets)`. This will treat a system IME that increases the bottom inset as consuming that much of the bottom padding. For example, on an iPhone X, [EdgeInsets.bottom] of [FlutterView.padding] is the same as [EdgeInsets.bottom] of [FlutterView.viewPadding] when the soft keyboard is not drawn (to account for the bottom soft button area), but will be `0.0` when the soft keyboard is visible.

When this changes, [PlatformDispatcher.onMetricsChanged] is called. When using the Flutter framework, using [MediaQuery.of] to obtain the padding (via [MediaQueryData.padding]), instead of directly obtaining the [padding] from a [FlutterView], will automatically cause any widgets dependent on the padding to rebuild when it changes, without having to listen to [PlatformDispatcher.onMetricsChanged].

The relationship between this [viewInsets], [viewPadding], and [padding] are described in more detail in the documentation for [FlutterView].

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.
- [MediaQuery.of], a simpler mechanism for the same.
- [Scaffold], which automatically applies the padding in material design applications.

### physicalConstraints
no setter
The sizing constraints in physical pixels for this view.

The view can take on any [Size] that fulfills these constraints. These constraints are typically used by an UI framework as the input for its layout algorithm to determine an appropriate size for the view. To size the view, the selected size must be provided to the [render] method and it must satisfy the constraints.

When this changes, [PlatformDispatcher.onMetricsChanged] is called.

At startup, the constraints for the view may not be known before Dart code runs. If this value is observed early in the application lifecycle, it may report constraints with all dimensions set to zero.

This value does not take into account any on-screen keyboards or other system UI. If the constraints are tight, the [padding] and [viewInsets] properties provide information about how much of each side of the view may be obscured by system UI. If the constraints are loose, this information is not known upfront.

See also:

- [physicalSize], which returns the current size of the view.

### physicalSize
no setter
The current dimensions of the rectangle as last reported by the platform into which scenes rendered in this view are drawn.

If the view is configured with loose [physicalConstraints] this value may be outdated by a few frames as it only updates when the size chosen for a frame (as provided to the [render] method) is processed by the platform. Because of this, [physicalConstraints] should be used instead of this value as the root input to the layout algorithm of UI frameworks.

When this changes, [PlatformDispatcher.onMetricsChanged] is called. When using the Flutter framework, using [MediaQuery.of] to obtain the size (via [MediaQueryData.size]), instead of directly obtaining the [physicalSize] from a [FlutterView], will automatically cause any widgets dependent on the size to rebuild when the size changes, without having to listen to [PlatformDispatcher.onMetricsChanged].

At startup, the size of the view may not be known before Dart code runs. If this value is observed early in the application lifecycle, it may report [Size.zero].

This value does not take into account any on-screen keyboards or other system UI. The [padding] and [viewInsets] properties provide information about how much of each side of the view may be obscured by system UI.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.

### platformDispatcher
The platform dispatcher that this view is registered with, and gets its information from.

### systemGestureInsets
no setter
The number of physical pixels on each side of the display rectangle into which the view can render, but where the operating system will consume input gestures for the sake of system navigation.

For example, an operating system might use the vertical edges of the screen, where swiping inwards from the edges takes users backward through the history of screens they previously visited.

When this property changes, [PlatformDispatcher.onMetricsChanged] is called.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.
- [MediaQuery.of], a simpler mechanism for the same.

### viewId
The opaque ID for this view.

### viewInsets
no setter
The number of physical pixels on each side of the display rectangle into which the view can render, but over which the operating system will likely place system UI, such as the keyboard, that fully obscures any content.

When this property changes, [PlatformDispatcher.onMetricsChanged] is called. When using the Flutter framework, using [MediaQuery.of] to obtain the insets (via [MediaQueryData.viewInsets]), instead of directly obtaining the [viewInsets] from a [FlutterView], will automatically cause any widgets dependent on the insets to rebuild when they change, without having to listen to [PlatformDispatcher.onMetricsChanged].

The relationship between this [viewInsets], [viewPadding], and [padding] are described in more detail in the documentation for [FlutterView].

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.
- [MediaQuery.of], a simpler mechanism for the same.
- [Scaffold], which automatically applies the view insets in material design applications.

### viewPadding
no setter
The number of physical pixels on each side of the display rectangle into which the view can render, but which may be partially obscured by system UI (such as the system notification area), or physical intrusions in the display (e.g. overscan regions on television screens or phone sensor housings).

Unlike [padding], this value does not change relative to [viewInsets]. For example, on an iPhone X, it will not change in response to the soft keyboard being visible or hidden, whereas [padding] will.

When this property changes, [PlatformDispatcher.onMetricsChanged] is called. When using the Flutter framework, using [MediaQuery.of] to obtain the padding (via [MediaQueryData.viewPadding]), instead of directly obtaining the [viewPadding] from a [FlutterView], will automatically cause any widgets dependent on the padding to rebuild when it changes, without having to listen to [PlatformDispatcher.onMetricsChanged].

The relationship between this [viewInsets], [viewPadding], and [padding] are described in more detail in the documentation for [FlutterView].

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.
- [MediaQuery.of], a simpler mechanism for the same.
- [Scaffold], which automatically applies the padding in material design applications.

## 实例方法

### render

```dart
void render(Scene scene, {Size? size})
```

Updates the view's rendering on the GPU with the newly provided [Scene].

This function must be called within the scope of the [PlatformDispatcher.onBeginFrame] or [PlatformDispatcher.onDrawFrame] callbacks being invoked.

If this function is called a second time during a single [PlatformDispatcher.onBeginFrame]/[PlatformDispatcher.onDrawFrame] callback sequence or called outside the scope of those callbacks, the call will be ignored.

To record graphical operations, first create a [PictureRecorder], then construct a [Canvas], passing that [PictureRecorder] to its constructor. After issuing all the graphical operations, call the [PictureRecorder.endRecording] function on the [PictureRecorder] to obtain the final [Picture] that represents the issued graphical operations.

Next, create a [SceneBuilder], and add the [Picture] to it using [SceneBuilder.addPicture]. With the [SceneBuilder.build] method you can then obtain a [Scene] object, which you can display to the user via this [render] function.

If the view is configured with loose [physicalConstraints] (i.e. [ViewConstraints.isTight] returns false) a `size` satisfying those constraints must be provided. This method does not check that the provided `size` actually meets the constraints (this should be done in a higher level), but an illegal `size` may result in undefined rendering behavior. If no `size` is provided, [physicalSize] is used instead.

See also:

- [SchedulerBinding], the Flutter framework class which manages the scheduling of frames.
- [RendererBinding], the Flutter framework class which manages layout and painting.

### updateSemantics

```dart
void updateSemantics(SemanticsUpdate update)
```

Change the retained semantics data about this [FlutterView].

[PlatformDispatcher.setSemanticsTreeEnabled] must be called with true before sending update through this method.

This function disposes the given update, which means the semantics update cannot be used further.

