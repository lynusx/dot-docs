---
title: ScaffoldGeometry
slug: ScaffoldGeometry-class
---

布局完成后 [Scaffold] 组件的几何信息。

要获取给定 [BuildContext] 的 Scaffold 几何信息对应的 [ValueNotifier]，请使用 [Scaffold.geometryOf]。

ScaffoldGeometry 仅在绘制阶段可用，因为它的值是在绘制之前的动画和布局阶段计算得出的。

关于使用 [ScaffoldGeometry] 的示例，请参阅 [BottomAppBar]，它使用 [ScaffoldGeometry] 在 [FloatingActionButton] 周围绘制缺口。

关于布局 [FloatingActionButton] 时所使用的 [Scaffold] 几何信息，请参阅 [ScaffoldPrelayoutGeometry]。

## 构造函数

### new

```dart
const ScaffoldGeometry({
  double? bottomNavigationBarTop,
  Rect? floatingActionButtonArea,
})
```

创建一个描述 [Scaffold] 几何信息的对象。

## 实例属性

### bottomNavigationBarTop

从 [Scaffold] 的顶部边缘到 [Scaffold.bottomNavigationBar] 布局所在矩形顶部边缘的距离。

如果 [Scaffold.bottomNavigationBar] 为 null，则此值也为 null。

### floatingActionButtonArea

[Scaffold.floatingActionButton] 的边界矩形。

当没有显示悬浮操作按钮时，此值为 null。

## 实例方法

### copyWith

```dart
ScaffoldGeometry copyWith({
  double? bottomNavigationBarTop,
  Rect? floatingActionButtonArea,
})
```

创建此 [ScaffoldGeometry] 的一份副本，并用给定的取值替换相应字段。
