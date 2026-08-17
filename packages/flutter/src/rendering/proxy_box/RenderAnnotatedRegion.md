---
title: RenderAnnotatedRegion
slug: RenderAnnotatedRegion-class
---

将 [AnnotatedRegionLayer] 插入图层树的渲染对象。

另请参阅：

- [Layer.find]，展示了如何检索此值的一个示例。
- [AnnotatedRegionLayer]，此渲染对象所创建的图层。

## 构造函数

### new

```dart
RenderAnnotatedRegion({
  required T value,
  required bool sized,
  RenderBox? child,
})
```

创建一个新的 [RenderAnnotatedRegion]，用于将 [value] 插入图层树。

如果 [sized] 为 true，会将此渲染对象的尺寸提供给该图层，用于裁剪 [Layer.find] 的结果。

[value] 和 [sized] 均不能为 null。

## 实例属性

### sized

无设置器
此渲染对象是否会将其 [size] 传递给 [AnnotatedRegionLayer]。

### value

无设置器
一个可通过 [Layer.find] 检索到的值。
