---
title: RoundedRectangleBorder
slug: RoundedRectangleBorder-class
---

一个带圆角的矩形边框。

通常与 [ShapeDecoration] 搭配使用来绘制带圆角矩形的盒子。

该形状可以与 [CircleBorder] 互相插值。

另请参阅：

- [BorderSide]，用于描述盒子的每一条边。
- [Border]，与 [BoxDecoration] 搭配使用时也可以描述圆角矩形。
- [RoundedSuperellipseBorder]，使用一种更平滑的形状，类似 iOS 设计中使用的形状。

## 构造函数

### new

```dart
const RoundedRectangleBorder({
  BorderSide side,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
})
```

创建一个圆角矩形边框。

## 实例属性

### borderRadius

override
每个角的半径。

## 实例方法

### copyWith

```dart
RoundedRectangleBorder copyWith({
  BorderSide? side,
  BorderRadiusGeometry? borderRadius,
})
```

override
返回此 RoundedRectangleBorder 的副本，其中给定字段被替换为新值。
