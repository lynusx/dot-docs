---
title: CupertinoThumbPainter
slug: CupertinoThumbPainter-class
---

Paints an iOS-style slider thumb or switch thumb.

Used by [CupertinoSlider].

## 构造函数

### new

```dart
const CupertinoThumbPainter({
  Color color = CupertinoColors.white,
  List<BoxShadow> shadows = _kSliderBoxShadows,
})
```

Creates an object that paints an iOS-style slider thumb.

### switchThumb

```dart
const CupertinoThumbPainter.switchThumb({
  Color color = CupertinoColors.white,
  List<BoxShadow> shadows = _kSwitchBoxShadows,
})
```

Creates an object that paints an iOS-style switch thumb.

## 静态属性

### extension

The default amount the thumb should be extended horizontally when pressed.

### radius

Half the default diameter of the thumb.

## 实例属性

### color

The color of the interior of the thumb.

### shadows

The list of [BoxShadow] to paint below the thumb.

## 实例方法

### paint

```dart
void paint(Canvas canvas, Rect rect)
```

Paints the thumb onto the given canvas in the given rectangle.

Consider using [radius] and [extension] when deciding how large a rectangle to use for the thumb.
