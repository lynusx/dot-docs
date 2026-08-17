---
title: FlowDelegate
slug: FlowDelegate-class
---

一个控制流式布局（flow layout）外观的委托（delegate）。

流式布局针对使用变换矩阵在屏幕上移动子组件的场景进行了优化。为获得最佳性能，构造 [FlowDelegate] 时应传入一个 [Animation]，每当该委托希望改变子组件的变换矩阵时就让此动画推进（tick），并避免在每个动画帧都重新构建 [Flow] 组件本身。

另请参阅：

- [Flow]
- [RenderFlow]

## 构造函数

### new

```dart
const FlowDelegate({Listenable? repaint})
```

每当 [repaint] 通知其监听器时，该流式布局都会重新绘制。

## 实例方法

### getConstraintsForChild

```dart
BoxConstraints getConstraintsForChild(
  int i,
  BoxConstraints constraints,
)
```

重写此方法可控制传递给每个子组件的布局约束。

默认情况下，子组件会收到给定的约束，即用于确定容器尺寸的约束。子组件不必遵守给定的约束，但必须遵守返回的约束。例如，传入的约束可能要求容器的宽度恰好为 100.0、高度恰好为 100.0，但此函数可以给子组件更宽松的约束，让它们的宽高可以大于或小于 100.0 x 100.0。

如果此函数依赖于给定约束之外的其他信息，请重写 [shouldRelayout]，以指明容器何时应重新布局。

### getSize

```dart
Size getSize(BoxConstraints constraints)
```

重写此方法可控制容纳子组件的容器的尺寸。

默认情况下，流式布局会尽可能大。如果此函数返回的尺寸不满足给定的约束，返回的尺寸会被调整，使其在满足约束的前提下尽可能接近所返回的尺寸。

如果此函数依赖于给定约束之外的其他信息，请重写 [shouldRelayout]，以指明容器何时应重新布局。

### paintChildren

```dart
void paintChildren(FlowPaintingContext context)
```

重写此方法以绘制流式布局的子组件。

子组件可以按任意顺序绘制，但每个子组件最多只能被绘制一次。虽然容器会将子组件裁剪到自身边界内，但相较于让某个子组件完全绘制在容器裁剪区域之外，直接跳过该子组件的绘制效率更高。

要绘制某个子组件，请对给定的 [FlowPaintingContext]（即 `context` 参数）调用 [FlowPaintingContext.paintChild]。给定的上下文只在此函数调用的作用域内有效，其中包含的信息（例如容器的尺寸）有助于为子组件选取变换矩阵。

如果此函数依赖于给定上下文之外的其他信息，请重写 [shouldRepaint]，以指明容器何时应重新绘制。

### shouldRelayout

```dart
bool shouldRelayout(covariant FlowDelegate oldDelegate)
```

当子组件需要重新布局时，重写此方法使其返回 true。此方法应比较当前委托与给定 oldDelegate 的字段，如果字段的差异会导致布局结果不同，则返回 true。

### shouldRepaint

```dart
bool shouldRepaint(covariant FlowDelegate oldDelegate)
```

当子组件需要重新绘制时，重写此方法使其返回 true。此方法应比较当前委托与给定 oldDelegate 的字段，如果字段的差异会导致 paintChildren 的行为不同，则返回 true。

如果在构造此对象时提供了 repaint 动画参数，且该动画发生推进（tick），委托也可以借此触发重绘。相比重新构建 [Flow] 组件以更改其委托，使用这种基于动画的机制触发重绘效率更高。

即使此函数返回 false，流式容器仍可能重新绘制，例如当布局触发了绘制时（即 [shouldRelayout] 返回 true 的情况）。

### toString

```dart
String toString()
```

重写
重写此方法，可在 [debugDumpRenderTree] 等打印的调试数据中包含额外信息。

默认返回该类的 [runtimeType]。
