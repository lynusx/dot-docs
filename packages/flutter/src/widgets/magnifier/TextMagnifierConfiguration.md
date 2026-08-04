---
title: TextMagnifierConfiguration
slug: TextMagnifierConfiguration-class
---

A configuration object for a magnifier (e.g. in a text field).

In general, most features of the magnifier can be configured by controlling the widgets built by the [magnifierBuilder].

## 构造函数

### new

```dart
const TextMagnifierConfiguration({
  MagnifierBuilder? magnifierBuilder,
  bool shouldDisplayHandlesInMagnifier = true,
})
```

Constructs a [TextMagnifierConfiguration] from parts.

If [magnifierBuilder] is null, a default [MagnifierBuilder] will be used that does not build a magnifier.

## 静态属性

### disabled
A constant for a [TextMagnifierConfiguration] that is disabled, meaning it never builds anything, regardless of platform.

## 实例属性

### magnifierBuilder
no setter
The builder callback that creates the widget that renders the magnifier.

### shouldDisplayHandlesInMagnifier
Whether a magnifier should show the text editing handles or not.

This flag is used by [SelectionOverlay.showMagnifier] to control the order of layers in the rendering; specifically, whether to place the layer containing the handles above or below the layer containing the magnifier in the [Overlay].

