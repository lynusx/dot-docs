---
title: BackdropFilterLayer
slug: BackdropFilterLayer-class
---

A composited layer that applies a filter to the existing contents of the scene.

## 构造函数

### new

```dart
BackdropFilterLayer({
  ui.ImageFilter? filter,
  BlendMode blendMode = BlendMode.srcOver,
})
```

Creates a backdrop filter layer.

The [filter] property must be non-null before the compositing phase of the pipeline.

The [blendMode] property defaults to [BlendMode.srcOver].

## 实例属性

### backdropKey
no setter
The backdrop key that identifies the [BackdropGroup] this filter will apply to.

The default value for the backdrop key is `null`, meaning that it's not part of a [BackdropGroup].

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

### blendMode
no setter
The blend mode to use to apply the filtered background content onto the background surface.

The default value of this property is [BlendMode.srcOver].
{@macro flutter.widgets.BackdropFilter.blendMode}

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

### filter
no setter
The filter to apply to the existing contents of the scene.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

