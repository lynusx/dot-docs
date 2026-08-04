---
title: TextInputStyle
slug: TextInputStyle-class
---

Text styling information for the current input client.

See also:

- [TextInputConnection.updateStyle], which uses this class to send style information to the platform.
- [TextInputControl.updateStyle], which receives this style information in custom text input controls.

## 构造函数

### new

```dart
const TextInputStyle({
  String? fontFamily,
  double? fontSize,
  FontWeight? fontWeight,
  required TextDirection textDirection,
  required TextAlign textAlign,
  double? letterSpacing,
  double? wordSpacing,
  double? lineHeight,
})
```

Creates text styling information for the current input client.

## 实例属性

### fontFamily
The name of the font to use when painting the text (e.g., Roboto).

### fontSize
The size of fonts (in logical pixels) to use when painting the text.

### fontWeight
The typeface thickness to use when painting the text (e.g., bold).

### letterSpacing
The amount of space (in logical pixels) to add between each letter.

### lineHeight
The line height in logical pixels.

### textAlign
How the text should be aligned horizontally.

### textDirection
The directionality of the text.

### wordSpacing
The amount of space (in logical pixels) to add at each sequence of white-space (i.e. between each word).

## 实例方法

### toJson

```dart
Map<String, dynamic> toJson()
```

Returns a representation of this object as a JSON object.

