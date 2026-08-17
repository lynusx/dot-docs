---
title: ViewConstraints
slug: ViewConstraints-class
---

[FlutterView] 的不可变布局约束。

与 [BoxConstraints] 类似，当且仅当以下所有关系都成立时，一个 [Size] 才满足某个 [ViewConstraints]：

- [minWidth] <= [Size.width] <= [maxWidth]
- [minHeight] <= [Size.height] <= [maxHeight]

约束本身必须满足以下关系：

- 0.0 <= [minWidth] <= [maxWidth] <= [double.infinity]
- 0.0 <= [minHeight] <= [maxHeight] <= [double.infinity]

对于每个约束，[double.infinity] 都是合法值。

如需一个表示此类约束的通用类，参阅 [BoxConstraints] 类。

## 构造函数

### new

```dart
const ViewConstraints({
  double minWidth = 0.0,
  double maxWidth = double.infinity,
  double minHeight = 0.0,
  double maxHeight = double.infinity,
})
```

使用给定的约束创建 view 约束。

### tight

```dart
ViewConstraints.tight(Size size)
```

创建只有给定尺寸才能满足的 view 约束。

## 实例属性

### isTight

无设置器（no setter）
是否恰好只有一个尺寸满足该约束。

### maxHeight

满足该约束的最大高度。

可能为 [double.infinity]。

### maxWidth

满足该约束的最大宽度。

可能为 [double.infinity]。

### minHeight

满足该约束的最小高度。

### minWidth

满足该约束的最小宽度。

## 实例方法

### isSatisfiedBy

```dart
bool isSatisfiedBy(Size size)
```

给定的尺寸是否满足该约束。

## 操作符

### /

```dart
ViewConstraints operator /(double factor)
```

将每个约束参数按给定系数的倒数缩放。
