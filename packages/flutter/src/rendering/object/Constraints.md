---
title: Constraints
slug: Constraints-class
---

一组抽象的布局约束。

具体的布局模型（如 box）会创建具体的子类，用于在父组件与子组件之间传递布局约束。

## 编写 Constraints 子类

在创建带有新布局协议的 [RenderObject] 子类时，通常需要创建一个新的 [Constraints] 子类，以表达布局算法的输入。

[Constraints] 子类应该是不可变的（所有字段均为 final）。除了针对特定布局协议可能用到的字段、构造函数和辅助方法外，还需要实现以下几个成员：

- [isTight] 获取器：如果该对象所代表的情况下 [RenderObject] 类在如何布局自身上别无选择，则应返回 true。例如，当最小宽度与最大宽度相等、且最小高度与最大高度也相等时，[BoxConstraints] 的 [isTight] 返回 true。

- [isNormalized] 获取器：如果该对象以其规范形式表示数据，则应返回 true。有时字段之间可能存在冗余，导致多种不同的表示方式具有相同的含义。例如，最小宽度大于最大宽度的 [BoxConstraints] 实例，等价于将最大宽度设为该最小宽度的实例（`2<w<1` 等价于 `2<w<2`，因为最小约束优先）。[debugAssertIsValid] 的默认实现会用到此获取器。

- [debugAssertIsValid] 方法：如果约束对象存在问题，应在此方法中进行断言。（我们采用这种方式而不是在构造函数中断言，是为了让构造函数可以是 `const`，也便于在构建有效约束的过程中临时创建无效约束。）关于可以进行的详细检查示例，请参阅 [BoxConstraints.debugAssertIsValid] 的实现。

- [==] 运算符和 [hashCode] 获取器：使约束对象可以比较是否相等。如果给渲染对象设置了相等的约束，且该对象未被标记为脏，则渲染库会避免对其重新布局。

- [toString] 方法：描述该约束，使其在 [debugDumpRenderTree] 的输出中以易读的形式呈现。

## 构造函数

### new

```dart
const Constraints()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例属性

### isNormalized

no setter
约束是否以一致的方式表达。

### isTight

no setter
在给定这些约束的情况下，是否恰好只有一种可能的尺寸。

## 实例方法

### debugAssertIsValid

```dart
bool debugAssertIsValid({
  bool isAppliedConstraint = false,
  InformationCollector? informationCollector,
})
```

断言约束是有效的。

这可能涉及比 [isNormalized] 更详细的检查。

例如，[BoxConstraints] 子类会验证约束不是 [double.nan]。

如果 `isAppliedConstraint` 参数为 true，则会强制执行更严格的规则。在检查即将于布局期间应用到 [RenderObject] 的约束时，会将此参数设为 true；而对于可能会被其他约束进一步影响的约束，则不会设置此参数。例如，验证 [RenderConstrainedBox.additionalConstraints] 有效性的断言不会设置此参数，但验证传给 [RenderObject.layout] 方法的参数的断言会设置此参数。

`informationCollector` 参数接受一个可选回调，会在即将抛出异常时被调用。收集到的信息随后会包含在错误行之后的消息中。

如果断言被禁用，则返回结果与 [isNormalized] 相同。
