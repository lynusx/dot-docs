---
title: ContextMenuController
slug: ContextMenuController-class
---

在给定位置构建并管理一个上下文菜单。

整个应用中同一时刻只能显示一个上下文菜单。对该类的某个实例调用 [show] 会隐藏其他任何已显示的实例。

{@tool dartpad}
这个示例展示了如何使用 GestureDetector，在组件子树中接收到右键点击或长按时，在任意位置显示一个上下文菜单。

** See code in examples/api/lib/material/context_menu/context_menu_controller.0.dart **
{@end-tool}

另请参阅：

- [BrowserContextMenu]，可用于在 web 上禁用浏览器自带的上下文菜单，改为显示由 Flutter 渲染的上下文菜单。

## 构造函数

### new

```dart
ContextMenuController({VoidCallback? onRemove})
```

创建一个可以通过 [show] 显示的上下文菜单。

## 静态方法

### removeAny

```dart
void removeAny()
```

从界面上移除当前显示的上下文菜单。

如果当前没有显示任何上下文菜单，则不执行任何操作。

如果某个菜单被移除，且该菜单在创建时提供了 [onRemove] 回调，那么该回调会被调用。

另请参阅：

- [remove]，只移除当前实例。

## 实例属性

### isShown

无 setter
当且仅当该菜单当前正在显示时为 true。

### onRemove

该菜单被移除时调用。

## 实例方法

### markNeedsBuild

```dart
void markNeedsBuild()
```

使底层的 [OverlayEntry] 在下一次管线刷新（pipeline flush）时重建。

如果 `contextMenuBuilder` 的输出发生了变化，就有必要调用此函数。

如果上下文菜单当前未显示，调用此方法会报错。

另请参阅：

- [OverlayEntry.markNeedsBuild]

### remove

```dart
void remove()
```

从界面上移除该菜单。

如果该实例当前未显示，则不执行任何操作。换句话说，如果当前显示的是另一个上下文菜单，那个菜单不会被移除。

此方法只应调用一次。实例被移除后无法再次显示，需要创建一个新实例。

如果创建该实例时提供了 [onRemove] 方法，它会被调用。

另请参阅：

- [removeAny]，移除任意已显示的上下文菜单实例。

### show

```dart
void show({
  required BuildContext context,
  required WidgetBuilder contextMenuBuilder,
  Widget? debugRequiredFor,
})
```

显示给定的上下文菜单。

由于同一时刻只能显示一个上下文菜单，调用此方法也会移除其他任何正在显示的上下文菜单。
