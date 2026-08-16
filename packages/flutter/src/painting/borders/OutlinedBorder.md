---
title: OutlinedBorder
slug: OutlinedBorder-class
---

一个 ShapeBorder，按 [side] 指定的宽度和颜色绘制轮廓线。

## 构造函数

### new

```dart
const OutlinedBorder({BorderSide side = BorderSide.none})
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 静态方法

### lerp

```dart
OutlinedBorder? lerp(OutlinedBorder? a, OutlinedBorder? b, double t)
```

在两个 [OutlinedBorder] 之间进行线性插值。

此方法首先尝试正向插值，依次调用 `b.lerpFrom(a, t)` 和 `a.lerpTo(b, t)`。若两者均返回 null，则在反转时间轴上尝试同样的插值，依次调用 `b.lerpTo(a, 1.0 - t)` 和 `a.lerpFrom(b, 1.0 - t)`。若以上方法均返回 null，则在 `t=0.5` 之前返回 `a`，之后返回 `b`。

{@macro dart.ui.shadow.lerp}

## 实例属性

### side

边框轮廓线的颜色和粗细。

若 [side] 为默认值 [BorderSide.none]，则不绘制轮廓线；否则轮廓线会以形状边界为中心绘制。

## 实例方法

### copyWith

```dart
OutlinedBorder copyWith({BorderSide? side})
```

若 [side] 非 null，则返回此 OutlinedBorder 的一个副本，其轮廓线将按指定的 [side] 绘制。
