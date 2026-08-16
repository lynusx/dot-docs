---
title: BorderRadiusGeometry
slug: BorderRadiusGeometry-class
---

[BorderRadius] 的基类，支持感知文本方向的解析。

此类型的属性或参数既接受用 [BorderRadius.only] 及其变体创建的类，也接受用 [BorderRadiusDirectional.only] 及其变体创建的类。

要将类型不确定的 [BorderRadiusGeometry] 对象转换为 [BorderRadius] 对象，请调用 [resolve] 方法。

## 构造函数

### new

```dart
const BorderRadiusGeometry()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

### all

```dart
const BorderRadiusGeometry.all(Radius radius)
```

创建一个 [BorderRadius]，其所有角的半径均为 `radius`。

### circular

```dart
BorderRadiusGeometry.circular(double radius)
```

创建一个 [BorderRadius]，其所有角的半径均为 [Radius.circular(radius)]。

为获得更好的性能，请考虑改用 `const` 修饰的 [BorderRadiusGeometry.all] 构造函数。

### directional

```dart
const BorderRadiusGeometry.directional({
  Radius topStart,
  Radius topEnd,
  Radius bottomStart,
  Radius bottomEnd,
})
```

创建一个 [BorderRadiusDirectional]，仅给定的非零值生效。

其余角均为直角。

### horizontal

```dart
BorderRadiusGeometry.horizontal({
  Radius? left,
  Radius? right,
  Radius? start,
  Radius? end,
})
```

创建一个水平对称的圆角半径对象。

使用 `left` 和 `right` 属性将返回一个 [BorderRadius]，而使用 `start` 和 `end` 则会得到一个 [BorderRadiusDirectional]。这些属性不能混用。

### only

```dart
const BorderRadiusGeometry.only({
  Radius topLeft,
  Radius topRight,
  Radius bottomLeft,
  Radius bottomRight,
})
```

创建一个 [BorderRadius]，仅给定的非零值生效。

其余角均为直角。

### vertical

```dart
const BorderRadiusGeometry.vertical({Radius top, Radius bottom})
```

创建一个垂直对称的 [BorderRadius]，其中矩形顶边和底边的两个角具有相同的半径。

## 静态属性

### zero

一个所有角半径均为零的 [BorderRadius]。

## 静态方法

### lerp

```dart
BorderRadiusGeometry? lerp(
  BorderRadiusGeometry? a,
  BorderRadiusGeometry? b,
  double t,
)
```

在两个 [BorderRadiusGeometry] 对象之间进行线性插值。

若任一参数为 null，此函数将从 [BorderRadius.zero] 开始插值，且结果与非 null 参数的类型相同（若两者均为 null，则返回 null）。

若 [lerp] 应用于两个类型相同的对象（均为 [BorderRadius] 或均为 [BorderRadiusDirectional]），则返回该类型的对象（尽管类型系统未体现这一点）。否则，将返回一个表示两者组合的对象，该对象可通过 [resolve] 转换为具体的 [BorderRadius]。

{@macro dart.ui.shadow.lerp}

## 实例方法

### add

```dart
BorderRadiusGeometry add(BorderRadiusGeometry other)
```

返回两个 [BorderRadiusGeometry] 对象之和。

如果确定是在对两个 [BorderRadius] 或两个 [BorderRadiusDirectional] 对象求和，请考虑改用 `+` 操作符，它总是返回与操作数类型相同的对象，且类型标注更准确。

若 [add] 应用于两个类型相同的对象（均为 [BorderRadius] 或均为 [BorderRadiusDirectional]），则返回该类型的对象（尽管类型系统未体现这一点）。否则，将返回一个表示两者组合的对象，该对象可通过 [resolve] 转换为具体的 [BorderRadius]。

### resolve

```dart
BorderRadius resolve(TextDirection? direction)
```

将此实例转换为 [BorderRadius]，使各半径以特定的物理角（左上角、右上角等）表示，而非以依赖方向的方式表示。

另请参阅：

- [BorderRadius]，对它调用此方法是空操作（返回自身）。
- [BorderRadiusDirectional]，它会根据 `direction` 参数翻转水平方向。

### subtract

```dart
BorderRadiusGeometry subtract(BorderRadiusGeometry other)
```

返回两个 [BorderRadiusGeometry] 对象之差。

如果确定是在对两个 [BorderRadius] 或两个 [BorderRadiusDirectional] 对象执行此操作，请考虑改用二元中缀 `-` 操作符，它总是返回与操作数类型相同的对象，且类型标注更准确。

若 [subtract] 应用于两个类型相同的对象（均为 [BorderRadius] 或均为 [BorderRadiusDirectional]），则返回该类型的对象（尽管类型系统未体现这一点）。否则，将返回一个表示两者组合的对象，该对象可通过 [resolve] 转换为具体的 [BorderRadius]。

此方法返回的结果，与将参数取负（通过一元前缀 `-` 操作符，或用 `*` 操作符将参数乘以 -1.0）后再应用 [add] 的结果相同。

## 操作符

### %

```dart
BorderRadiusGeometry operator %(double other)
```

按给定因子计算每个角的余数。

此操作符返回与操作数类型相同的对象。

若将此操作符应用于混合了 [BorderRadius] 和 [BorderRadiusDirectional] 的对象，可能产生意外结果。

### *

```dart
BorderRadiusGeometry operator *(double other)
```

按给定因子缩放 [BorderRadiusGeometry] 对象的各个角。

此操作符返回与操作数类型相同的对象。

### -

```dart
BorderRadiusGeometry operator -()
```

返回一个各角半径均取负值的 [BorderRadiusGeometry] 对象。

这等同于将该对象乘以 -1.0。

此操作符返回与操作数类型相同的对象。

### /

```dart
BorderRadiusGeometry operator /(double other)
```

按给定因子除以 [BorderRadiusGeometry] 对象的各个角。

此操作符返回与操作数类型相同的对象。

### ~/

```dart
BorderRadiusGeometry operator ~/(double other)
```

按给定因子对 [BorderRadiusGeometry] 对象的各个角进行整除。

此操作符返回与操作数类型相同的对象。

若将此操作符应用于混合了 [BorderRadius] 和 [BorderRadiusDirectional] 的对象，可能产生意外结果。
