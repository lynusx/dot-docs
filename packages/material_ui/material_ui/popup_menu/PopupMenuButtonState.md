---
title: PopupMenuButtonState
slug: PopupMenuButtonState-class
---

[PopupMenuButton] 的 [State]。

参见 [showButtonMenu]，了解如何以编程方式打开按钮状态对应的弹出菜单。

## 实例方法

### showButtonMenu

```dart
void showButtonMenu()
```

一个方法，在 [PopupMenuButton] 所在位置显示一个弹出菜单，其菜单项来自 [PopupMenuButton.itemBuilder]。

默认情况下，当用户点击按钮且 [PopupMenuButton.enabled] 设置为 `true` 时会调用此方法。此外，也可以手动调用此方法来打开按钮。

可以使用 [GlobalKey] 访问 [PopupMenuButtonState]，并通过 `globalKey.currentState.showButtonMenu` 显示该按钮的菜单。
