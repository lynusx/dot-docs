---
title: TooltipPositionContext
slug: TooltipPositionContext-class
---

用于定位提示框的上下文信息。

这个不可变的数据类包含了计算提示框相对于目标组件位置所需的全部信息。

另请参阅：

- [TooltipPositionDelegate]，它使用此上下文来计算提示框的位置。

## 构造函数

### new

```dart
const TooltipPositionContext({
  required Offset target,
  required Size targetSize,
  required Size tooltipSize,
  required double verticalOffset,
  bool preferBelow = true,
  Size overlaySize = Size.infinite,
})
```

创建一个提示框位置上下文。

## 实例属性

### overlaySize

显示提示框所在的 overlay 的尺寸。

### preferBelow

提示框是否倾向于定位在目标下方。

### target

目标组件在全局坐标系中的中心点。

### targetSize

触发提示框的目标组件的尺寸。

### tooltipSize

提示框自身的尺寸。

### verticalOffset

所配置的垂直偏移量。
