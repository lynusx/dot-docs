---
title: WidgetStateProperty
slug: WidgetStateProperty-class
---

用于表示能够基于组件交互"状态"——即一组 [WidgetState]——[resolve]（解析）出 `T` 类型值的类的接口。

widget state 属性表示取决于组件"状态"的值。该状态编码为一组 [WidgetState] 值，例如 [WidgetState.focused]、[WidgetState.hovered]、[WidgetState.pressed]。例如 [InkWell.overlayColor] 定义了墨水波纹（ink well）在按下（即"水波纹颜色"）、聚焦或悬停时的填充颜色。[InkWell] 使用 overlay color 的 [resolve] 方法来计算墨水波纹在当前状态下的颜色。

用于配置 [TextButton]、[ElevatedButton]、[OutlinedButton] 等按钮外观的 [ButtonStyle] 有许多 material state 属性。这些按钮组件会跟踪自身当前的 material state，并在需要时 [resolve] 按钮样式中的 material state 属性。

{@tool dartpad}
本示例展示了如何用 [WidgetStateProperty] 覆盖 [TextButton] 默认的文本和图标颜色（即"前景色"）。在本示例中，按钮的文本颜色会根据按钮是被按下、悬停还是聚焦而呈现不同颜色。

** See code in examples/api/lib/widgets/widget_state/widget_state_property.0.dart **
{@end-tool}

## 性能考量

为了让构造出的 [WidgetStateProperty] 对象能被识别为等价，它们要么必须是 `const` 对象，要么必须重写 [operator==] 和 [hashCode]。

例如在比较两个 [ThemeData] 对象是否相等时，就会涉及这一点。

如果需要一个支持稳定相等性比较的具体 `WidgetStateProperty` 对象，可以考虑使用 [WidgetStateMapper]。

另请参阅：

- [MaterialStateProperty]，`WidgetStateProperty` 的 Material 专用版本。
  {@macro flutter.widgets.WidgetStateProperty.implementations}

## 构造函数

### new

```dart
WidgetStateProperty()
```

该抽象构造函数允许扩展该类。

[WidgetStateProperty] 被设计为一个接口，因此该构造函数只是为了向后兼容而存在。

### fromMap

```dart
const WidgetStateProperty.fromMap(WidgetStateMap<T> map)
```

创建一个使用 [WidgetStateMap] 进行解析的属性。

{@template flutter.widgets.WidgetStateProperty.fromMap}
该构造函数的 [resolve] 方法会找到第一个键与给定状态集合匹配的 [MapEntry]，并返回其关联的值。
{@endtemplate}

若没有键匹配则解析为 `null`；若 [T] 是不可空类型，则该方法会抛出 [ArgumentError]。
{@macro flutter.widgets.WidgetState.any}

{@macro flutter.widgets.WidgetStateMap}

## 静态方法

### all

```dart
WidgetStateProperty<T> all(T value)
```

用于创建一个在所有状态下都解析为单个值的 [WidgetStateProperty] 的便捷方法。

推荐直接使用 [WidgetStatePropertyAll]，它可以创建 `const` 值。

### lerp

```dart
WidgetStateProperty<T?>? lerp(
  WidgetStateProperty<T>? a,
  WidgetStateProperty<T>? b,
  double t,
  T? Function(T?, T?, double) lerpFunction,
)
```

在两个 [WidgetStateProperty] 之间进行线性插值。

### resolveAs

```dart
T resolveAs(T value, Set<WidgetState> states)
```

若 `value` 是 [WidgetStateProperty]，则解析出对应给定状态集合的值，否则直接返回该值本身。

这对于参数可以是可选 [WidgetStateProperty] 的组件很有用。例如 [InkWell.mouseCursor] 可以是 [MouseCursor]，也可以是 [WidgetStateProperty<MouseCursor>]。

### resolveWith

```dart
WidgetStateProperty<T> resolveWith(
  WidgetPropertyResolver<T> callback,
)
```

仅通过一个 [WidgetPropertyResolver] 函数创建 [WidgetStateProperty] 的便捷方法。

## 实例方法

### resolve

```dart
T resolve(Set<WidgetState> states)
```

返回一个依赖于 [states] 的 `T` 类型值。

[TextButton]、[ElevatedButton] 等组件会在构建时将该方法应用于它们当前的 [WidgetState]，以计算颜色和其他视觉参数。
