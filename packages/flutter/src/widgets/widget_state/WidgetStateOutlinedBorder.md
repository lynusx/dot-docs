---
title: WidgetStateOutlinedBorder
slug: WidgetStateOutlinedBorder-class
---

定义一个 [OutlinedBorder]，其值取决于一组表示组件交互状态的 [WidgetState]。

创建 [WidgetStateOutlinedBorder] 有以下几种方式：1. 创建 [WidgetStateOutlinedBorder] 的子类并实现抽象方法 `resolve`。2. 使用 [WidgetStateOutlinedBorder.resolveWith]，传入一个回调函数，用于在给定状态下解析颜色。3. 使用 [WidgetStateOutlinedBorder.fromMap]，通过 [WidgetStateMap] 来赋值。

{@tool dartpad}
本示例定义了 [RoundedRectangleBorder] 的子类以及 [WidgetStateOutlinedBorder] 的一个实现，当其组件被选中时会解析为 [RoundedRectangleBorder]。

** See code in examples/api/lib/widgets/widget_state/widget_state_outlined_border.0.dart **
{@end-tool}

该类仅应在文档中明确支持接受 [WidgetStateOutlinedBorder] 的参数上使用，否则只会使用默认状态。

另请参阅：

- [ShapeBorder]，形状轮廓的基类。

## 构造函数

### new

```dart
const WidgetStateOutlinedBorder()
```

抽象 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

### fromMap

```dart
const WidgetStateOutlinedBorder.fromMap(WidgetStateMap<OutlinedBorder?> map)
```

通过 [WidgetStateMap] 创建一个 [WidgetStateOutlinedBorder]。

{@macro flutter.widgets.WidgetStateProperty.fromMap}
仅应在支持 [WidgetStateOutlinedBorder] 的组件上使用，例如 [ChipThemeData.shape]（若将其作为普通 [OutlinedBorder] 使用则会抛出错误）。

若没有键匹配则解析为 `null`，交由组件或主题的默认值处理。

### resolveWith

```dart
const WidgetStateOutlinedBorder.resolveWith(
  WidgetPropertyResolver<OutlinedBorder?> callback,
)
```

通过 [WidgetPropertyResolver] 回调函数创建一个 [WidgetStateOutlinedBorder]。

该构造函数仅应在支持 [WidgetStateOutlinedBorder] 的组件上使用，例如 [ChipThemeData.shape]（若将其作为普通 [OutlinedBorder] 使用，其行为与空的 `RoundedRectangleBorder()` 构造函数相同）。

## 实例方法

### resolve

```dart
OutlinedBorder? resolve(Set<WidgetState> states)
```

override
返回组件处于指定状态时应使用的 [OutlinedBorder]。返回 null 表示交由组件或主题的默认值处理。
