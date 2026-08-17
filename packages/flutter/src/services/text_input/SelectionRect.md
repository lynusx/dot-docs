---
title: SelectionRect
slug: SelectionRect-class
---

表示某个字符的选区矩形（selection rect）及其在文本中的位置。

用于向引擎报告当前文本选区矩形和位置数据，以支持 iPadOS 14 上的 Scribble 功能。

## 构造函数

### new

```dart
const SelectionRect({
  required int position,
  required Rect bounds,
  TextDirection direction = TextDirection.ltr,
})
```

根据文本 [position] 和 [bounds] 创建 [SelectionRect] 的构造函数。

## 实例属性

### bounds

表示此选区矩形在当前获得焦点的 [RenderEditable] 坐标空间内边界的矩形。

### direction

此选区矩形内文本的流动方向。

### position

此选区矩形在文本字符串中的位置。
