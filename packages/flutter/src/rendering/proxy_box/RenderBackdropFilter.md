---
title: RenderBackdropFilter
slug: RenderBackdropFilter-class
---

Applies a filter to the existing painted content and then paints [child].

This effect is relatively expensive, especially if the filter is non-local, such as a blur.

## 构造函数

### new

```dart
RenderBackdropFilter({
  RenderBox? child,
  ui.ImageFilter? filter,
  ImageFilterConfig? filterConfig,
  BlendMode blendMode = BlendMode.srcOver,
  bool enabled = true,
  BackdropKey? backdropKey,
})
```

Creates a backdrop filter.

Exactly one of [filter] or [filterConfig] must be provided. Providing both or neither will result in an assertion error.

The [blendMode] argument defaults to [BlendMode.srcOver].

## 实例属性

### backdropKey
no setter
The backdrop key that identifies the [BackdropGroup] this filter will read from.

The default value for the backdrop key is `null`.

### blendMode
no setter
The blend mode to use to apply the filtered background content onto the background surface.

{@macro flutter.widgets.BackdropFilter.blendMode}

### enabled
no setter
Whether or not the backdrop filter operation will be applied to the child.

### filter
no setter
The image filter to apply to the existing painted content.

For example, consider using [ui.ImageFilter.blur] to create a backdrop blur effect.

The [filter] property is equivalent to [filterConfig] (with the help of the [ImageFilterConfig.new] constructor), except for features only supported by [ImageFilterConfig] (such as the `bounds` parameter in [ImageFilterConfig.blur]).

Assigning a filter via this setter will overwrite any existing [filterConfig].

This getter should only be called when the filter is assigned via the [filter] setter, otherwise it will throw an assertion error.

### filterConfig
no setter
The configuration for the image filter to apply to the existing painted content.

For example, consider using [ImageFilterConfig.blur] to create a backdrop blur effect.

The [filterConfig] property is equivalent to [filter] (with the help of the [ImageFilterConfig.new] constructor), except for features only supported by [ImageFilterConfig] (such as the `bounds` parameter in [ImageFilterConfig.blur]).

Assigning a new [filterConfig] will overwrite any existing filter assigned via the [filter] setter.

