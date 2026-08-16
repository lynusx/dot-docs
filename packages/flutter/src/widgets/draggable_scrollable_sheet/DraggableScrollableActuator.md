---
title: DraggableScrollableActuator
slug: DraggableScrollableActuator-class
---

一个可以通知其后代 [DraggableScrollableSheet] 应将其位置重置为初始状态的组件。

如果面板已经开始覆盖比初始位置更多的主体内容，[Scaffold] 会使用此组件来通知持久化底部面板，让其得知用户点击了返回。这对使用辅助技术的用户来说很重要，因为拖拽操作对他们而言可能难以感知。

这只是对 [DraggableScrollableController] 的一层封装。它主要用于控制当前代码无法直接管理的部件树中某一部分的面板（例如库代码试图影响库使用者代码中的面板）。通常情况下，直接创建一个控制器并将其传入面板的构造函数会更简单（参见 [DraggableScrollableSheet.controller]）。

## 构造函数

### new

```dart
const DraggableScrollableActuator({Key? key, required Widget child})
```

创建一个可以通知后代 [DraggableScrollableSheet] 重置到其初始位置的组件。

[child] 参数是必需的。

## 静态方法

### reset

```dart
bool reset(BuildContext context)
```

通知任何后代 [DraggableScrollableSheet] 应重置到其初始位置。

如果存在可用的 [DraggableScrollableActuator]，并且有某个 [DraggableScrollableSheet] 正在监听更新，则返回 `true`；否则返回 `false`。

## 实例属性

### child

当在包含此子组件的 context 上调用 [reset] 方法时，该子组件的 [DraggableScrollableSheet] 后代将被重置。
