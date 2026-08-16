---
title: RotatedBox
slug: RotatedBox-class
---

一个将其子组件旋转整数个四分之一圈的组件。

与 [Transform] 不同（[Transform] 是在绘制前才应用变换），该对象是在布局之前应用旋转的，这意味着整个旋转后的盒子只占用旋转后子组件所需的空间。

{@youtube 560 315 https://www.youtube.com/watch?v=BFE6_UglLfQ}

{@tool snippet}

以下代码片段旋转了子组件（一段 [Text]），使其从下到上渲染，就像图表上的坐标轴标签一样：

```dart
const RotatedBox(
  quarterTurns: 3,
  child: Text('Hello World!'),
)
```

{@end-tool}

另请参阅：

- [Transform]，一种绘制效果，允许你为子组件应用任意的变换。
- [Transform.rotate]，它应用一种旋转的绘制效果。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const RotatedBox({Key? key, required int quarterTurns, Widget? child})
```

一个旋转其子组件的组件。

## 实例属性

### quarterTurns

子组件应被顺时针旋转的四分之一圈数。
