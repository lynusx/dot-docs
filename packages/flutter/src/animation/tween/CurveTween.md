---
title: CurveTween
slug: CurveTween-class
---

通过给定的曲线转换给定动画的值。

此类与 [CurvedAnimation] 的区别在于：[CurvedAnimation] 将曲线应用于一个已有的 [Animation] 对象，而 [CurveTween] 可以在接收底层 [Animation] 之前先与另一个 [Tween] 链接。与 [CurvedAnimation] 不同，[CurveTween] 不添加监听器，也不持有状态，因此不需要被释放（dispose）。

（[CurvedAnimation] 还有一项额外能力：动画正向播放和反向播放时可以使用不同的曲线，这在某些场景下很有用。）

{@tool snippet}

以下代码片段展示了如何将曲线应用于由 [AnimationController] `controller` 生成的线性动画：

```dart
final Animation<double> animation = _controller.drive(
  CurveTween(curve: Curves.ease),
);
```

{@end-tool}

另请参阅：

- [CurvedAnimation]，是表达上述示例的另一种方式。
- [AnimationController]，其中有创建和释放 [AnimationController] 的示例。

## 构造函数

### new

```dart
CurveTween({required Curve curve})
```

创建一个曲线补间动画（Tween）。

## 实例属性

### curve

转换动画值时要使用的曲线。
