---
title: ScaffoldMessengerState
slug: ScaffoldMessengerState-class
---

[ScaffoldMessenger] 的 state。

[ScaffoldMessengerState] 对象可用于为与关联的 [ScaffoldMessenger] 相关联的每个已注册后代 [Scaffold] 调用 [showSnackBar] 或 [showMaterialBanner]。Scaffold 会向其最近的 ScaffoldMessenger 祖先注册，以接收 [SnackBar] 和 [MaterialBanner]。

通常通过 [ScaffoldMessenger.of] 获取。

## 实例方法

### clearMaterialBanners

```dart
void clearMaterialBanners()
```

清空队列并对当前 [MaterialBanner] 运行正常的退场动画，从而移除队列中所有的 [MaterialBanner]。

### clearSnackBars

```dart
void clearSnackBars()
```

清空队列并对当前 snackBar 运行正常的退场动画，从而移除队列中所有的 snackBar。

### hideCurrentMaterialBanner

```dart
void hideCurrentMaterialBanner({
  MaterialBannerClosedReason reason = MaterialBannerClosedReason.hide,
})
```

通过运行正常的退场动画移除当前的 [MaterialBanner]。

动画完成后会调用关闭完成回调（closed completer）。

### hideCurrentSnackBar

```dart
void hideCurrentSnackBar({
  SnackBarClosedReason reason = SnackBarClosedReason.hide,
})
```

通过运行正常的退场动画移除当前的 [SnackBar]。

动画完成后会调用关闭完成回调（closed completer）。

### removeCurrentMaterialBanner

```dart
void removeCurrentMaterialBanner({
  MaterialBannerClosedReason reason = MaterialBannerClosedReason.remove,
})
```

立即从已注册的 [Scaffold] 中移除当前的 [MaterialBanner]（如果有的话）。

被移除的 Material 横幅不会运行其正常的退场动画。如果队列中还有排队的 Material 横幅，它们会立即开始入场动画。

### removeCurrentSnackBar

```dart
void removeCurrentSnackBar({
  SnackBarClosedReason reason = SnackBarClosedReason.remove,
})
```

立即从已注册的 [Scaffold] 中移除当前的 [SnackBar]（如果有的话）。

被移除的 snack bar 不会运行其正常的退场动画。如果队列中还有排队的 snack bar，它们会立即开始入场动画。

### showMaterialBanner

```dart
ScaffoldFeatureController<MaterialBanner, MaterialBannerClosedReason>
showMaterialBanner(MaterialBanner materialBanner)
```

在所有已注册的 [Scaffold] 上显示一个 [MaterialBanner]。Scaffold 会向其最近的 [ScaffoldMessenger] 祖先注册，以接收 Material 横幅。如果有多个已注册的 Scaffold，Material 横幅会同时显示在所有 Scaffold 上。

一个 Scaffold 一次最多只能显示一个 Material 横幅。如果在另一个 Material 横幅已经可见时调用此函数，给定的 Material 横幅将被加入队列，并在先前的 Material 横幅关闭后显示。

要通过退场动画移除 [MaterialBanner]，请使用 [hideCurrentMaterialBanner]，或对返回的 [ScaffoldFeatureController] 调用 [ScaffoldFeatureController.close]。要立即移除 [MaterialBanner]（不带动画），请使用 [removeCurrentMaterialBanner]。

有关如何获取 [ScaffoldMessengerState] 的信息，请参阅 [ScaffoldMessenger.of]。

<callout-box>

以下是用户按下按钮时显示 [MaterialBanner] 的示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_material_banner.0.dart#body}

</callout-box>

### showSnackBar

```dart
ScaffoldFeatureController<SnackBar, SnackBarClosedReason>
showSnackBar(SnackBar snackBar, {AnimationStyle? snackBarAnimationStyle})
```

在所有已注册的 [Scaffold] 上显示一个 [SnackBar]。Scaffold 会向其最近的 [ScaffoldMessenger] 祖先注册，以接收 snack bar。如果有多个已注册的 Scaffold，snack bar 会同时显示在所有 Scaffold 上。

一个 Scaffold 一次最多只能显示一个 snack bar。如果在另一个 snack bar 已经可见时调用此函数，给定的 snack bar 将被加入队列，并在先前的 snack bar 关闭后显示。

要控制 [SnackBar] 保持可见的时长，请使用 [SnackBar.duration]。

要通过退场动画移除 [SnackBar]，请使用 [hideCurrentSnackBar]，或对返回的 [ScaffoldFeatureController] 调用 [ScaffoldFeatureController.close]。要立即移除 [SnackBar]（不带动画），请使用 [removeCurrentSnackBar]。

有关如何获取 [ScaffoldMessengerState] 的信息，请参阅 [ScaffoldMessenger.of]。

<callout-box>

以下是用户按下按钮时显示 [SnackBar] 的示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_snack_bar.0.dart#body}

</callout-box>

## 悬浮 SnackBar 的相对定位

将 [SnackBar.behavior] 设置为 [SnackBarBehavior.floating] 的 [SnackBar] 会定位在提供给 [Scaffold.floatingActionButton]、[Scaffold.persistentFooterButtons] 和 [Scaffold.bottomNavigationBar] 的组件上方。如果这些组件中的部分或全部占用了足够多的空间，导致 SnackBar 定位在其上方时不可见，将抛出错误。在这种情况下，可以考虑限制这些组件的尺寸，为 SnackBar 留出可见的空间。

<callout-box>

以下示例展示了如何使用 [showSnackBar] 显示 [SnackBar]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_snack_bar.0.dart#body}

</callout-box>

<callout-box>

以下示例展示了悬浮的 [SnackBar] 出现在 [Scaffold.floatingActionButton] 上方。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_snack_bar.1.dart#body}

</callout-box>

如果在 [snackBarAnimationStyle] 参数中提供了 [AnimationStyle.duration]，将用它覆盖 snack bar 显示动画的时长。否则默认使用 250 毫秒。

如果在 [snackBarAnimationStyle] 参数中提供了 [AnimationStyle.reverseDuration]，将用它覆盖 snack bar 隐藏动画的时长。否则默认使用 250 毫秒。

要禁用 snack bar 动画，请使用 [AnimationStyle.noAnimation]。

<callout-box>

此示例展示了如何在 [ScaffoldMessengerState.showSnackBar] 中使用 [AnimationStyle] 覆盖 [SnackBar] 显示和隐藏动画的时长。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger_state.show_snack_bar.2.dart#body}

</callout-box>
