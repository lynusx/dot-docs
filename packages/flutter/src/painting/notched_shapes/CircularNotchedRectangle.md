---
title: CircularNotchedRectangle
slug: CircularNotchedRectangle-class
---

一个带有平滑圆形缺口的矩形。

另请参阅：

- [CircleBorder]，描述圆形的 [ShapeBorder]。

## 构造函数

### new

```dart
const CircularNotchedRectangle({bool inverted = false})
```

创建一个 [CircularNotchedRectangle]。

同一个对象可以用于创建多个形状。

## 实例属性

### inverted

如果 [inverted] 为 true，缺口会放置在矩形的底部。

## 实例方法

### getOuterPath

```dart
Path getOuterPath(Rect host, Rect? guest)
```

override
创建一个 [Path]，描述带有平滑圆形缺口的矩形。

`host` 是返回形状的边界框。从概念上讲，这是应用缺口的矩形。

`guest` 是缺口所容纳的圆形的边界框。`guest` 所界定圆形内的所有点都会位于返回路径之外。

缺口是一条平滑连接 host 顶边和 guest 圆形的曲线。
