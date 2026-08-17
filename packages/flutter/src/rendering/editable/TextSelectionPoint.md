---
title: TextSelectionPoint
slug: TextSelectionPoint-class
---

表示选区中某个点的坐标，以及该点处的文本方向，坐标相对于持有该选区的 [RenderEditable] 的左上角。

## 构造函数

### new

```dart
const TextSelectionPoint(Offset point, TextDirection? direction)
```

创建一个文本选区中某个点的描述。

## 实例属性

### direction

选区该边缘处的文本方向。

### point

选区左下角或右下角的坐标，相对于 [RenderEditable] 对象的左上角。
