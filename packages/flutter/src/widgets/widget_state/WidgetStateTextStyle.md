---
title: WidgetStateTextStyle
slug: WidgetStateTextStyle-class
---

定义一个同时也是 [WidgetStateProperty] 的 [TextStyle]。

该类使得带有 [TextStyle] 类型属性的组件也能接受 [WidgetStateProperty<TextStyle>] 值。widget state 文本样式属性表示一种取决于组件"交互状态"的文本样式，这种状态用 [WidgetState] 的 [Set] 表示，例如 [WidgetState.pressed]、[WidgetState.focused] 和 [WidgetState.hovered]。

[WidgetStateTextStyle] 仅应在文档中明确支持的组件上使用，例如 [InputDecoration.labelStyle]。

创建 [WidgetStateTextStyle] 有以下几种方式：1. 创建 [WidgetStateTextStyle] 的子类并实现抽象方法 `resolve`。2. 使用 [WidgetStateTextStyle.resolveWith]，传入一个回调函数，用于在给定状态下解析文本样式。3. 使用 [WidgetStateTextStyle.fromMap]，通过 [WidgetStateMap] 来赋值样式。

## 构造函数

### new

```dart
const WidgetStateTextStyle()
```

抽象 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

### fromMap

```dart
const WidgetStateTextStyle.fromMap(WidgetStateMap<TextStyle> map)
```

通过 [WidgetStateMap] 创建一个 [WidgetStateTextStyle]。

{@macro flutter.widgets.WidgetStateProperty.fromMap}
仅应在文档中明确支持 [WidgetStateTextStyle] 对象的组件上使用（若将其作为普通 [TextStyle] 使用则会抛出错误）。

{@macro flutter.widgets.WidgetState.any}

### resolveWith

```dart
const WidgetStateTextStyle.resolveWith(
  WidgetPropertyResolver<TextStyle> callback,
)
```

通过 [WidgetPropertyResolver<TextStyle>] 回调函数创建一个 [WidgetStateTextStyle]。

若将其作为普通 [TextStyle] 使用，其行为与空的 `TextStyle()` 构造函数相同。

给定的回调参数必须在默认状态下返回一个非空的文本样式。

## 实例方法

### resolve

```dart
TextStyle resolve(Set<WidgetState> states)
```

override
返回组件处于指定状态时应使用的 [TextStyle]。
