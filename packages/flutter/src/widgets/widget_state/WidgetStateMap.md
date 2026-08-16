---
title: WidgetStateMap
slug: WidgetStateMap-typedef
---

```dart
typedef WidgetStateMap<T> = Map<WidgetStatesConstraint, T>
```

用于根据当前 Widget 状态集合解析出单个 `T` 类型值的 [Map]。

{@template flutter.widgets.WidgetStateMap}
示例：

```dart
// 该 WidgetStateMap<Color?> 在没有键匹配时解析为 null。
WidgetStateProperty<Color?>.fromMap(<WidgetStatesConstraint, Color?>{
  WidgetState.error: Colors.red,
  WidgetState.hovered & WidgetState.focused: Colors.blueAccent,
  WidgetState.focused: Colors.blue,
  ~WidgetState.disabled: Colors.black,
});

// 同样的效果也可以用 WidgetPropertyResolver 实现，
// 但代码会更冗长：
WidgetStateProperty.resolveWith<Color?>((Set<WidgetState> states) {
  if (states.contains(WidgetState.error)) {
    return Colors.red;
  } else if (states.contains(WidgetState.hovered) && states.contains(WidgetState.focused)) {
    return Colors.blueAccent;
  } else if (states.contains(WidgetState.focused)) {
    return Colors.blue;
  } else if (!states.contains(WidgetState.disabled)) {
    return Colors.black;
  }
  return null;
});
```

widget state 的组合可以存储在变量中，对于不可空类型，可以使用 [WidgetState.any] 来确保总能匹配上：

```dart
final WidgetStatesConstraint selectedError = WidgetState.selected & WidgetState.error;

final WidgetStateProperty<Color> color = WidgetStateProperty<Color>.fromMap(
  <WidgetStatesConstraint, Color>{
    selectedError & WidgetState.hovered: Colors.redAccent,
    selectedError: Colors.red,
    WidgetState.any: Colors.black,
  },
);

// （更冗长的）WidgetPropertyResolver 实现方式：
final WidgetStateProperty<Color> colorResolveWith = WidgetStateProperty.resolveWith<Color>(
  (Set<WidgetState> states) {
    if (states.containsAll(<WidgetState>{WidgetState.selected, WidgetState.error})) {
      if (states.contains(WidgetState.hovered)) {
        return Colors.redAccent;
      }
      return Colors.red;
    }
    return Colors.black;
  },
);
```

{@endtemplate}
