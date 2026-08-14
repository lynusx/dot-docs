---
title: PreviewBuilder
slug: PreviewBuilder-class
---

用于构建 [Preview] 实例的工具类。

## 构造函数

### new

```dart
PreviewBuilder()
```

创建一个没有初始状态的 [PreviewBuilder]。

### _fromPreview

```dart
PreviewBuilder._fromPreview(Preview preview)
```

创建一个 [PreviewBuilder]，并使用 [preview] 中设置的值进行初始化。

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

将 [newWrapper] 应用于当前 [wrapper] 的返回值。

### build

```dart
Preview build()
```

返回根据构建器状态创建的 [Preview] 实例。
