---
title: TextBox
slug: TextBox-class
---

包围一段文本片段的矩形。

这与 [Rect] 类似，但带有一个内在的 [TextDirection]。

## 构造函数

### fromLTRBD

```dart
const TextBox.fromLTRBD(
  double left,
  double top,
  double right,
  double bottom,
  TextDirection direction,
)
```

创建一个描述包含文本的方框的对象。

## 实例属性

### bottom

此文本框的下边缘。

### direction

此方框内文本流动的方向。

### end

无设置器（no setter）
对于从左到右的文本是方框的 [right] 边缘；对于从右到左的文本是方框的 [left] 边缘。

另请参阅：

- [direction]，指定文本方向。

### left

此文本框的左边缘，与方向无关。

要获取前缘（可能取决于 [direction]），可考虑使用 [start]。

### right

此文本框的右边缘，与方向无关。

要获取后缘（可能取决于 [direction]），可考虑使用 [end]。

### start

无设置器（no setter）
对于从左到右的文本是方框的 [left] 边缘；对于从右到左的文本是方框的 [right] 边缘。

另请参阅：

- [direction]，指定文本方向。

### top

此文本框的上边缘。

## 实例方法

### toRect

```dart
Rect toRect()
```

返回一个与此方框大小相同的矩形。
