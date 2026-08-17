---
title: CustomPainterSemantics
slug: CustomPainterSemantics-class
---

包含用于描述信息的属性，这些信息绘制在 [CustomPaint] 所使用的 [Canvas] 内的一个矩形区域中。

例如，辅助技术会使用这些信息来提升应用的无障碍性。

要为 [CustomPaint] 所绘制的整幅图像构建语义描述（而非某个特定矩形），请实现 [CustomPainter.semanticsBuilder]。

另请参阅：

- [SemanticsNode]，使用此类的属性创建而来。
- [CustomPainter]，创建此类实例的类。

## 构造函数

### new

```dart
const CustomPainterSemantics({
  Key? key,
  required Rect rect,
  required SemanticsProperties properties,
  Matrix4? transform,
  Set<SemanticsTag>? tags,
})
```

创建描述画布上某个矩形的语义信息。

## 实例属性

### key

在兄弟对象列表中标识此对象。

[SemanticsNode] 会继承此键，因此当节点列表更新时，其节点会根据具有匹配键的 [CustomPainterSemantics] 进行更新。

如果此值为 null，更新算法不保证哪个 [SemanticsNode] 会用此实例进行更新。

更新时，此值会被赋给 [SemanticsNode.key]。

### properties

包含从此对象创建或更新时赋给 [SemanticsNode] 的属性。

另请参阅：

- [Semantics]，一个同样使用 [SemanticsProperties] 进行标注的组件。

### rect

此语义信息所对应的画布上盒子的位置和大小。

更新时，此值会被赋给 [SemanticsNode.rect]。

### tags

父级 [SemanticsNode] 用于确定语义树布局的标签。

更新时，此值会被赋给 [SemanticsNode.tags]。

### transform

从画布坐标系到其父级坐标系的变换。

更新时，此值会被赋给 [SemanticsNode.transform]。
