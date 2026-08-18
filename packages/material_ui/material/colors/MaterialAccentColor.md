---
title: MaterialAccentColor
slug: MaterialAccentColor-class
---

Defines a single accent color as well a swatch of four shades of the accent color.

The color's shades are referred to by index, the colors with smaller indices are lighter, larger indices are darker. There are four valid indices: 100, 200, 400, and 700. The value of this color should be the same as the value of index 200 and [shade200].

See also:

- [Colors], which defines all of the standard material colors.
- <https://material.io/go/design-theming#color-color-schemes>

## 构造函数

### new

```dart
const MaterialAccentColor(super.primary, super.swatch)
```

Creates a color swatch with a variety of shades appropriate for accent colors.

## 实例属性

### shade100

no setter
The lightest shade.

### shade200

no setter
The default shade.

### shade400

no setter
The second darkest shade.

### shade700

no setter
The darkest shade.
