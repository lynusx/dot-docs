---
title: LogicalKeySet
slug: LogicalKeySet-class
---

一组可用作 map 中键的 [LogicalKeyboardKey]。

[LogicalKeySet] 可用作 [ShortcutActivator]。不建议将 [LogicalKeySet] 用于像 `Delete` 或 `Ctrl+C` 这样的常见快捷键，应尽量优先使用 [SingleActivator]，它的行为更接近典型平台的表现。

当用作 [ShortcutActivator] 时，[LogicalKeySet] 会在所有 [keys] 都被按下且没有其他键被按下时激活对应的 intent，但修饰键的判断不区分左右侧（例如左 Control 和右 Control 被视为相同）。

{@tool dartpad}
在下面的示例中，按下以下按键序列会使计数器增加：

- 左 Control，然后 C。
- 右 Control，然后 C。
- C，然后左 Control。

但以下情况不会：

- 左 Control，然后 A，然后 C。

** See code in examples/api/lib/widgets/shortcuts/logical_key_set.0.dart **
{@end-tool}

这同样是对 [Set] 的一层简单封装，但将相等性比较从"同一性比较"改为"内容比较"，因此包含相同按键的两个不同实例集合会被判定为相等。

## 构造函数

### new

```dart
LogicalKeySet(T key1, [T? key2, T? key3, T? key4])
```

用于创建最多包含四个按键的 [LogicalKeySet] 的构造函数。

若需要包含超过四个按键的集合，请使用 [LogicalKeySet.fromSet]。

同一个 [LogicalKeyboardKey] 不能在集合中出现多次。

### fromSet

```dart
LogicalKeySet.fromSet(Set<T> keys)
```

通过一组 [LogicalKeyboardKey] 创建一个 [LogicalKeySet]。

将 `keys` 集合传给该对象后不要再修改它。
