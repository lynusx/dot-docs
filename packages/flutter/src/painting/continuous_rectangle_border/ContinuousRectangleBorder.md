---
title: ContinuousRectangleBorder
slug: ContinuousRectangleBorder-class
---

一种矩形边框，其直边与圆角之间以平滑连续的方式过渡。

{@tool snippet}

```dart
Widget build(BuildContext context) {
  return Material(
    shape: ContinuousRectangleBorder(
      borderRadius: BorderRadius.circular(28.0),
    ),
  );
}
```

{@end-tool}

另请参阅：

- [RoundedRectangleBorder]，同样创建带圆角的矩形，但它的直边是以阶跃函数（step function）的方式突变为圆形半径的圆角，而不像 [ContinuousRectangleBorder] 那样逐渐过渡。

## 构造函数

### new

```dart
const ContinuousRectangleBorder({
  BorderSide side,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
})
```

创建一个 [ContinuousRectangleBorder]。

## 实例属性

### borderRadius

每个角的半径。

负的半径值会被 [getInnerPath] 和 [getOuterPath] 限制为 0.0。
