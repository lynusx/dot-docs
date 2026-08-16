---
title: EdgeInsetsDirectional
slug: EdgeInsetsDirectional-class
---

一个不可变的偏移量集合，分别对应四个基本方向，但其水平方向的分量取决于书写方向。

此类可用于在 [TextDirection.ltr] 文本中表示距左侧的内边距、在 [TextDirection.rtl] 文本中表示距右侧的内边距，而无需关心当前的文本方向。

另请参阅：

- [EdgeInsets]，一个使用物理方位标签（left 和 right，而非 start 和 end）的变体。

## 构造函数

### all

```dart
const EdgeInsetsDirectional.all(double value)
```

创建一个四周偏移量均为 `value` 的边距对象。

{@tool snippet}

四周边距均为典型的 8 像素：

```dart
const EdgeInsetsDirectional.all(8.0)
```

{@end-tool}

### fromSTEB

```dart
const EdgeInsetsDirectional.fromSTEB(
  double start,
  double top,
  double end,
  double bottom,
)
```

根据 start、top、end、bottom 四个偏移量创建边距对象。

### only

```dart
const EdgeInsetsDirectional.only({
  double start = 0.0,
  double top = 0.0,
  double end = 0.0,
  double bottom = 0.0,
})
```

创建一个仅指定值非零的边距对象。

{@tool snippet}

起始一侧的缩进边距为 40 像素：

```dart
const EdgeInsetsDirectional.only(start: 40.0)
```

{@end-tool}

### symmetric

```dart
const EdgeInsetsDirectional.symmetric({
  double horizontal = 0.0,
  double vertical = 0.0,
})
```

创建一个垂直方向和水平方向偏移量对称的边距对象。

由于该内缩在任意 [TextDirection] 下都是相同的，这等同于 [EdgeInsets.symmetric]。此构造函数只是为了类型兼容性而提供的便捷方式。

{@tool snippet}
上下边距为 8 像素，水平方向无边距：

```dart
const EdgeInsetsDirectional.symmetric(vertical: 8.0)
```

{@end-tool}

## 静态属性

### zero

一个各方向偏移量均为零的 [EdgeInsetsDirectional]。

建议改用 [EdgeInsets.zero]，因为该对象效果相同，但在 [resolve] 时开销更低。

## 静态方法

### lerp

```dart
EdgeInsetsDirectional? lerp(
  EdgeInsetsDirectional? a,
  EdgeInsetsDirectional? b,
  double t,
)
```

在两个 [EdgeInsetsDirectional] 之间进行线性插值。

如果其中一个为 null，此函数将从 [EdgeInsetsDirectional.zero] 开始插值。

若要在任意类型（[EdgeInsets] 或 [EdgeInsetsDirectional]）的两个 [EdgeInsetsGeometry] 对象之间插值，可以考虑使用静态方法 [EdgeInsetsGeometry.lerp]。

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottom

距底部的偏移量。

此值在 [resolve] 方法中会不加修改地传递给 [EdgeInsets.bottom]。

### end

距结束一侧的偏移量，即用户结束阅读文本的一侧。

此值会在 [resolve] 方法中被归一化为 [EdgeInsets.left] 或 [EdgeInsets.right] 的值。

### flipped

override
no setter
一个将 [top] 与 [bottom]、[start] 与 [end] 互换后的 [EdgeInsetsDirectional]。

### start

距起始一侧的偏移量，即用户开始阅读文本的一侧。

此值会在 [resolve] 方法中被归一化为 [EdgeInsets.left] 或 [EdgeInsets.right] 的值。

### top

距顶部的偏移量。

此值在 [resolve] 方法中会不加修改地传递给 [EdgeInsets.top]。

## 实例方法

### copyWith

```dart
EdgeInsetsDirectional copyWith({
  double? start,
  double? top,
  double? end,
  double? bottom,
})
```

创建此 EdgeInsetsDirectional 的一个副本，并用给定的新值替换对应字段。

## 操作符

### %

```dart
EdgeInsetsDirectional operator %(double other)
```

override
计算每个维度按给定因子取余后的结果。

### *

```dart
EdgeInsetsDirectional operator *(double other)
```

override
将 [EdgeInsetsDirectional] 对象的每个维度按给定因子缩放。

### +

```dart
EdgeInsetsDirectional operator +(EdgeInsetsDirectional other)
```

返回两个 [EdgeInsetsDirectional] 对象之和。

### -

```dart
EdgeInsetsDirectional operator -(EdgeInsetsDirectional other)
```

返回两个 [EdgeInsetsDirectional] 对象之差。

### -

```dart
EdgeInsetsDirectional operator -()
```

override
返回每个维度均取负值后的 [EdgeInsetsDirectional] 对象。

这等同于将该对象乘以 -1.0。

### /

```dart
EdgeInsetsDirectional operator /(double other)
```

override
将 [EdgeInsetsDirectional] 对象的每个维度按给定因子相除。

### ~/

```dart
EdgeInsetsDirectional operator ~/(double other)
```

override
将 [EdgeInsetsDirectional] 对象的每个维度按给定因子做整除。
</content>
