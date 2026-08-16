---
title: BeveledRectangleBorder
slug: BeveledRectangleBorder-class
---

一种带有削平或"倒角"角部的矩形边框。

连接矩形四条边的线段，起止位置会按相应的边框圆角半径偏移，但不会超过该边的中点。如果所有边框圆角半径都超过对应边的半宽/半高，最终形状会是通过连接各边中点形成的菱形。

## 构造函数

### new

```dart
const BeveledRectangleBorder({
  BorderSide side,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
})
```

创建一种类似 [RoundedRectangleBorder] 的边框，区别在于角部由直线连接而非圆弧。

## 实例属性

### borderRadius

每个角的半径。

每个角的 [Radius] 定义了横跨该角的线段两端点。这两个端点的位置与 [RoundedRectangleBorder] 中的位置相同，但它们之间由直线连接而非圆弧。

负的半径值会被 [getInnerPath] 和 [getOuterPath] 限制为 0.0。

## 实例方法

### copyWith

```dart
BeveledRectangleBorder copyWith({
  BorderSide? side,
  BorderRadiusGeometry? borderRadius,
})
```

override
返回此 RoundedRectangleBorder 的一个副本，其中给定字段被替换为新值。
