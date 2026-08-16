---
title: AnnotatedRegion
slug: AnnotatedRegion-class
---

为 layer 树中的一个区域标注一个值。

另请参阅：

- [Layer.find]，可查看如何获取该值的示例。
- [AnnotatedRegionLayer]，被推入 layer 树的 layer。

## 构造函数

### new

```dart
const AnnotatedRegion({
  Key? key,
  required Widget? child,
  required T value,
  bool sized = true,
})
```

创建一个新的标注区域，将 [value] 插入 layer 树。

[child] 和 [value] 均不可为 null。

[sized] 默认值为 true，控制该标注区域是否裁剪其子级。

## 实例属性

### sized

如果为 false，推入树中的 layer 将不会被赋予尺寸。

带有尺寸的 [AnnotatedRegionLayer] 会检查 [Layer.find] 中提供的偏移量是否在边界内，若不在边界内则返回 null。

另请参阅：

- [AnnotatedRegionLayer]，对该行为的说明。

### value

可通过 [Layer.find] 获取的值。
