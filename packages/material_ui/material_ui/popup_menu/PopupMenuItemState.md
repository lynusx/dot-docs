---
title: PopupMenuItemState
slug: PopupMenuItemState-class
---

[PopupMenuItem] 子类的 [State]。

默认情况下，此类实现了 Material Design 弹出菜单项的基本样式和布局。

可以重写 [buildChild] 方法，以精确调整菜单中放置的内容。默认返回 [PopupMenuItem.child]。

可以重写 [handleTap] 方法，以精确调整点击该菜单项时发生的行为。默认使用 [Navigator.pop] 从菜单路由中返回 [PopupMenuItem.value]。

此类接受两个类型参数。第二个类型参数 `W` 是使用此 [State] 的 [Widget] 的确切类型，必须是 [PopupMenuItem] 的子类。第一个类型参数 `T` 必须与该组件类的类型参数一致，表示此菜单返回值的类型。

## 实例方法

### buildChild

```dart
Widget? buildChild()
```

菜单项的内容。

由 [build] 方法使用。

默认返回 [PopupMenuItem.child]。可以重写此方法，在菜单条目中放置其他内容。

### buildSemantics

```dart
Widget buildSemantics({required Widget child})
```

为弹出菜单项构建语义包装器。

此方法创建 [Semantics] 组件，为菜单项提供无障碍信息。默认情况下，会将语义角色设置为 [SemanticsRole.menuItem]，并包含启用状态和按钮标志。

子类可以重写此方法以自定义语义属性。例如，[CheckedPopupMenuItem] 重写了此方法，改用 [SemanticsRole.menuItemCheckbox] 并包含选中状态信息。

### handleTap

```dart
void handleTap()
```

用户选择该菜单项时的处理程序。

由 [build] 方法插入的 [InkWell] 使用。

默认使用 [Navigator.pop] 从菜单路由中返回 [PopupMenuItem.value]。
