---
title: MenuController
slug: MenuController-class
---

用于管理由 [RawMenuAnchor] 子类（例如 [MenuAnchor]、[MenuBar]、[SubmenuButton]）创建的菜单的控制器。

[MenuController] 用于在菜单创建后对其进行控制和查询，提供 [open]、[close] 等方法，以及 [isOpen] 等状态访问器。

可以使用 [MenuController.maybeOf]，从 [MenuAnchor]、[MenuBar]、[SubmenuButton] 或 [RawMenuAnchor] 的后代组件的 [BuildContext] 中获取控制器。这样做不会建立依赖关系。

另请参阅：

- [MenuAnchor]：遵循 Material Design 规范的菜单锚点。
- [MenuBar]：创建菜单栏、可选接收 [MenuController] 的组件。
- [SubmenuButton]：带有管理子菜单按钮的组件。
- [RawMenuAnchor]：定义具有子菜单的区域的组件。

## 静态方法

### maybeIsOpenOf

```dart
bool? maybeIsOpenOf(BuildContext context)
```

返回距给定 `context` 最近的祖先 [RawMenuAnchor] 或 [RawMenuAnchorGroup]（如果存在）的 [MenuController.isOpen] 值；否则返回 null。

该方法会建立依赖关系，因此调用方组件会在菜单打开和关闭时重建。

### maybeOf

```dart
MenuController? maybeOf(BuildContext context)
```

返回距给定 `context` 最近的祖先 [RawMenuAnchor] 的 [MenuController]（如果存在）；否则返回 null。

该方法不会建立依赖关系，因此调用方组件不会在菜单打开、关闭或 [MenuController] 变化时重建。

## 实例属性

### isOpen

无 setter
与该 [MenuController] 关联的菜单是否处于打开状态。

## 实例方法

### close

```dart
void close()
```

关闭与该 [MenuController] 关联的菜单。

通过将 [MenuController] 传给 [MenuAnchor]、[RawMenuAnchor] 或 [RawMenuAnchorGroup] 即可建立关联。

如果菜单的锚点因祖先滚动，或视图尺寸发生变化，任何已打开的菜单都会自动关闭。

### closeChildren

```dart
void closeChildren()
```

关闭与该 [MenuController] 关联的菜单的子菜单，但不关闭菜单本身。

### open

```dart
void open({Offset? position})
```

打开与该 [MenuController] 关联的菜单。

如果给定了 `position`，菜单会在该控制器所附加的 [RawMenuAnchor] 坐标空间中的这一位置打开。

如果给定了 `position`，它会覆盖传给 [MenuAnchor] 的 [MenuAnchor.alignmentOffset]。

如果菜单的锚点因祖先滚动，或视图尺寸发生变化，任何已打开的菜单都会自动关闭。
