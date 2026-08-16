---
title: TransformationController
slug: TransformationController-class
---

对 [ValueNotifier] 的一层简单封装，其值是表示某个变换的 [Matrix4]。

[value] 默认值为单位矩阵，即不做任何变换。

另请参阅：

- [InteractiveViewer.transformationController]，其中详细介绍了如何将 TransformationController 与 [InteractiveViewer] 配合使用。

## 构造函数

### new

```dart
TransformationController([Matrix4? value])
```

创建一个 [TransformationController] 实例。

[value] 默认值为单位矩阵，即不做任何变换。

## 实例方法

### toScene

```dart
Offset toScene(Offset viewportPoint)
```

返回给定视口坐标点对应的场景坐标点。

视口坐标点相对于父级，而场景坐标点则相对于子级——无论进行了何种变换。以某个视口坐标点调用 toScene，本质上是返回在当前变换下位于该视口坐标点之下的场景坐标。

视口的变换与子级的变换互为逆运算（例如，将子级向左移动等价于将视口向右移动）。

该方法常用于确定父级上发生的某个事件对应到子级上的位置。下面的示例展示了如何确定父级上的一次点击对应到子级上的位置。

```dart
@override
Widget build(BuildContext context) {
  return GestureDetector(
    onTapUp: (TapUpDetails details) {
      _childWasTappedAt = _transformationController.toScene(
        details.localPosition,
      );
    },
    child: InteractiveViewer(
      transformationController: _transformationController,
      child: child,
    ),
  );
}
```
