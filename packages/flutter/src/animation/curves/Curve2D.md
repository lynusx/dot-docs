---
title: Curve2D
slug: Curve2D-class
---

用于定义 2D 参数曲线求值 API 的抽象类。

[Curve2D] 与 [Curve] 的区别在于：它插值得到的是 [Offset] 值而不是 [double] 值，这也是名称中带有"2D"的原因。二者的 [transform] 函数都接受一个取值范围为 0.0 到 1.0（闭区间）的单一 double 值 `t` 作为输入。但与 [Curve] 不同的是，[Curve2D] 并不要求将 `t=0.0` 和 `t=1.0` 映射到特定的输出值。

传给 [transform] 的插值 `t` 值代表沿曲线的推进程度，但推进速度并不一定恒定——因此将 `t` 增加，比如说 0.1，在曲线的某一部分可能会带来很大的移动，而在另一部分几乎不会有什么移动，具体取决于曲线的定义方式。

{@tool dartpad}
此示例展示了如何使用 [Curve2D] 修改组件的位置，从而使其能够沿任意路径移动。

** See code in examples/api/lib/animation/curves/curve2_d.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const Curve2D()
```

抽象的 const 构造函数，使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例属性

### samplingSeed

无设置器
返回一个种子值，[generateSamples] 使用它为随机数生成器提供种子，以避免采样出现锯齿。

子类应重写此项并提供自定义的种子值。

除非曲线定义发生变化，否则每次调用返回的值应保持一致。

## 实例方法

### findInverse

```dart
double findInverse(double x)
```

返回与样条曲线给定 x 值相对应的参数 `t`。

此方法仅对 x 单值的曲线才能正常工作（即每个 `x` 值只对应一个 y 值，也就是说曲线不会自我循环或回绕）。对于非单值曲线，此方法只会返回给定 `x` 位置上其中一个值所对应的参数。

### generateSamples

```dart
Iterable<Curve2DSample> generateSamples({
  double start = 0.0,
  double end = 1.0,
  double tolerance = 1e-10,
})
```

通过递归细分生成一组采样点，直到达到 `tolerance` 指定的容差为止。

采样点按顺序生成。

采样点可用于高效渲染曲线，因为这些采样点构成的线段大小会随曲线的曲率而变化。它们也可用于快速近似曲线的值：在 X 方向上搜索所需范围，并在采样点之间进行线性插值，从而在所需的 X 值处得到 Y 的近似值。[CatmullRomCurve] 的内部实现正是出于此目的而使用了采样点。

该容差的计算方式为：由一个新点及其前后相邻点所构成三角形的面积。

另请参阅：

- Luiz Henrique de Figueire 关于 [该算法](http://ariel.chronotext.org/dd/defigueiredo93adaptive.pdf) 的 Graphics Gem 文章。
