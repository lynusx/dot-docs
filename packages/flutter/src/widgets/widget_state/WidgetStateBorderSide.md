---
title: WidgetStateBorderSide
slug: WidgetStateBorderSide-class
---

定义一个 [BorderSide]，其值取决于一组表示组件交互状态的 [WidgetState]。

该类使得已有的、带有 [BorderSide] 属性的组件实现能够扩展为同时有效支持 `WidgetStateProperty<BorderSide>` 属性值。仅应在文档中明确支持 [WidgetStateBorderSide] 对象的参数上使用它。

创建 [WidgetStateBorderSide] 有以下几种方式：1. 创建 [WidgetStateBorderSide] 的子类并实现抽象方法 `resolve`。2. 使用 [WidgetStateBorderSide.resolveWith]，传入一个回调函数，用于在给定状态下解析颜色。3. 使用 [WidgetStateBorderSide.fromMap]，通过 [WidgetStateMap] 来赋值。

{@tool dartpad}
本示例定义了一个 [WidgetStateBorderSide]，它会根据用户与其交互的方式解析出不同的边框颜色。

** See code in examples/api/lib/widgets/widget_state/widget_state_border_side.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const WidgetStateBorderSide()
```

抽象 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

### fromMap

```dart
const WidgetStateBorderSide.fromMap(WidgetStateMap<BorderSide?> map)
```

通过 [WidgetStateMap] 创建一个 [WidgetStateBorderSide]。

{@macro flutter.widgets.WidgetStateProperty.fromMap}
仅应在文档中明确支持 [WidgetStateBorderSide] 对象的组件上使用（若将其作为普通 [BorderSide] 使用则会抛出错误）。

示例：

```dart
const Chip(
  label: Text('Transceiver'),
  side: WidgetStateBorderSide.fromMap(<WidgetStatesConstraint, BorderSide?>{
    WidgetState.selected: BorderSide(color: Colors.red),
    // 未选中时返回 null，交由主题/组件的默认值处理。
  }),
),
```

{@macro flutter.widgets.WidgetState.any}

### resolveWith

```dart
const WidgetStateBorderSide.resolveWith(
  WidgetPropertyResolver<BorderSide?> callback,
)
```

通过 [WidgetPropertyResolver<BorderSide?>] 回调函数创建一个 [WidgetStateBorderSide]。

若将其作为普通 [BorderSide] 使用，其行为与空的 `BorderSide()` 构造函数一致。

用法：

```dart
ChipTheme(
  data: Theme.of(context).chipTheme.copyWith(
    side: WidgetStateBorderSide.resolveWith((Set<WidgetState> states) {
      if (states.contains(WidgetState.selected)) {
        return const BorderSide(color: Colors.red);
      }
      return null;  // 交由主题或组件的默认值处理。
    }),
  ),
  child: const Chip(
    label: Text('Transceiver'),
  ),
),
```

或者：

```dart
Chip(
  label: const Text('Transceiver'),
  side: WidgetStateBorderSide.resolveWith((Set<WidgetState> states) {
    if (states.contains(WidgetState.selected)) {
      return const BorderSide(color: Colors.red);
    }
    return null;  // 交由主题或组件的默认值处理。
  }),
),
```

## 静态方法

### lerp

```dart
WidgetStateProperty<BorderSide?>? lerp(
  WidgetStateProperty<BorderSide?>? a,
  WidgetStateProperty<BorderSide?>? b,
  double t,
)
```

在两个 [BorderSide] 类型的 [WidgetStateProperty] 之间进行线性插值。

## 实例方法

### resolve

```dart
BorderSide? resolve(Set<WidgetState> states)
```

override
返回组件处于指定状态时应使用的 [BorderSide]。返回 null 表示交由组件或主题的默认值处理。
