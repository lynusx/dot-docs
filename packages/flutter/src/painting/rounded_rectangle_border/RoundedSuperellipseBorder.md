---
title: RoundedSuperellipseBorder
slug: RoundedSuperellipseBorder-class
---

一个带圆角的矩形边框，其圆角形状遵循 [RSuperellipse]。

通常与 [ShapeDecoration] 搭配使用来绘制一个模拟 iOS 设计中常见圆角矩形风格的盒子。

{@tool dartpad}
这个交互式示例演示了 [RoundedSuperellipseBorder] 的用法。

切换顶部的开关，比较 [RoundedSuperellipseBorder] 与传统的 [RoundedRectangleBorder]，观察它们之间细微的视觉差异。

使用下方的滑块调整边框的厚度和半径，实时探索其表现。

** See code in examples/api/lib/painting/rounded_superellipse_border/rounded_superellipse_border.0.dart **
{@end-tool}

另请参阅：

- [RSuperellipse]，定义了该形状。
- [RoundedRectangleBorder]，使用传统的 [RRect] 形状。

## 构造函数

### new

```dart
const RoundedSuperellipseBorder({
  BorderSide side,
  BorderRadiusGeometry? borderRadius,
})
```

创建一个圆角矩形边框。

如果未指定 `borderRadius` 或其为 null，则默认为 [BorderRadius.zero]。

## 实例属性

### borderRadius

override
每个角的半径。

## 实例方法

### copyWith

```dart
RoundedSuperellipseBorder copyWith({
  BorderSide? side,
  BorderRadiusGeometry? borderRadius,
})
```

override
返回此 RoundedSuperellipseBorder 的副本，其中给定字段被替换为新值。
