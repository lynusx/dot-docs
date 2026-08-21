---
title: ScaffoldMessenger
slug: ScaffoldMessenger-class
---

为后代 [Scaffold] 管理 [SnackBar] 和 [MaterialBanner]。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=lytQi-slT5Y) 上了解更多关于 [ScaffoldMessenger] 的信息。

此类提供了用于分别在屏幕底部和顶部显示 snack bar 和 Material 横幅的 API。

要显示这些通知之一，请通过 [ScaffoldMessenger.of] 获取当前 [BuildContext] 对应的 [ScaffoldMessengerState]，并使用 [ScaffoldMessengerState.showSnackBar] 或 [ScaffoldMessengerState.showMaterialBanner] 函数。

当 [ScaffoldMessenger] 拥有嵌套的 [Scaffold] 后代时，ScaffoldMessenger 只会将通知呈现给这组 Scaffold 子树的根 Scaffold。若要为内层嵌套的 Scaffold 显示通知，请在嵌套层级之间实例化一个新的 ScaffoldMessenger，从而设置一个新的作用域。

<callout-box>

以下是用户按下按钮时显示 [SnackBar] 的示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger.0.dart#body}

</callout-box>

另请参阅：

- [SnackBar]，一种临时通知，通常使用 [ScaffoldMessengerState.showSnackBar] 方法显示在应用底部附近。
- [MaterialBanner]，一种临时通知，通常使用 [ScaffoldMessengerState.showMaterialBanner] 方法显示在应用顶部。
- [debugCheckHasScaffoldMessenger]，用于断言给定上下文拥有 [ScaffoldMessenger] 祖先。
- Cookbook：[显示 SnackBar](https://docs.flutter.dev/cookbook/design/snackbars)

## 构造函数

### new

```dart
const ScaffoldMessenger({super.key, required Widget child})
```

创建一个为 [Scaffold] 后代管理 [SnackBar] 的组件。

## 静态方法

### maybeOf

```dart
ScaffoldMessengerState? maybeOf(BuildContext context)
```

包裹给定上下文的最近一个此类实例的 state（如果存在）。

如果在给定上下文中找不到 [ScaffoldMessenger]，将返回 null。

另请参阅：

- [of]，与此函数类似，但如果在给定上下文中找不到 [ScaffoldMessenger]，会抛出异常。

### of

```dart
ScaffoldMessengerState of(BuildContext context)
```

包裹给定上下文的最近一个此类实例的 state。

<callout-box>

[ScaffoldMessenger.of] 函数的典型用法是在响应用户手势或应用状态变化时调用它。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger.of.0.dart#body}

</callout-box>

一个不那么优雅但更省事的解决方案是为 [ScaffoldMessenger] 指定一个 [GlobalKey]，然后使用 `key.currentState` 属性获取 [ScaffoldMessengerState]，而不是使用 [ScaffoldMessenger.of] 函数。[MaterialApp.scaffoldMessengerKey] 指向默认提供的根 ScaffoldMessenger。

<callout-box>

有时 [SnackBar] 是由无法方便获取有效 [BuildContext] 的代码产生的。例如，从 `build` 函数之外的方法显示 SnackBar 就是这种情况。在这些情况下，可以为 [ScaffoldMessenger] 指定一个 [GlobalKey]。此示例展示了如何使用 key 获取 [MaterialApp] 提供的 [ScaffoldMessengerState]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger.of.1.dart#body}

</callout-box>

如果作用域内没有 [ScaffoldMessenger]，此函数在调试模式下会触发断言，在发布模式下会抛出异常。

另请参阅：

- [maybeOf]，与此函数类似，但如果没有 [ScaffoldMessenger] 祖先，会返回 null 而不是抛出异常。
- [debugCheckHasScaffoldMessenger]，用于断言给定上下文拥有 [ScaffoldMessenger] 祖先。

## 实例属性

### child

组件树中位于此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}
