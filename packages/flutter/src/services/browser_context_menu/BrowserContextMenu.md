---
title: BrowserContextMenu
slug: BrowserContextMenu-class
---

控制 Web 平台上浏览器的上下文菜单。

上下文菜单是指例如右键点击或在浏览器中选中文本时出现的菜单。

在 Web 上，浏览器的上下文菜单默认是启用的，而 Flutter 自身的上下文菜单则默认隐藏。

在所有非 Web 平台上，此类不执行任何操作。

## 静态属性

### enabled

no setter
是否启用了显示浏览器的上下文菜单。

为 true 时，任何浏览器通常用于触发其上下文菜单的事件（例如右键点击）都会照常触发。为 false 时，浏览器的上下文菜单将不会显示。

即使此值为 true，浏览器的上下文菜单也可能由于对 DOM 的直接操作而不显示。例如，可以在浏览器的 JavaScript 控制台中添加/移除浏览器 `contextmenu` 事件的处理程序，而这个布尔值无法感知到这类操作。此布尔值仅反映在此处调用 [disableContextMenu] 和 [enableContextMenu] 的结果。

默认值为 true。

## 静态方法

### disableContextMenu

```dart
Future<void> disableContextMenu()
```

禁用浏览器的上下文菜单。

默认情况下，应用启动时浏览器的上下文菜单已经是启用的。

这是一个异步操作。可以认为上下文菜单是在 Future 完成时被禁用的。在此之前，[enabled] 不会反映这一变化。

另请参阅：

- [enableContextMenu]，执行相反的操作。

### enableContextMenu

```dart
Future<void> enableContextMenu()
```

启用浏览器的上下文菜单。

默认情况下，应用启动时浏览器的上下文菜单已经是启用的。通常此方法会在先调用 [disableContextMenu] 之后再被调用。

这是一个异步操作。可以认为上下文菜单是在 Future 完成时被启用的。在此之前，[enabled] 不会反映这一变化。

另请参阅：

- [disableContextMenu]，执行相反的操作。
