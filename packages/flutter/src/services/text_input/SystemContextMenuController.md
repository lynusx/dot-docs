---
title: SystemContextMenuController
slug: SystemContextMenuController-class
---

用于访问系统上下文菜单。

上下文菜单是指，例如在进行文本选择时出现的菜单。Flutter 通常会自行绘制此菜单，但此类处理的是由平台渲染的上下文菜单。

同一时间只能显示一个实例。如果系统上下文菜单已经显示，再次调用 [show] 会先将其隐藏，然后在新的 [Rect] 处重新显示。被隐藏的实例会通过 [onSystemHide] 收到通知。

目前，此系统上下文菜单与文本输入相绑定。显示的按钮及其执行的操作取决于当前活跃的 [TextInputConnection]。在没有活跃 [TextInputConnection] 的情况下使用此功能不会产生任何效果。

不再需要时应调用 [dispose]。

另请参阅：

- [ContextMenuController]，用于控制由 Flutter 绘制的上下文菜单。
- [SystemContextMenu]，将此功能封装为一个组件。
- [MediaQuery.maybeSupportsShowingSystemContextMenu]，指示是否支持系统上下文菜单。

## 构造函数

### new

```dart
SystemContextMenuController({VoidCallback? onSystemHide})
```

创建一个 [SystemContextMenuController] 实例。

在调用 [show] 之前不会显示。

## 实例属性

### isVisible

无设置器（setter）
指示此控制器管理的系统上下文菜单当前是否正在向用户显示。

### onSystemHide

当系统隐藏上下文菜单时调用。

例如，点击上下文菜单外部区域通常会导致系统直接隐藏它。Flutter 通过此回调得知上下文菜单已不再可见。

当显示新的系统上下文菜单导致另一个菜单被隐藏时，不会调用此回调。

## 实例方法

### dispose

```dart
void dispose()
```

用于在此实例将不再被使用时释放资源。

### hide

```dart
Future<void> hide()
```

隐藏此系统上下文菜单。

如果该菜单尚未显示，或已被另一个实例隐藏，则不执行任何操作。

目前仅支持 iOS 16.0 及以上版本。

另请参阅：

- [show]，用于显示被此方法隐藏的菜单。
- [MediaQuery.supportsShowingSystemContextMenu]，指示当前平台是否支持系统上下文菜单。

### show

```dart
Future<void> show(Rect targetRect)
```

在给定的 [Rect] 处锚定显示系统上下文菜单。

目前仅支持 iOS 16.0 及以上版本。调用此方法前请检查 [MediaQuery.maybeSupportsShowingSystemContextMenu]。

[Rect] 表示上下文菜单所指向的位置。例如，对于某段文本选择，这就是选区的 [Rect]。

目前，此系统上下文菜单与文本输入相绑定。在没有活跃 [TextInputConnection] 的情况下使用此功能不会产生任何效果。

同一时间只能显示一个系统上下文菜单。如果另一个系统上下文菜单已经显示，再次调用此方法会先移除旧菜单，然后再显示新菜单。

另请参阅：

- [hide]，用于隐藏由此方法显示的菜单。
- [MediaQuery.supportsShowingSystemContextMenu]，指示当前平台是否支持此方法。

### showWithItems

```dart
Future<void> showWithItems(
  Rect targetRect,
  List<IOSSystemContextMenuItemData> items,
)
```

在给定的 [Rect] 处锚定显示带有给定按钮的系统上下文菜单。

目前仅支持 iOS 16.0 及以上版本。调用此方法前请检查 [MediaQuery.maybeSupportsShowingSystemContextMenu]。

[Rect] 表示上下文菜单所指向的位置。例如，对于某段文本选择，这就是选区的 [Rect]。

`items` 指定菜单中显示的按钮。菜单中显示的按钮将与给定内容完全一致，不会根据输入框的状态自动更新。有关给定 [EditableTextState] 的默认条目，请参阅 [SystemContextMenu.getDefaultItems]。

目前，此系统上下文菜单与文本输入相绑定。在没有活跃 [TextInputConnection] 的情况下使用此功能不会产生任何效果。

同一时间只能显示一个系统上下文菜单。如果另一个系统上下文菜单已经显示，再次调用此方法会先移除旧菜单，然后再显示新菜单。

另请参阅：

- [hide]，用于隐藏由此方法显示的菜单。
- [MediaQuery.supportsShowingSystemContextMenu]，指示当前平台是否支持此方法。
