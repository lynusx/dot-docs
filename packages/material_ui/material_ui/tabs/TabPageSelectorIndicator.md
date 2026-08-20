---
title: TabPageSelectorIndicator
slug: TabPageSelectorIndicator-class
---

Displays a single circle with the specified size, border style, border color and background colors.

Used by [TabPageSelector] to indicate the selected page.

## 构造函数

### new

```dart
const TabPageSelectorIndicator({
  super.key,
  required Color backgroundColor,
  required Color borderColor,
  required double size,
  BorderStyle borderStyle = BorderStyle.solid,
})
```

Creates an indicator used by [TabPageSelector].

## 实例属性

### backgroundColor

The indicator circle's background color.

### borderColor

The indicator circle's border color.

### borderStyle

The indicator circle's border style.

Defaults to [BorderStyle.solid] if value is not specified.

### size

The indicator circle's diameter.
