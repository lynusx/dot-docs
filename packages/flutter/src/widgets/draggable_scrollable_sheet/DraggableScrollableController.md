---
title: DraggableScrollableController
slug: DraggableScrollableController-class
---

控制一个 [DraggableScrollableSheet]。

可拖拽可滚动控制器（draggable scrollable controller）通常以成员变量的形式存储在 [State] 对象中，并在每次 [State.build] 中被复用。一个控制器一次只能用于控制一个面板。如果之前的面板已被 dispose，控制器可以被复用到新的面板上。

控制器的方法必须在其被传入 [DraggableScrollableSheet] 且该面板已运行完 initState 之后才能使用。

[DraggableScrollableController] 是一个 [Listenable]。每当已附加的面板尺寸发生变化时，它会通知其监听者。当面板首次附加，或已附加面板的参数发生变化但不影响面板当前尺寸时，它不会通知监听者。当 [pixels] 变化而 [size] 未变化时，它也不会触发通知。例如，当提供给已附加面板的约束发生变化时就是这种情况。

## 构造函数

### new

```dart
DraggableScrollableController()
```

为 [DraggableScrollableSheet] 创建一个控制器。

## 实例属性

### isAttached

无 setter
返回是否有任何 [DraggableScrollableController] 对象已附加到 [DraggableScrollableSheet] 上。

如果为 false，则不得调用那些与 [ScrollPosition] 交互的成员，例如 [sizeToPixels]、[size]、[animateTo] 和 [jumpTo]。

### pixels

无 setter
获取已附加面板当前的像素高度。

### size

无 setter
获取已附加面板当前的尺寸（作为父容器高度的分数）。

## 实例方法

### animateTo

```dart
Future<void> animateTo(
  double size, {
  required Duration duration,
  required Curve curve,
})
```

将已附加面板从当前尺寸动画变化到给定的 [size]（父容器高度的分数值）。

任何正在进行的面板动画都会被取消。如果面板内部的可滚动组件当前正在动画（例如响应用户的快速滑动手势），该动画也会一并被取消。

每当用户尝试手动滚动、启动了另一个动作，或面板到达其最大或最小尺寸时，动画都会被中断（例如，如果你将动画目标设为 1，但最大尺寸为 .8，动画将在到达 .8 时停止播放）。

duration 参数不能为零。若要不带动画地跳转到某个特定值，请使用 [jumpTo]。

即使 [DraggableScrollableSheet.snap] 为 true，调用 [animateTo] 后面板也不会发生吸附。吸附仅在用户拖拽后才会发生。

在组件测试中调用 [animateTo] 时，对返回的 [Future] 执行 `await` 可能会导致测试挂起并超时。请改用 [WidgetTester.pumpAndSettle]。

### jumpTo

```dart
void jumpTo(double size)
```

将已附加面板从当前尺寸跳转到给定的 [size]（父容器高度的分数值）。

如果 [size] 超出了已附加面板的最小或最大子组件尺寸范围，[jumpTo] 会改为将面板跳转到最接近的有效尺寸。

任何正在进行的面板动画都会被取消。如果面板内部的可滚动组件当前正在动画（例如响应用户的快速滑动手势），该动画也会一并被取消。

即使 [DraggableScrollableSheet.snap] 为 true，调用 [jumpTo] 后面板也不会发生吸附。吸附仅在用户拖拽后才会发生。

### pixelsToSize

```dart
double pixelsToSize(double pixels)
```

将面板的像素高度转换为尺寸（父容器高度的分数值）。

### reset

```dart
void reset()
```

将已附加面板重置为其初始尺寸（参见：[DraggableScrollableSheet.initialChildSize]）。

### sizeToPixels

```dart
double sizeToPixels(double size)
```

将面板的尺寸（父容器高度的分数值）转换为像素。
