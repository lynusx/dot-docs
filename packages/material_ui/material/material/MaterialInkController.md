---
title: MaterialInkController
slug: MaterialInkController-class
---

An interface for creating [InkSplash]s and [InkHighlight]s on a [Material].

Typically obtained via [Material.of].

## 实例属性

### color

no setter
The color of the material.

### vsync

no setter
The ticker provider used by the controller.

Ink features that are added to this controller with [addInkFeature] should use this vsync to drive their animations.

## 实例方法

### addInkFeature

```dart
void addInkFeature(InkFeature feature)
```

Add an [InkFeature], such as an [InkSplash] or an [InkHighlight].

The ink feature will paint as part of this controller.

### markNeedsPaint

```dart
void markNeedsPaint()
```

Notifies the controller that one of its ink features needs to repaint.
