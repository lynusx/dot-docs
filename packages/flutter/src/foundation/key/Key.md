---
title: Key
slug: Key-class
---

[Key]（键）是 [Widget]、[Element] 和 [SemanticsNode] 的标识符。

只有当新组件的键与元素当前关联组件的键相同时，该新组件才会被用来更新已有元素。

通常情况下，如果没有提供键，默认值为 null，此时组件被视为无键组件。在这种情况下，Flutter 会在重建时根据组件的 [Widget.runtimeType] 及其在树中的位置来匹配组件。

{@youtube 560 315 https://www.youtube.com/watch?v=kn0EOS-ZiIc}

在拥有相同父节点的 [Element] 之间，键必须是唯一的。

[Key] 的子类应该继承自 [LocalKey] 或 [GlobalKey] 之一。

一个常见的错误是以某种方式重建组件树，导致 Flutter 将错误的 State 对象附加到一个无键的 StatefulWidget 上。通常可以通过在 [StatefulWidget] 上使用合适的 [Key] 来解决这个问题。

参阅 [ValueKey]，了解如何使用该类来解决这类常见问题。

另请参阅：

- [Widget.key]，讨论了组件如何使用键。

## 构造函数

### new

```dart
const Key(String value)
```

使用给定的 [String] 构造一个 [ValueKey<String>]。

这是创建键的最简单方式。

### empty

```dart
const Key.empty()
```

默认构造函数，供子类使用。

之所以有用，是因为 [Key.new] 工厂构造函数会遮蔽隐式构造函数，子类需要借此调用父类构造函数。
