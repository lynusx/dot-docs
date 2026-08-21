---
title: DrawerController
slug: DrawerController-class
---

为 [Drawer] 组件提供交互行为。

很少直接使用。抽屉控制器通常由 [Scaffold] 组件自动创建。

抽屉控制器提供了通过动画或用户交互打开和关闭抽屉的能力。关闭时，抽屉会收缩成一个半透明的手势检测区域，可用于监听边缘滑动手势。

另请参阅：

- [Drawer]，一个具有默认抽屉宽度的容器。
- [Scaffold.drawer]，[Scaffold] 中用于显示抽屉的插槽。

## 构造函数

### new

```dart
const DrawerController({
  GlobalKey? key,
  required Widget child,
  required DrawerAlignment alignment,
  bool isDrawerOpen = false,
  DrawerCallback? drawerCallback,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  Color? scrimColor,
  double? edgeDragWidth,
  bool enableOpenDragGesture = true,
  bool drawerBarrierDismissible = true,
})
```

为 [Drawer] 创建一个控制器。

很少直接使用。

[child] 参数通常是一个 [Drawer]。

## 静态方法

### maybeOf

```dart
DrawerController? maybeOf(BuildContext context)
```

包裹给定上下文的最近的 [DrawerController] 实例；如果找不到，则返回 null。

<callout-box>

典型用法如下：

```dart
DrawerController? controller = DrawerController.maybeOf(context);
```

</callout-box>

调用此方法会在 [context] 中最近的 [DrawerController] 上创建一个依赖关系（如果存在的话）。

另请参阅：

- [DrawerController.of]，与此方法类似，但如果找不到 [DrawerController] 祖先组件会触发断言。

### of

```dart
DrawerController of(BuildContext context)
```

包裹给定上下文的最近的 [DrawerController] 实例。

如果找不到该实例，此方法会在调试模式下触发断言，在发布模式下抛出异常。

调用此方法会在 [context] 中最近的 [DrawerController] 上创建一个依赖关系。

<callout-box>

典型用法如下：

```dart
DrawerController controller = DrawerController.of(context);
```

</callout-box>

## 实例属性

### alignment

[Drawer] 的对齐方式。

它控制用户应向哪个方向滑动以打开和关闭抽屉。

### child

该组件在组件树中的下级组件。

通常是一个 [Drawer]。

### dragStartBehavior

{@template material_ui.DrawerController.dragStartBehavior}
决定拖动起始行为的处理方式。

如果设为 [DragStartBehavior.start]，用于打开和关闭抽屉的拖动行为会从拖动手势在竞技场（arena）中获胜的位置开始。如果设为 [DragStartBehavior.down]，则会从首次检测到按下事件的位置开始。

一般来说，设为 [DragStartBehavior.start] 会使拖动动画更流畅，设为 [DragStartBehavior.down] 会使拖动行为的响应感觉更灵敏。

默认情况下，拖动起始行为为 [DragStartBehavior.start]。

另请参阅：

- [DragGestureRecognizer.dragStartBehavior]，给出了不同行为的示例。

{@endtemplate}

### drawerBarrierDismissible

点击 [Drawer] 背后的遮罩层是否会关闭抽屉。

默认值为 true。

如果为 false，点击遮罩层将不会关闭抽屉。

### drawerCallback

在 [Drawer] 打开或关闭时调用的可选回调。

### edgeDragWidth

水平滑动手势能够打开抽屉的区域宽度。

默认情况下，使用的值为 20.0 加上 `MediaQuery.paddingOf(context)` 中与 [alignment] 对应一侧的内边距。这样可以确保带缺口设备的拖动区域不会被遮挡。例如，如果 [alignment] 设为 [DrawerAlignment.start]，且 `TextDirection.of(context)` 设为 [TextDirection.ltr]，则会在 `MediaQuery.paddingOf(context).left` 的基础上加上 20.0。

### enableOpenDragGesture

决定是否可以通过拖动手势打开 [Drawer]。

默认情况下，拖动手势是启用的。

### isDrawerOpen

抽屉当前是打开还是关闭状态。

此参数主要供状态恢复框架使用，用于在应用被终止之前，根据目标平台上次保存的状态，将抽屉的动画控制器恢复到打开或关闭状态。

### scrimColor

抽屉打开时，用于遮盖下方内容的遮罩层颜色。

如果为 null，则使用 [DrawerThemeData.scrimColor]；如果该值也为 null，则默认使用 [Colors.black54]。
