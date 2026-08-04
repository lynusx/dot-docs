---
title: PreviewBuilder
slug: PreviewBuilder-class
---

A utility class used to build a [Preview] instance.

## 构造函数

### new

```dart
PreviewBuilder()
```

Creates a [PreviewBuilder] with no initial state.

### _fromPreview

```dart
PreviewBuilder._fromPreview(Preview preview)
```

Creates a [PreviewBuilder] initialized with the values set in [preview].

## 实例属性

### brightness
{@macro widget_preview_brightness}

### group
{@macro widget_preview_group}

### localizations
{@macro widget_preview_localizations}

### name
{@macro widget_preview_name}

### size
{@macro widget_preview_size}

### textScaleFactor
{@macro widget_preview_text_scale_factor}

### theme
{@macro widget_preview_theme}

### wrapper
{@macro widget_preview_wrapper}

## 实例方法

### addWrapper

```dart
void addWrapper(WidgetWrapper newWrapper)
```

Applies [newWrapper] to the returned value of the current [wrapper].

### build

```dart
Preview build()
```

Returns the [Preview] instance created from the builder's state.

