---
title: Expanded
slug: Expanded-class
---

一个扩展 [Row]、[Column] 或 [Flex] 中某个子组件的组件，使该子组件填满可用空间。

使用 [Expanded] 组件，可以让 [Row]、[Column] 或 [Flex] 中的某个子组件沿主轴方向（例如 [Row] 的水平方向，或 [Column] 的垂直方向）扩展以填满可用空间。如果有多个子组件被扩展，可用空间会根据 [flex] 因子在它们之间分配。

[Expanded] 组件必须是 [Row]、[Column] 或 [Flex] 的后代，并且从 [Expanded] 组件到其所在的 [Row]、[Column] 或 [Flex] 之间的路径上，只能包含 [StatelessWidget] 或 [StatefulWidget]（不能包含其他类型的组件，比如 [RenderObjectWidget]）。

{@youtube 560 315 https://www.youtube.com/watch?v=_rnZaagadyo}

{@tool dartpad}
本示例展示了如何在 [Column] 中使用 [Expanded] 组件，让其中间的子组件（这里是一个 [Container]）扩展以填满空间。

![This results in two thin blue boxes with a larger amber box in between.](https://flutter.github.io/assets-for-api-docs/assets/widgets/expanded_column.png)

** See code in examples/api/lib/widgets/basic/expanded.0.dart **
{@end-tool}

{@tool dartpad}
本示例展示了如何在 [Row] 中让多个子组件同时使用 [Expanded]，并利用 [flex] 因子来确定可用空间的分配优先级。

![This results in a wide amber box, followed by a thin blue box, with a medium width amber box at the end.](https://flutter.github.io/assets-for-api-docs/assets/widgets/expanded_row.png)

** See code in examples/api/lib/widgets/basic/expanded.1.dart **
{@end-tool}

另请参阅：

- [Flexible]，它不会强制子组件填满可用空间。
- [Spacer]，一个占据与其 flex 值成比例空间的组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Expanded({Key? key, int flex, required Widget child})
```

创建一个扩展 [Row]、[Column] 或 [Flex] 中某个子组件的组件，使该子组件沿该 flex 组件的主轴方向填满可用空间。
