---
title: WidgetInspector
slug: WidgetInspector-class
---

一个用于检查子组件结构的组件。

在你的设备或模拟器上选择一个位置，即可查看与该位置最匹配的组件和渲染对象。所选组件的轮廓和简要摘要信息会显示在设备上，详细信息则会显示在 Flutter DevTools 中。

该检查器具有选择模式（select mode）和查看模式（view mode）两种模式。

在选择模式下，点按设备会选中与触摸位置最匹配的组件，并切换到查看模式。在设备上拖动手指会选中拖动位置下方的组件，但不会切换模式。触摸某个组件边界框的最边缘时会触发对该组件的选中，即使另一个也与该位置重叠的组件本应具有更高优先级。

在查看模式下，之前所选的组件会被勾勒出轮廓，但触摸设备的效果与检查器不存在时相同。这样便可以与应用程序进行交互，并查看所选组件的位置如何变化。点击应用程序左下角的选择图标可切换回选择模式。

## 构造函数

### new

```dart
const WidgetInspector({
  Key? key,
  required Widget child,
  required TapBehaviorButtonBuilder? tapBehaviorButtonBuilder,
  required ExitWidgetSelectionButtonBuilder? exitWidgetSelectionButtonBuilder,
  required MoveExitWidgetSelectionButtonBuilder?
  moveExitWidgetSelectionButtonBuilder,
})
```

创建一个为子组件启用检查功能的组件。

## 实例属性

### child

正在被检查的组件。

### exitWidgetSelectionButtonBuilder

一个用于创建“退出选择模式”按钮的构建器。

传递给该构建器的 `onPressed` 回调和 key 应被绑定到所返回的组件上。

### moveExitWidgetSelectionButtonBuilder

一个用于创建将“退出选择模式”按钮移动到左侧或右侧的按钮的构建器。

传递给该构建器的 `onPressed` 回调应被绑定到所返回的组件上。

该按钮的界面应根据 `leftAligned` 参数做出相应反应。

### tapBehaviorButtonBuilder

一个用于创建在启用组件选择（Select Widget）模式时改变默认点按行为的按钮的构建器。

传递给该构建器的 `onPressed` 回调应被绑定到所返回的组件上。

该按钮的界面应根据 `selectionOnTapEnabled` 参数做出相应反应。
