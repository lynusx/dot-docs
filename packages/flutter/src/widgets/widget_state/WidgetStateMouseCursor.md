---
title: WidgetStateMouseCursor
slug: WidgetStateMouseCursor-class
---

定义一个 [MouseCursor]，其值取决于一组表示组件交互状态的 [WidgetState]。

当组件支持的交互操作会随其状态变化时，这种 [MouseCursor] 很有用。例如，鼠标指针悬停在禁用的 [ListTile] 上时不应显示 [SystemMouseCursors.click]，因为禁用的列表项不响应鼠标点击。[ListTile] 的默认鼠标光标是 [WidgetStateMouseCursor.clickable]，当按钮被禁用时，它会解析为 [SystemMouseCursors.basic]。

该类仅应在文档中明确支持 [WidgetStateMouseCursor] 的参数上使用。

创建 [WidgetStateMouseCursor] 有以下几种方式：1. 创建 [WidgetStateMouseCursor] 的子类并实现抽象方法 `resolve`。2. 使用 [WidgetStateMouseCursor.resolveWith]，传入一个回调函数，用于在给定状态下解析颜色。3. 使用 [WidgetStateMouseCursor.fromMap]，通过 [WidgetStateMap] 来赋值。

{@tool dartpad}
本示例定义了一个鼠标光标，当其组件被禁用时会解析为 [SystemMouseCursors.forbidden]。

** See code in examples/api/lib/widgets/widget_state/widget_state_mouse_cursor.0.dart **
{@end-tool}

另请参阅：

- [MouseCursor]，鼠标光标系统的介绍。
- [SystemMouseCursors]，定义了原生平台支持的光标。

## 构造函数

### new

```dart
const WidgetStateMouseCursor()
```

抽象 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

### fromMap

```dart
const WidgetStateMouseCursor.fromMap(WidgetStateMap<MouseCursor> map)
```

通过 [WidgetStateMap] 创建一个 [WidgetStateMouseCursor]。

{@macro flutter.widgets.WidgetStateProperty.fromMap}
仅应在文档中明确支持 [WidgetStateMouseCursor] 的类上使用（若将其作为普通 [MouseCursor] 使用则会抛出错误）。

### resolveWith

```dart
const WidgetStateMouseCursor.resolveWith(
  WidgetPropertyResolver<MouseCursor> callback, {
  String debugDescription,
})
```

通过 [WidgetPropertyResolver] 回调函数创建一个 [WidgetStateMouseCursor]。

可以选择性地提供 [debugDescription]。

若将其作为普通 [MouseCursor] 使用，则会使用在默认状态（空状态集合）下解析出的光标。

## 静态属性

### adaptiveClickable

一种平台自适应的可点击组件鼠标光标，会根据组件状态和平台不同而解析出不同结果。

在 Web 平台上，该光标默认解析为 [SystemMouseCursors.click]；若组件被禁用，则解析为 [SystemMouseCursors.basic]。

在非 Web 平台上，该光标始终解析为 [SystemMouseCursors.basic]。

该光标常用于按钮等可交互组件。不同平台间的行为差异反映了各自的原生惯例（例如 Web 平台按钮使用手形指针，而桌面平台则不使用）。

### clickable

一种可点击组件的鼠标光标，当组件被禁用时会解析出不同结果。

该光标默认解析为 [SystemMouseCursors.click]；若组件被禁用，则解析为 [SystemMouseCursors.basic]。

### textable

一种与文本相关组件的鼠标光标，当组件被禁用时会解析出不同结果。

该光标默认解析为 [SystemMouseCursors.text]；若组件被禁用，则解析为 [SystemMouseCursors.basic]。

该光标是许多组件的默认光标。

## 实例方法

### resolve

```dart
MouseCursor resolve(Set<WidgetState> states)
```

override
返回组件处于指定状态时应使用的 [MouseCursor]。
