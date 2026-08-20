---
title: CupertinoPopupSurface
slug: CupertinoPopupSurface-class
---

An iOS-style component for creating modal overlays like dialogs and action sheets.

By default, [CupertinoPopupSurface] generates a rounded rectangle surface that applies two effects to the background content:

1. Background filter: Saturates and then blurs content behind the surface. 2. Overlay color: Covers the filtered background with a transparent surface color. The color adapts to the CupertinoTheme's brightness: light gray when the ambient [CupertinoTheme] brightness is [Brightness.light], and dark gray when [Brightness.dark].

The blur strength can be changed by setting [blurSigma] to a positive value, or removed by setting the [blurSigma] to 0.

The saturation effect can be removed for debugging by setting [debugIsVibrancePainted] to false. The saturation effect is not supported on web with the skwasm renderer and will not be applied regardless of the value of [debugIsVibrancePainted].

The surface color can be disabled by setting [isSurfacePainted] to false, which is useful for more complicated layouts, such as rendering divider gaps in [CupertinoAlertDialog] or rendering custom surface colors.

<callout-box>

This sample shows how to use a [CupertinoPopupSurface]. The [CupertinoPopupSurface] shows a modal popup from the bottom of the screen. Toggle the switch to configure its surface color.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/dialog/cupertino_popup_surface.0.dart#body}

</callout-box>

See also:

- [CupertinoAlertDialog], which is a dialog with a title, content, and actions.
- <https://developer.apple.com/design/human-interface-guidelines/alerts/>

## 构造函数

### new

```dart
const CupertinoPopupSurface({
  super.key,
  double blurSigma = defaultBlurSigma,
  bool isSurfacePainted = true,
  required Widget child,
})
```

Creates an iOS-style rounded rectangle popup surface.

## 静态属性

### debugIsVibrancePainted

Whether or not the area beneath this surface should be saturated with a [ColorFilter].

The appearance of the [ColorFilter] is determined by the [Brightness] value obtained from the ambient [CupertinoTheme].

The vibrance is always painted if asserts are disabled.

Defaults to true.

### defaultBlurSigma

The default strength of the blur applied to widgets underlying a [CupertinoPopupSurface].

Eyeballed from the iOS 17 simulator.

## 实例属性

### blurSigma

The strength of the gaussian blur applied to the area beneath this surface.

Defaults to [defaultBlurSigma]. Setting [blurSigma] to 0 will remove the blur filter.

### child

The widget below this widget in the tree.

### isSurfacePainted

Whether or not to paint a translucent white on top of this surface's blurred background. [isSurfacePainted] should be true for a typical popup that contains content without any dividers. A popup that requires dividers should set [isSurfacePainted] to false and then paint its own surface area.

Some popups, like iOS's volume control popup, choose to render a blurred area without any white paint covering it. To achieve this effect, [isSurfacePainted] should be set to false.

Defaults to true.
