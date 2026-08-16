---
title: Overlay
slug: Overlay-class
---

一个可以被独立管理的条目栈。

Overlay 让相互独立的子组件能够通过插入到 overlay 的栈中，将视觉元素"悬浮"显示在其他组件之上。overlay 通过 [OverlayEntry] 对象，使每个这样的组件都能自行管理它在 overlay 中的表现。

虽然可以直接创建一个 [Overlay]，但更常见的做法是使用 [WidgetsApp]、[CupertinoApp] 或 [MaterialApp] 中由 [Navigator] 创建的 overlay。导航器（Navigator）使用其 overlay 来管理各路由的视觉外观。

[Overlay] 组件使用了一套自定义的栈实现，其原理与 [Stack] 组件非常相似。[Overlay] 的主要使用场景与导航相关，用于将组件插入到应用页面之上。对于与导航无关的布局需求，应考虑改用 [Stack]。

[Overlay] 组件需要在其作用域内存在一个 [Directionality] 组件，以便解析其任何 [Positioned.directional] 子级中依赖方向的坐标。

对于绘制在 [OverlayEntry] 中的组件，不要假定 [Overlay] 的尺寸就是 [MediaQuery.sizeOf] 返回的尺寸。嵌套的 overlay 可能有不同的尺寸。

{@tool dartpad}
该示例展示了如何使用 [Overlay] 来高亮显示 [NavigationBar] 的某个目的地。

** 参见 examples/api/lib/widgets/overlay/overlay.0.dart 中的代码 **
{@end-tool}

另请参阅：

- [OverlayEntry]：用于描述各 overlay 条目的类。
- [OverlayState]：用于将条目插入到 overlay 中。
- [WidgetsApp]：通过其 [Navigator] 间接插入一个 [Overlay] 组件。
- [MaterialApp]：通过其 [Navigator] 间接插入一个 [Overlay] 组件。
- [CupertinoApp]：通过其 [Navigator] 间接插入一个 [Overlay] 组件。
- [Stack]：可用于直接显示一组堆叠的组件。

## 构造函数

### new

```dart
const Overlay({
  Key? key,
  List<OverlayEntry> initialEntries = const <OverlayEntry>[],
  Clip clipBehavior = Clip.hardEdge,
  bool alwaysSizeToContent = false,
})
```

创建一个 overlay。

初始条目会在其关联的 [OverlayState] 完成初始化时被插入到 overlay 中。

与其自行创建 overlay，不如考虑为应用使用 [WidgetsApp]、[CupertinoApp] 或 [MaterialApp] 中由 [Navigator] 创建的 overlay。

## 静态方法

### maybeOf

```dart
OverlayState? maybeOf(
  BuildContext context, {
  bool rootOverlay = false,
})
```

在最近的 [LookupBoundary] 范围内、包含给定上下文的最近一个 [Overlay] 实例的 [OverlayState]（如果存在的话）。

典型用法如下：

```dart
OverlayState? overlay = Overlay.maybeOf(context);
```

{@macro flutter.widgets.Overlay.of}

另请参阅：

- [Overlay.of]：功能类似的函数，返回值不可为 null，若找不到 [Overlay] 会抛出异常。

### of

```dart
OverlayState of(
  BuildContext context, {
  bool rootOverlay = false,
  Widget? debugRequiredFor,
})
```

在最近的 [LookupBoundary] 范围内、包含给定上下文的最近一个 [Overlay] 实例的 [OverlayState]；在 debug 模式下，如果找不到该实例会抛出异常。

在 debug 模式下，如果提供了 `debugRequiredFor` 参数且找不到 overlay，该函数会抛出一个异常，其错误信息中包含给定组件的运行时类型。该异常试图说明调用方组件（即 `debugRequiredFor` 参数所给出的组件）需要存在一个 [Overlay] 才能正常工作。如果未提供 `debugRequiredFor`，错误信息则会更为通用。

典型用法如下：

```dart
OverlayState overlay = Overlay.of(context);
```

{@template flutter.widgets.Overlay.of}
如果将 `rootOverlay` 设为 true，则会改为返回该类最远一个实例所对应的 state。这在需要将 overlay 条目安装到所有后续 [Overlay] 实例之上时很有用。
{@endtemplate}

另请参阅：

- [Overlay.maybeOf]：功能类似的函数，若找不到 [Overlay] 则返回 null。

### wrap

```dart
Widget wrap({
  Key? key,
  Clip clipBehavior = Clip.hardEdge,
  bool alwaysSizeToContent = false,
  required Widget child,
})
```

将提供的 `child` 包裹进一个 [Overlay] 中，使其他视觉元素（打包在各个 [OverlayEntry] 中）能够悬浮显示在该子级之上。

这是对常规 [Overlay] 构造函数的一层便捷封装：它会创建一个 [Overlay]，并将提供的 `child` 放入这个新创建的 Overlay 底部的一个 [OverlayEntry] 中。

## 实例属性

### alwaysSizeToContent

决定 overlay 是否应始终依据内容调整自身尺寸。

通常情况下，只有当传入的约束是无限的、且存在一个可以决定 overlay 尺寸的 [OverlayEntry] 时，overlay 才会依据内容调整自身尺寸。将该属性设为 `true` 会强制这一行为，即便传入的是有限（但可能是宽松的）约束也是如此。

将该属性设为 true，需要有一个能够依据自身来决定 overlay 尺寸的 [OverlayEntry]（即 [OverlayEntry.canSizeOverlay] 设为 true）。如果没有提供这样的条目，将会抛出异常。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### initialEntries

overlay 初始时应包含的条目。

这些条目仅在 [OverlayState] 初始化时被使用。如果为一个已经存在于树中的 overlay 提供了新的 [Overlay] 描述，新的条目将被忽略。

要向已存在于树中的 [Overlay] 添加条目，请使用 [Overlay.of] 获取其 [OverlayState]（或为 [Overlay] 组件指定一个 [GlobalKey]，再通过 [GlobalKey.currentState] 获取 [OverlayState]），然后使用 [OverlayState.insert] 或 [OverlayState.insertAll]。

要从 [Overlay] 中移除某个条目，请使用 [OverlayEntry.remove]。
