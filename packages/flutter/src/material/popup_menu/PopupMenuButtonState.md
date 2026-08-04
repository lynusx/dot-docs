---
title: PopupMenuButtonState
slug: PopupMenuButtonState-class
---

The [State] for a [PopupMenuButton].

See [showButtonMenu] for a way to programmatically open the popup menu of your button state.

## 实例方法

### showButtonMenu

```dart
void showButtonMenu()
```

A method to show a popup menu with the items supplied to [PopupMenuButton.itemBuilder] at the position of your [PopupMenuButton].

By default, it is called when the user taps the button and [PopupMenuButton.enabled] is set to `true`. Moreover, you can open the button by calling the method manually.

You would access your [PopupMenuButtonState] using a [GlobalKey] and show the menu of the button with `globalKey.currentState.showButtonMenu`.

