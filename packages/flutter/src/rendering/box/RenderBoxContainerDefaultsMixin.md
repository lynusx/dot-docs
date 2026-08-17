---
title: RenderBoxContainerDefaultsMixin
slug: RenderBoxContainerDefaultsMixin-mixin
---

一个混入，为由 [ContainerRenderObjectMixin] 混入管理子级的盒提供有用的默认行为。

按照惯例，此类不重写父类的任何成员。相反，它提供了一些有用的函数，供子类按需调用。

## 实例方法

### defaultComputeDistanceToFirstActualBaseline

```dart
double? defaultComputeDistanceToFirstActualBaseline(
  TextBaseline baseline,
)
```

返回第一个具有基线的子级的基线。

当子级按其在子级列表中出现的顺序垂直排列显示时，这很有用。

### defaultComputeDistanceToHighestActualBaseline

```dart
double? defaultComputeDistanceToHighestActualBaseline(
  TextBaseline baseline,
)
```

返回所有子级中的最小基线值。

当子级的垂直位置不是由子级列表中的顺序决定时，这很有用。

### defaultHitTestChildren

```dart
bool defaultHitTestChildren(
  BoxHitTestResult result, {
  required Offset position,
})
```

通过反向遍历子级列表，对每个子级执行命中测试。

一旦有子级报告其包含给定的点，就在此后停止遍历。返回是否有任何子级包含给定的点。

另请参阅：

- [defaultPaint]，以与此命中测试策略相匹配的方式绘制子级。

### defaultPaint

```dart
void defaultPaint(PaintingContext context, Offset offset)
```

通过正向遍历子级列表，绘制每个子级。

另请参阅：

- [defaultHitTestChildren]，以与此绘制策略相匹配的方式实现子级的命中测试。

### getChildrenAsList

```dart
List<ChildType> getChildrenAsList()
```

返回一个包含此渲染对象所有子级的列表。

当需要随机访问此渲染对象的子级时，此函数很有用。如果是按顺序访问子级，请考虑直接遍历子级列表。
</content>
