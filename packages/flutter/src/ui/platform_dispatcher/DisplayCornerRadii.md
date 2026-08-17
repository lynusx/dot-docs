---
title: DisplayCornerRadii
slug: DisplayCornerRadii-class
---

屏幕四个角的一组半径。

此类表示屏幕四角的曲率，半径值以物理像素定义。

如果某个角是方角（未圆角化），其半径为 0.0。

目前仅在 Android API 31 及以上版本上会被填充。

## 构造函数

### new

```dart
const DisplayCornerRadii({
  required double topLeft,
  required double topRight,
  required double bottomRight,
  required double bottomLeft,
})
```

创建一个 [DisplayCornerRadii]。

## 实例属性

### bottomLeft

屏幕左下角的半径，以物理像素表示。

### bottomRight

屏幕右下角的半径，以物理像素表示。

### topLeft

屏幕左上角的半径，以物理像素表示。

### topRight

屏幕右上角的半径，以物理像素表示。
