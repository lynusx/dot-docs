---
title: WidgetStatesConstraint
slug: WidgetStatesConstraint-mixin
---

该 mixin 允许使用 `&`、`|` 和 `~` 运算符组合 [WidgetState] 枚举值。

以 [WidgetStatesConstraint] 对象为键的 [Map] 可以用在 [WidgetStateProperty.fromMap] 构造函数中，根据第一个满足（[isSatisfiedBy]）当前状态集合的键来解析出对应的值。

{@macro flutter.widgets.WidgetStateMap}

## 实例方法

### isSatisfiedBy

```dart
bool isSatisfiedBy(Set<WidgetState> states)
```

给定的 [states] 是否满足该对象的条件。

若约束是单个 [WidgetState] 对象，则当状态集合包含该对象时即满足条件。

该约束也可以用一个或多个运算符组合创建，例如：

{@template flutter.widgets.WidgetStatesConstraint.isSatisfiedBy}

```dart
final WidgetStatesConstraint constraint = WidgetState.focused | WidgetState.hovered;
```

在上述情形下，`constraint.isSatisfiedBy(states)` 等价于：

```dart
states.contains(WidgetState.focused) || states.contains(WidgetState.hovered);
```

{@endtemplate}

## 操作符

### &

```dart
WidgetStatesConstraint operator &(WidgetStatesConstraint other)
```

使用逻辑"与"组合两个 [WidgetStatesConstraint] 值。

### |

```dart
WidgetStatesConstraint operator |(WidgetStatesConstraint other)
```

使用逻辑"或"组合两个 [WidgetStatesConstraint] 值。

### ~

```dart
WidgetStatesConstraint operator ~()
```

对一个 [WidgetStatesConstraint] 应用逻辑"非"。
