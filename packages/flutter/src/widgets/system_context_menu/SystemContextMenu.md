---
title: SystemContextMenu
slug: SystemContextMenu-class
---

在 Flutter 视图之上显示系统上下文菜单。

目前仅支持 iOS 16.0 及以上版本，在其他平台上不显示任何内容。

上下文菜单是指例如在进行文本选择时出现的菜单。Flutter 通常会自行绘制这个菜单，但此类处理的是由平台渲染的上下文菜单。

同一时间只能显示一个系统上下文菜单。如果在系统上下文菜单已经显示时构建此组件，会隐藏旧菜单并显示新的菜单。当系统上下文菜单被隐藏时，会通过 [onSystemHide] 通知。

传入 [items] 以指定菜单中会出现的按钮。任何没有标题的菜单项都会从 [WidgetsLocalizations] 获得一个默认标题。

默认情况下，[items] 会被设置为 [getDefaultItems] 的返回结果。此方法会考虑 [EditableTextState] 的状态，因此，例如只有在当前存在可复制的选区时，才会包含 [IOSSystemContextMenuItemCopy]。

要检查当前设备是否支持显示系统上下文菜单，请调用 [isSupported]。

{@tool dartpad}
本示例展示了如何创建一个 [TextField]，使其在支持的平台上使用系统上下文菜单，并且在用户按下“粘贴”按钮时不显示系统通知。

** See code in examples/api/lib/widgets/system_context_menu/system_context_menu.0.dart **
{@end-tool}

另请参阅：

- [SystemContextMenuController]，它直接控制系统上下文菜单的隐藏和显示。

## 构造函数

### _

```dart
const SystemContextMenu._({
  Key? key,
  required Rect anchor,
  required List<IOSSystemContextMenuItem> items,
  VoidCallback? onSystemHide,
})
```

创建一个指向给定 [anchor] 的 [SystemContextMenu] 实例。

### editableText

```dart
SystemContextMenu.editableText({
  Key? key,
  required EditableTextState editableTextState,
  List<IOSSystemContextMenuItem>? items,
})
```

为给定的 [EditableTextState] 所指示的字段创建一个 [SystemContextMenu] 实例。

## 静态方法

### getDefaultItems

```dart
List<IOSSystemContextMenuItem> getDefaultItems(
  EditableTextState editableTextState,
)
```

给定 [EditableTextState] 对应的默认 [items]。

例如，只有当 [EditableTextState] 所代表的字段存在选区时，才会包含 [IOSSystemContextMenuItemCopy]。

另请参阅：

- [EditableTextState.contextMenuButtonItems]，它为由 Flutter 渲染的上下文菜单提供默认的 [ContextMenuButtonItem]。

### isSupported

```dart
bool isSupported(BuildContext context)
```

当前设备是否支持显示系统上下文菜单。

目前，这仅在较新版本的 iOS 上受支持。

另请参阅：

- [isSupportedByField]，它使用此方法来判断某个具体的 [EditableTextState] 是否支持系统上下文菜单。

### isSupportedByField

```dart
bool isSupportedByField(EditableTextState editableTextState)
```

给定的字段是否支持显示系统上下文菜单。

目前 [SystemContextMenu] 只在存在活动的 [TextInputConnection] 时才受支持。在无法满足此条件的情况下（例如只读字段），请改用由 Flutter 渲染的上下文菜单，例如 [AdaptiveTextSelectionToolbar]。

另请参阅：

- [isSupported]，此方法会使用它来判断平台整体上是否支持显示系统上下文菜单。

## 实例属性

### anchor

上下文菜单应指向的 [Rect]。

### items

要在系统上下文菜单中显示的项目列表。

一旦传入，无论文本输入处于何种状态，都会显示这些项目。例如，即使当前没有可复制的选区，[IOSSystemContextMenuItemCopy] 也会生成一个复制按钮。请使用 [EditableTextState] 和／或 [getDefaultItems] 的返回结果，根据输入状态添加或移除项目。

默认值为 [getDefaultItems] 的返回结果。

要添加自定义菜单项，请在 [items] 列表中传入 [IOSSystemContextMenuItemCustom] 实例。每个自定义项都需要一个标题和一个 onPressed 回调。

另请参阅：

- [IOSSystemContextMenuItemCustom]，用于创建自定义菜单项。

### onSystemHide

当系统隐藏此上下文菜单时调用。

例如，点击上下文菜单外部通常会导致系统隐藏该菜单。

当显示新的系统上下文菜单导致另一个菜单被隐藏时，不会调用此回调。
