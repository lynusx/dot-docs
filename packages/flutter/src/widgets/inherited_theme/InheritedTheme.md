---
title: InheritedTheme
slug: InheritedTheme-class
---

一个 [InheritedWidget]，用于定义诸如颜色和文本样式之类的视觉属性，[child] 的子树会依赖这些属性。

[wrap] 方法被 [captureAll] 和 [CapturedThemes.wrap] 用来构造一个组件，该组件会将某个子组件包裹在部件树指定部分中所有存在的 inherited theme 里。

在与其构建时不同的上下文中显示的组件——例如新路由的内容或某个 overlay——将能够看到其构建时所在上下文的祖先 inherited theme。

{@tool dartpad}
此示例演示了如何使用 `InheritedTheme.capture()`，用新路由构建时存在、但在路由实际显示时已不存在的 inherited theme 来包裹该新路由的内容。

如果在不使用 `InheritedTheme.capture()` 的情况下运行相同的代码，新路由中的 Text 组件将继承 "something must be wrong" 这个后备文本样式，而不是 MyApp 中定义的默认文本样式。

** See code in examples/api/lib/widgets/inherited_theme/inherited_theme.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const InheritedTheme({Key? key, required Widget child})
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 静态方法

### capture

```dart
CapturedThemes capture({
  required BuildContext from,
  required BuildContext? to,
})
```

返回一个 [CapturedThemes] 对象，其中包含给定的 `from` 和 `to` 这两个 [BuildContext] 之间的所有 [InheritedTheme]。

`to` context 必须是 `from` context 的祖先。如果 `to` 为 null，则会捕获 `from` 直至部件树根节点的所有祖先 inherited theme。

调用此方法后，`from` 和 `to` 之间存在的主题会被冻结在返回的 [CapturedThemes] 对象中。如果原始子树中的主题（或其主题数据）发生变化，这些变化不会应用到 [CapturedThemes] 对象中已捕获的主题上——除非再次调用此方法以重新捕获更新后的主题。

要将某个 [Widget] 包裹在已捕获的主题中，请调用 [CapturedThemes.wrap]。

如果 `from` 和 `to` 之间存在大量组件，此方法可能开销较大（它会遍历这些节点之间的元素树）。

### captureAll

```dart
Widget captureAll(
  BuildContext context,
  Widget child, {
  BuildContext? to,
})
```

返回一个组件，该组件会将 `child` [wrap] 在 `context` 和指定的 `to` [BuildContext] 之间存在的所有 inherited theme 中。

`to` context 必须是 `context` 的祖先。如果未指定 `to`，则会捕获直至部件树根节点的所有 inherited theme。

调用此方法后，`context` 和 `to` 之间存在的主题会为所提供的 `child` 冻结。如果原始子树中的主题（或其主题数据）发生变化，这些变化对已包裹的 `child` 不可见——除非再次调用此方法以重新包裹该子组件。

## 实例方法

### wrap

```dart
Widget wrap(BuildContext context, Widget child)
```

返回此 inherited theme 的一个副本，其中带有指定的 [child]。

以下是 [TooltipTheme] 的一个典型实现：

```dart
Widget wrap(BuildContext context, Widget child) {
  return TooltipTheme(data: data, child: child);
}
```
